# gVisor mechanism map: shared primitives (sync, refs, waiter, context, errors, marshal, checklocks, stateify)

Reference: read one `##` section, not the file (`review.md`, "Mechanism
probes"). Written against gVisor at `55fa800150`, rechecked at
`3b64c3b400`; some lines were corrected on 2026-12-23. The recheck missed
errors, so other lines can still be wrong or stale. Confirm a fact in the
code before a finding rests on it, and cite the code, not this file.

`pkg/syserror` and `pkg/refsvfs2` no longer exist: errors are in
`pkg/errors/linuxerr`, and leak checking is in `pkg/refs`. There is no
`checkunsafe` analyzer; `tools/checkimports` enforces the `_unsafe.go` rule.

## Core objects and ownership

- `refs_template.Refs` (`pkg/refs/refs_template.go`), instantiated per type by `go_template_instance(template = "//pkg/refs:refs_template")` (e.g. `pkg/sentry/vfs/BUILD`). One `atomicbitops.Int64`: high 32 bits speculative, low 32 bits real. "Do not introduce additional fields to the Refs struct."
  - `InitRefs` sets 1 and calls `refs.Register`. A type that embeds `Refs` and skips `InitRefs` panics on the first `IncRef`/`DecRef`.
  - `IncRef` panics if the result is `<= 1` ("Incrementing non-positive count"): it cannot revive an object. Use `TryIncRef` when the pointer comes from a table that doesn't hold a ref (weak lookup).
  - `DecRef(destroy)` panics if the result is `< 0`. It runs `destroy` only when the whole 64-bit value is 0. A `TryIncRef` in flight that will succeed keeps the value non-zero, so a concurrent last `DecRef` skips `destroy`. Types that copy this scheme by hand need the same analysis.
  - `TryIncRef` returns false when real refs were 0 at the instant of the add. Callers must treat false as "object is dying" and never touch it.
  - `ReadRefs`: "inherently racy and is unsafe to use without external synchronization".
  - `pkg/refs` and `pkg/ilist` stay `go_template` templates, not native Go generics. Go compiles one generic body per GC shape (all pointer types share one), so method calls through a type parameter become indirect calls. To check a generics or inlining change, disassemble the hot function and look for an indirect call or a type switch.
- Leak checking (`pkg/refs/refs_map.go`, `refcounter.go`): `LeakMode` = `NoLeakChecking` / `LeaksLogWarning` / `LeaksPanic` (flag `ref-leak-mode`: `disabled`, `log-names`, `panic`). With checking on, `Register` panics on a double add and `Unregister` on a missing entry. `DoLeakCheck` first waits on `refs.CleanupSync`. Types that don't use the template must implement `refs.CheckedObject` and call `Register`/`Unregister` themselves. `LeakCheckDisabled() bool` on the object opts it out.
- Owned vs borrowed, as written in code:
  - Owned return: doc says "A reference is taken on the returned X" (`pkg/sentry/vfs/context.go` `MountNamespaceFromContext`, `vfs.go`). The caller pairs it with `defer x.DecRef(ctx)`.
  - Ownership transfer in: "takes ownership of one reference" (`vfs/landlock_ruleset.go` `AddRule`). The caller must NOT DecRef after the call, also not on the callee's error path unless the doc says so.
  - Borrowed: "refs borrowed from" (`vfs/resolving_path.go` `root`, `vfs.go`). No DecRef; valid only while the lender holds its ref.
  - Context values can be owned: `Task.contextValue` (`pkg/sentry/kernel/task_context.go`) IncRefs for `CtxUTSNamespace`, `ipc.CtxIPCNamespace`, `vfs.CtxMountNamespace`. A new `XFromContext` caller must DecRef those.
- `waiter.Queue` / `waiter.Entry` (`pkg/waiter/waiter.go`). The Entry is linked intrusively: "can only be in one queue at a time". The registrant owns the Entry and must unregister it before the Entry or the listener's target dies. `Entry.Init` "must only be called when unregistered".
- `context.Context` (`pkg/context/context.go`): "*not safe* to use the same Context in multiple concurrent goroutines" and "*not safe* to retain a Context ... beyond the scope of that function call". Store values taken from it, not the ctx.
- `cleanup.Cleanup` (`pkg/cleanup/cleanup.go`): a value type holding a slice. `Clean` runs cleaners in reverse order; `Release` clears them and returns a func that would run them. Passing a `Cleanup` by value and calling `Release` on the copy leaves the caller's `defer cu.Clean()` armed.
- `atomicbitops.Int32/Uint32/Int64/Uint64/Bool` (`pkg/atomicbitops`): embed `sync.NoCopy` (stock `copylock` analyzer flags copies). "Don't add fields to this struct." `RacyLoad`/`RacyStore`/`RacyAdd` are non-atomic; legal only before the object is shared or under a lock that excludes all atomic users.

## Locks: what each primitive does and what panics

- `sync.Mutex` / `sync.RWMutex` (`pkg/sync/mutex_unsafe.go`, `rwmutex_unsafe.go`): "must be unlocked by the same goroutine that locked it". Hand-off across goroutines needs `CrossGoroutineMutex` / `CrossGoroutineRWMutex`. With the `checklocks` build tag (`checklocks_on_unsafe.go`), `noteLock` panics "Deadlock on goroutine" on a double lock of the same mutex, and `noteUnlock` panics on unlock from another goroutine. `TryLock` calls `noteLock` before trying, so `TryLock` on a mutex this goroutine already holds panics there instead of returning false.
- `RWMutex`: recursive read lock is prohibited: "a blocked Lock call excludes new readers". `RUnlock`/`Unlock`/`DowngradeLock` of an unlocked mutex panic. `DowngradeLock` is atomic write → read; writers stay blocked on `writerSem`.
- Lockdep (`pkg/sync/locking/lockdep.go`, build tag `lockdep`, `.bazelrc` `build:lockdep`; CI steps "Unit tests (lockdep, AMD64)" and "System call tests (lockdep, AMD64)" in `.buildkite/pipeline.yaml`):
  - Only mutex types generated by `declare_mutex` / `declare_rwmutex` (`pkg/sync/locking/locking.bzl`) are tracked. A plain `sync.Mutex` field is invisible to lockdep.
  - Class = generated type, not instance. `goroutineLocks` is keyed by class, so a second `Lock` OR `RLock` of the same class on one goroutine panics "nested locking", even for two different objects. The fix is `NestedLock(i)` / `NestedRLock(i)` with a name from `nested_lock_names` in the BUILD rule (constant `<prefix>Lock<Name>`, e.g. `activeLockForked` from `pkg/sentry/mm/BUILD`), and the matching `NestedUnlock(i)`. Unlocking with the wrong variant panics "Lock not held".
  - A new edge that closes a cycle in the class graph panics "circular locking detected". The check runs before `m.mu.Lock()`, so it fires without a real deadlock.
  - Generated types have no `TryLock`. `LockBypass`/`RLockBypass` skip the validator: each use needs a reason. `DowngradeLock` doesn't change lockdep state.
- `sync.SeqCount` (`pkg/sync/seqcount.go`): writers are not serialized by it: "clients with concurrent writers must synchronize them". `BeginWrite` inside a writer section panics; `EndWrite` outside one panics. A reader section "MAY RACE with writer critical sections": the body must be idempotent, must not follow pointers or index with values read in the section before `ReadOk`, and must retry. Readers must go through `SeqAtomicLoad` / `SeqAtomicTryLoad` (`pkg/sync/seqatomic/generic_seqatomic_unsafe.go`, instantiated per type), which copy by value with `Memmove` under race builds. The protected `Value` must be safe to copy torn (no invariants between its words until `ReadOk`). `SeqAtomicStoreSeqed` requires the caller to already be in a writer section.
- `sync.Gate` (`pkg/sync/gate_unsafe.go`): `Enter` true ⇒ "the caller must eventually call Leave()"; false ⇒ don't touch the object. `Close`: "Only one goroutine can call this function"; a concurrent `Close` panics; it blocks until all users leave, so calling `Close` from inside the gate deadlocks.
- Watchdog (`pkg/sentry/watchdog/watchdog.go` `stuckGoroutineStacks`): the 64 KiB "stuck" section copies every goroutine whose state matches `semacquire` or `sync.(RW)Mutex.(R)Lock`. An idle parker with such a wait reason pushes the real stuck stacks out. `Sleeper` and `syncevent.Waiter` park with `sync.WaitReasonSyncCondWait` for this reason.
- `waiter.Queue.mu` is a plain `sync.RWMutex`. `Notify` holds it for reading while it runs every callback. `EventRegister`/`EventUnregister`/`SetQueuedMask` take it for writing.
- Under any primitive lock, the generic bans from the subsystem maps apply: `DecRef(ctx)` can run a destructor (locks, I/O); `usermem.IO` methods must not be called with `mm.mappingMu` "or any following locks" held.

## Contracts

waiter
- `EventListener.NotifyEvent`: "supposed to perform minimal work, and cannot call any method on the queue itself because it will be locked". So no `EventUnregister`, `Events`, `IsEmpty`, `Notify` on the same queue from a callback. Notifying a different queue is the existing pattern (`epollInterest.NotifyEvent` in `pkg/sentry/vfs/epoll.go` takes `readyMu`, then `epi.epoll.q.Notify`).
- The callback also runs under every lock the notifier holds at `Notify`. If an object calls `queue.Notify` under its own mutex, no listener may call back into that object (`Readiness`, read, write).
- Notifications carry no state (edge). `Queue.Notify(mask)` only calls entries whose `mask` intersects. The waiter pattern in the package doc is mandatory: try, `EventRegister`, try again, then wait. Register-then-wait without the second try loses a wakeup. `ChannelNotifier` does a non-blocking send on a 1-buffered channel: N notifications can collapse to one, so the waiter must loop on the condition.
- `Waitable.Readiness`: implementations "should allow for events like EventHUp and EventErr to be returned regardless of" mask. `Waitable.EventRegister`: "On error, the entry must not remain registered." `context.NoTask.BlockOn` ignores that error.
- `Entry.mask`: "Calls to Mask or NotifyEvent must not race with mask updates"; change it only with `SetQueuedMask(q, mask)` on the owning queue.
- `fdnotifier.UpdateFD` always calls `waitFD` with the queue's current mask and returns the `EPOLL_CTL_MOD` (or `ADD`) error. Callers roll back a failed registration on that error, so skipping the call when the mask looks unchanged hides the error.
- `syncevent.Waiter` (`WaitFor`, `WaitAndAckAll`) stores `preparingG` with `atomic.StoreUintptr`, then loads `Pending()`. Go atomics are sequentially consistent, so this store-then-load cannot miss a concurrent `NotifyPending`. A swap there adds a read-modify-write to the park path for no gain.

context
- `context.Background()`: `Value` returns nil for every key. `auth.CredentialsFromContext` then returns `NewAnonymousCredentials()`; `kernel.TaskFromContext` returns nil. "Using a Background context for tests is fine"; in Sentry code prefer the task, `Task.AsyncContext()`, or `Kernel.SupervisorContext()`.
- `Task.Value`: "The caller must be running on the task goroutine" (asserted only in race builds). Off the task goroutine use `t.AsyncContext()`: its `Blocker` is `NoTask`, so "signal delivery to t will not interrupt goroutines that are blocking" with it.
- `Blocker.Block` returns `linuxerr.ErrInterrupted` on interrupt, `ETIMEDOUT` on timeout (`pkg/sentry/kernel/task_block.go`). The syscall must convert with `linuxerr.ConvertIntr(err, linuxerr.ERESTARTSYS)` or similar; `ERESTART_RESTARTBLOCK` requires `Task.SetSyscallRestartBlock` (`pkg/sentry/kernel/task.go`; the comment in `linuxerr/internal.go` still names the old `SetRestartSyscallFn`).

errors
- Legal syscall return types are exactly the cases of `kernel.ExtractErrno` (`pkg/sentry/kernel/task_syscall.go`): nil, `unix.Errno`, `*errors.Error` (linuxerr), `*memmap.BusError`, `memmap.BufferedIOFallbackErr`, `*os.PathError`/`LinkError`/`SyscallError` (unwrapped), `*platform.ContextError`, and anything else that `linuxerr.TranslateError` knows (safecopy errors via `AddErrorUnwrapper` in `pkg/safecopy/safecopy.go`). `ErrWouldBlock`, `ErrInterrupted`, and `ErrExceedsFileSizeLimit` are `*errors.Error`, so they take that earlier case with their own errno and never reach `TranslateError`: a syscall that returns `ErrExceedsFileSizeLimit` directly gets `E2BIG`. `EFBIG` with `SIGXFSZ` comes only from `HandleIOError` (`pkg/sentry/syscalls/linux/error.go`). Anything else panics "Unknown syscall %d error". `fmt.Errorf("...%w")`, `errors.New`, `io.EOF`, `tcpip.Error`, `*syserr.Error` are not legal.
- `linuxerr.Equals(e, err)` compares identity or `unix.Errno` value. It does not unwrap. A wrapped error never matches.
- To keep detail for a plain errno, log it rate limited. `log.BasicRateLimitedLogger` captures `log.Log()` when it is called: in a package-level `var` that is the default stderr emitter, and a later `log.SetTarget` does not change it. Gate `log.Warningf` on a shared `rate.Limiter` instead, or create the logger after setup.
- `linuxerr.ErrorFromUnix` panics for an errno in a gap or past `EHWPOISON`. `syserr.FromHost` panics on an unknown host errno (guard with `syserr.IsValid`). `syserr.FromError` panics on types other than `unix.Errno`, `*errors.Error`, safecopy errors. `(*syserr.Error).ToError` panics for `noTranslation` errors. `syserr.New` "must only be called at init"; use `NewDynamic` at runtime.
- Partial I/O: `HandleIOError` (`pkg/sentry/syscalls/linux/error.go`). With `partialResult`, it consumes `EINTR`, restart errors, `EFAULT`, `EPIPE`, `ENOSPC`, `ECONNRESET`, `ECONNABORTED`, `ETIMEDOUT`, `EWOULDBLOCK`; `io.EOF` is always consumed; `EFBIG` always returns and sends `SIGXFSZ`. An unknown error with a partial result is logged and dropped.

usermem / safemem / hostarch
- `usermem.IO.CopyIn`/`CopyOut`/`ZeroOut`: if short, "it returns a non-nil error explaining why". n > 0 with err != nil is normal: the prefix was transferred and stays visible to the guest.
- `CopyOutFrom`/`CopyInTo`: "calls src.ReadToBlocks at most once"; a partial copy without error only if the callee returned one. The callee "must not block on mm.MemoryManager.activeMu or any preceding locks".
- `safemem.Reader.ReadToBlocks`: "should not return a full read with an error" (no `io.EOF` with a full count). Same for `Writer.WriteFromBlocks`.
- `safemem.Block` "may require the use of safecopy to access": use `safemem.Copy`/`CopySeq`/`Zero`; `ToSlice()` on a `NeedSafecopy()` block can fault (SIGSEGV/SIGBUS in the Sentry). `Block.Addr()` returns a `uintptr` that does not keep Go memory alive.
- `IOSequence.NumBytes()` "may return 0 even if !s.Addrs.IsEmpty()". The comment documents the zero-length choice: checking `NumBytes() == 0` first returns success where the range check would give `EFAULT`.
- `usermem.CopyStringIn`: on overflow returns the truncated string AND `ENAMETOOLONG`; reads never cross a page boundary in one copy.
- `hostarch.Addr.AddLength(length) (end, ok)`: `ok` false on wrap. `ToRange` same; `MustToRange` panics. `PageRoundUp`/`HugePageRoundUp`/`Addr.RoundUp` return `(val, ok)`; `MustPageRoundUp`/`MustRoundUp` panic, so they are for values the Sentry computed, never guest values. The generics accept unsigned types only: a negative guest `int64` must be rejected before the cast. `AddrRangeSeqFromSlice` panics if a length or the total overflows int64. `AddrRangeSeq.Head`/`Tail` panic when empty; `DropFirst`/`TakeFirst` panic on n < 0. `segment` `Range` methods require `WellFormed()`.

marshal (`pkg/marshal/marshal.go`, `tools/go_marshal`)
- `SizeBytes` "must handle a nil receiver". `Packed` "must return the same result for all possible values of the type".
- `MarshalBytes`/`UnmarshalBytes`/`*Unsafe`: "dst must be at least SizeBytes() in length"; shorter panics. For buffers from an untrusted peer use `+marshal boundCheck` → `CheckedUnmarshal(src) ([]byte, bool)`.
- `CopyInN`/`CopyOutN`: "The limit must be less than or equal to SizeBytes()". The generated body slices `buf[:limit]`, so a larger guest-chosen limit panics.
- `CopyIn` on a short copy: "should still attempt to deserialize as much data as possible": the struct is partly filled and err is non-nil. For a non-packed type the generated fallback unmarshals the whole `CopyScratchBuffer`, so bytes past the copied prefix are stale scratch data.
- Packed `CopyOut` copies the struct's memory as is, padding fields included: build the value from a zero struct, not from a reused or guest-filled one.
- `+marshal` structs: no `int`/`uint`, no pointers/slices/strings, explicit padding fields; the generated tests check alignment. `marshal:"unaligned"` makes the type and every embedder non-packed (slow path). `+marshal dynamic` requires hand-written `SizeBytes`/`MarshalBytes`/`UnmarshalBytes` and has no slice API.
- `CopyContext`: `*kernel.Task` (task goroutine only), `t.CopyContext(ctx, opts)` for another task's memory (takes `mm.IncUsers`; `ESRCH`/`EFAULT`), `t.OwnCopyContext(opts)` to change `IOOpts`.

metric (`pkg/metric/metric.go`)
- `NewField` takes every allowed value up front, and field lookup (`fieldMapper.lookupSingle`, `lookupConcat`) is `//go:nosplit` and `+checkescape:all`, so it scans the values instead of using a map. Per-path or per-mount data does not fit a metric field; it belongs in seccheck (`pkg/sentry/seccheck`), which reports in real time and costs CPU.

## Save/restore (`tools/go_stateify/main.go`, `pkg/state`)

- `// +stateify savable` on a struct generates `StateSave`/`StateLoad`; `+stateify type` for non-struct types; `+stateify identtype` for a type definition of an identical type.
- Field tags: `state:"nosave"`, `"manual"`, `"ignore"` are the same to the generator (field skipped). `state:"zerovalue"`: not saved, and `StateSave` fails the checkpoint if the field is non-zero. `state:"wait"`: this object's `afterLoad` runs only after the referenced object's callbacks finished. `state:".(T)"`: calls `saveField() T` and `loadField(ctx, T)`, which must exist.
- Order rules:
  - `StateSave` calls `beforeSave()` first, then zero checks, then the `save<Field>()` value methods, then saves fields. Objects are encoded "as they are found, starting from the root": `beforeSave` must not change another object, which may already be encoded.
  - Load decodes all object data in one pass, then runs callbacks (`graphDecodeState.runCallbacks`). In `afterLoad`, plain pointer fields have their data loaded but their own `afterLoad` may not have run. Depending on that needs `state:"wait"`. A cycle of waits fails with "incomplete graph: dependency cycle".
  - A by-value embedded struct's `afterLoad` is queued on the same object before the container's (e.g. `Refs.afterLoad` re-registers with the leak checker before the owner's `afterLoad`).
  - `afterLoad(context.Context)` runs inside `state.Load`: no clocks, timers, or other subsystems yet (see the generic Save/restore probe).
- Types that cannot be saved: `pkg/sync` is built with `stateify = False`, so every mutex, `SeqCount`, `Gate` field needs `state:"nosave"`. Channels, funcs, `unsafe.Pointer` are rejected by the type cache (`graph_typeinfo_unsafe.go`). `waiter.Queue` saves its `list`; `waiter.Entry` saves `eventListener`. `ChannelNotifier` and `functionNotifier` have no `+stateify`, so an Entry from `NewChannelEntry`/`NewFunctionEntry` must not be registered on a saved queue at checkpoint time.
- Compatibility: the graph engine stream starts with a schema fingerprint over all registered types and their `StateFields`; load fails with "the state was saved by a binary with different types". A new, removed, or renamed saved field changes the fingerprint. The backward-compatibility rule in `.gemini/styleguide.md` is about the filesystem checkpoint and pgalloc metadata formats, not this stream.
- Generated `StateSave`/`StateLoad` are `+checklocksignore`; hand-written `beforeSave`/`afterLoad` are not.

## Trust boundaries

- Guest lengths and counts: `Task.SingleIOSequence` truncates to `MAX_RW_COUNT` and checks `mm.CheckIORange` (EFAULT). `Task.IovecsIOSequence` rejects `iovcnt < 0 || > UIO_MAXIOV` (EINVAL); `copyInIovecs` checks overflow and truncates the total to `MAX_RW_COUNT` (`pkg/sentry/kernel/task_usermem.go`). `Task.CopyInVector(addr, maxElemSize, maxTotalSize)` and `CopyInString(addr, maxlen)` take the bounds from the caller. Any other guest count used for `make([]T, n)` before `Copy<T>SliceIn` needs its own bound.
- Guest addresses: arithmetic only through `AddLength`/`ToRange`/`RoundUp` with the `ok` checked.
- Errnos from a peer (gofer, FUSE server, host): validate before `linuxerr.ErrorFromUnix` or `syserr.FromHost`; both panic on unknown values.
- Byte buffers from a peer: `CheckedUnmarshal`, never `UnmarshalUnsafe` on an unchecked length.
- User memory can change between two copies: copy in once, validate the copy, use the copy.
- urpc file checks run on the sender: `Client.CheckFiles` (`pkg/urpc/urpc.go`) is called before files are sent. runsc sets it to `checkNotDirectories` in `sandboxConnect` and clears it on purpose for exec. A test that installs its own callback does not prove that runsc installs one.

## Trace recipes ("when a diff uses/introduces X, check Y")

New mutex or new nesting
1. Is it `declare_mutex`/`declare_rwmutex` in the package BUILD, or a plain `sync.Mutex`? Plain ones get no lockdep coverage.
2. Can two instances be held by one goroutine (parent/child, src/dst)? Then `nested_lock_names` + `NestedLock`, and a fixed order rule (address, ancestry). RLock twice counts.
3. Add the lock to the package's "Lock order" comment; grep each new edge's reverse in callers.
4. Fields: `// +checklocks:mu`; helpers: `+checklocks`/`+checklocksread`; functions that return holding or releasing: `+checklocksacquire`/`+checklocksrelease` (`tools/checklocks/README.md`).

Diff adds a checklocks annotation or suppression
1. `+checklocksignore` on a function disables analysis of its body (caller-side assertions still apply). `+checklocksforce` on a line makes the lock count as held for all following lines. Each needs a stated reason (`REVIEW.md`).
2. What the analyzer does not see (`tools/checklocks/analysis.go`): `TryLock`/`TryRLock` are not modelled (`checkFunctionCall` handles only `Lock`, `RLock`, `Unlock`, `RUnlock`, `Nested*`, `DowngradeLock`); calls through a func value are skipped (`checkCall` default case); a call through an interface uses annotations on the interface method, not on the implementation; a closure passed to another function is analyzed with no locks held; closures and `defer` invoked in the same function are analyzed with the real state; newly allocated objects are exempt.
3. So for each of those shapes in the diff, check the locking by hand. Preconditions on interface implementations stay prose.
4. `+checklocksalias:a.mu=b.mu` is on the type and asserts the two locks are the same for every instance: verify every constructor.
5. Mixed `+checkatomic` + `+checklocks`: reads atomic or locked; writes atomic AND locked exclusively. `RacyStore`/`RacyAdd` never satisfy the write rule.

Diff uses `DowngradeLock` or `TryLock`
1. After `DowngradeLock`, the matching release is `RUnlock` on every path.
2. `TryLock` on a `declare_mutex` type doesn't compile; on `sync.Mutex`, check the failure path releases nothing and the success path is forced/annotated for checklocks.

Diff adds a refcounted type or a new holder of a ref
1. Constructor calls `InitRefs`; `DecRef(ctx)` wrapper passes the destructor; destructor releases every owned ref and registration.
2. For each new pointer field: owned (IncRef at store, DecRef at clear and in the destructor) or borrowed (say who keeps it alive).
3. Lookup from a map/list that holds no ref: `TryIncRef` under the container's lock, and the destructor removes the entry under the same lock.
4. Every error return after an IncRef: DecRef or `cleanup.Make`/`Add` with `Release` on success.
5. No `DecRef` under a lock that the destructor (or anything it calls) takes.

Diff registers a waiter or adds a `Notify`
1. Registration: try → `EventRegister` → try again → wait; `EventUnregister` on every exit (defer).
2. New `NotifyEvent`: list the locks it takes. None may be held by any caller of that queue's `Notify`; it must not call the same queue.
3. New `Notify` call: which locks are held? Is it issued for every state change that changes `Readiness` (also error, hangup, close)?
4. Masks: is the event in the entry's mask (`EventHUp`/`EventErr` are delivered only if registered for)?
5. Can the entry be registered at checkpoint time with an unsavable listener?

Diff adds a syscall error path
1. Every returned error type is in `ExtractErrno`'s cases; no `fmt.Errorf`.
2. Comparisons use `linuxerr.Equals`, and the compared value is not wrapped.
3. Blocking: `ErrInterrupted` is converted (`ConvertIntr`) to the right restart errno; I/O syscalls go through `HandleIOError` with `partialResult = n != 0`.
4. Converting host/peer errnos: guarded against the panicking converters.

Diff copies to/from user memory
1. Which locks are held at the copy? None at or after `mm.mappingMu`; none that a page fault path needs.
2. Short copy: is `n` used (offsets, queues advance by exactly n) and the error surfaced only when n == 0?
3. Sizes: clamp before `CopyInN`/`CopyOutN` and before allocation.
4. New ABI struct: `+marshal`, fixed-width fields, explicit padding, zero-initialized before `CopyOut`.
5. Goroutine: `*Task` as `CopyContext` only on the task goroutine.

Diff adds or changes a saved field
1. Type savable? Else `nosave` + rebuild in `afterLoad`, or `.(T)` with `save`/`load` methods.
2. `afterLoad` uses another object's rebuilt state → `state:"wait"` on that field; check for a wait cycle.
3. `zerovalue`: can the field be non-zero at a checkpoint the user can trigger? Then save fails.
4. Fingerprint changes: confirm nothing promises cross-binary restore of this stream.

Diff touches hot paths or annotated functions
1. `// +checkescape[:opts]` (`tools/checkescape/checkescape.go`): plain form = `local,hard`; `all` is recursive and counts interface and dynamic calls as escapes. An exemption is `// escapes: reason.` on the line and it propagates to callers. `//go:nosplit` covers only the function's own prologue. A `//go:nosplit` caller (KVM `seccompMmapHandler` calls `atomicptr` `Load`) stays within its stack budget only if the callee inlines. Go has no force-inline; only an `inlining call to` line at the call site (`-gcflags=-m`) proves it, not `can inline`.
2. Raw `atomic.AddInt32`-style calls are rejected by `tools/checkaligned` (use `atomicbitops`; opt-out `// +checkalignedignore` in the package comment). Checklocks also reports them for a field that is not `+checkatomic` ("unexpected call to atomic function"), but `nogo.yaml` suppresses that report for the repository's code, so only `checkaligned` stops them.
3. `import "unsafe"` only in `*_unsafe.go` or tests (`tools/checkimports`); new `unsafe.Pointer` arithmetic must pass stock `unsafeptr` or be added to the exclude list in `nogo.yaml` (a visible, reviewable change).
4. `//go:linkname` must match the target's signature (`tools/checklinkname`); constants mirrored in assembly need `+checkconst`/`+checkoffset`/`+checksize` (`tools/checkconst`).
5. Any new `exclude`/`suppress` entry in `nogo.yaml` weakens a merge gate: require a reason.
