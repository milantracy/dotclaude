# gVisor probes: Sentry kernel and memory

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").

| Section | Lenses |
|---|---|
| Async page loading | correctness, catch-all, concurrency |
| Lock scope and bounded work | correctness, catch-all, concurrency, performance |
| Kernel lock order | correctness, catch-all, concurrency |
| PMA extents are not pages | correctness, catch-all, performance |
| Segment edits and iterators | correctness, catch-all, security |
| VMA limits and commitment | correctness, catch-all, performance |
| Check and change under one lock | correctness, catch-all, concurrency, security |
| Task identity across exec, exit, and PID namespaces | correctness, catch-all, concurrency |
| Other tasks' fields and new tasks | correctness, catch-all, concurrency |
| Stops and fatal signals | correctness, catch-all, concurrency |
| Errno order and capability namespace | correctness, catch-all, security |
| Guest integers and the allocations they size | correctness, catch-all, security |
| Checkpoint lifecycle and inspection | correctness, catch-all, concurrency, security |
| Checkpoint codec callbacks | correctness, catch-all |
| vDSO clock continuity | correctness, catch-all, performance |
| Fault state in signal frames | correctness, catch-all, security |
| Platform stubs and Switch | correctness, catch-all, concurrency |
| Test validity | catch-all, tests |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## Async page loading

(Adds to probes.md, "Save/restore".) The loader's temporary references keep
read destinations alive. A fault that waits for a load while it holds
`activeMu` orders discards, `Fork`, and unmaps after the read; a wait moved
outside the lock loses that order.
- Ask: does a discard during a load use the unmap/`DecRef` path? `Decommit`
  in place lets the read write stale bytes back. If cancellation removes the
  last unloaded range, is the loader finalized (`IsAsyncLoading` clears)?
- Ask: with the wait outside the lock, can a filesystem-private MemoryFile (tmpfs `filesystem.Release`) be
  destroyed during the wait? Does `Fork` (`FirstSharedRange`) treat the
  temporary reference as a pin?
- Ask: do destinations stay referenced until the reader drains, even when
  `Close` fails? After a fatal read error, does a new `LoadFrom` fail?
- Anchors: `pkg/sentry/pgalloc/save_restore.go` `asyncMemoryFileLoad`,
  `IsAsyncLoading`, `cancelWasteLoad`; `pkg/sentry/pgalloc/pgalloc.go`
  `FirstSharedRange`; `pkg/sentry/mm/syscalls.go` `MemoryManager.Decommit`;
  `pkg/sentry/fsimpl/tmpfs/tmpfs.go` `filesystem.Release`

## Lock scope and bounded work

(Adds to probes.md, "Locks, blocking, and wakeups" and "Bounded work under
locks".) `HandleUserFault` takes `activeMu` for writing, even for an
unrelated page. A scan under MM locks or `TaskSet.mu` blocks faults, or
blocks forks in other containers.
- Ask: does a hot path take the `activeMu` write lock where a read-locked
  `existingPMAsLocked` hit would do?
- Ask: is MM work bounded by `ar`? Find holes with
  `vmas.LowerBoundLargeEnoughGap`, not `VirtualMemorySizeRange`; clip PMA
  walks to the VMA range intersected with `ar`. When the caller needs one
  word, map only the page that holds it, not the whole PMA. To measure, fork twice, unmap alternating pages in a child, and time one
  whole-range call.
- Ask: does a kernel walk cover `Root.tgids` or every task's mutex where the
  caller's PID namespace or a private-resource fast path would do? Can an
  unfinished reclaim scan cause an OOM kill?
  Does code under `TaskSet.mu` call into an MM (`MaxResidentSetSize` takes
  `activeMu`)? The lock order allows it, but a slow `activeMu` holder then
  stalls fork and exit. Take the MM under `t.mu`, drop both locks, then
  call.
- Anchors: `pkg/sentry/mm/syscalls.go` `HandleUserFault`,
  `VirtualMemorySizeRange`; `pkg/sentry/mm/pma.go` `existingPMAsLocked`;
  `pkg/segment/set.go` `LowerBoundLargeEnoughGap`

## Kernel lock order

(Adds to probes.md, "Calls made under a lock".) Under `TaskSet.mu`,
`SignalHandlers.mu`, `Task.mu`, or `FSContext.mu` (order in `kernel.go`),
no `DecRef`, `TaskImage` release, or cgroup path: they take VFS locks.
- Ask: does the diff do any of these under a kernel lock? Does it call `handleOrphan`, which locks every member's signal
  mutex, shared by thread groups cloned with `CLONE_SIGHAND`?
- Ask: does a `defer` registered after `defer cu.Clean()` run before its
  unlock? Does the diff lock a user namespace and its parent (one class)?
- Anchors: `pkg/sentry/kernel/fs_context.go` `SetWorkingDirectory`;
  `pkg/sentry/kernel/sessions.go` `handleOrphan`

## PMA extents are not pages

A PMA or a batched mapping can cover pages that Linux treats as unpopulated
or file-backed. `getPMAsInternalLocked` can copy a whole range on one COW
fault; `MProtect` keeps PMAs after unmapping. Batching also makes first
touches cheap.
- Ask: does a guest-visible result read PMA presence or `private`: `PF_PROT`,
  the arm64 fault status, a shared futex key, or whether a
  `MAP_POPULATE|MAP_NONBLOCK`, `MCL_ONFAULT`, or device
  `PlatformEffectPopulate` mapping sees file writes? Touch one page, then act
  on its neighbor. Is the copied range the addressed range or the PMA?
- Ask: does a fault now map one page (a new `PlatformEffect`)? First touches
  of 32 MiB went from 16 ms to 900 ms on ptrace. Is expansion bounded by
  `MapUnit()`? With 64 KiB pages, `hugepageAligned` gives 512 MiB.
- Ask: can fork make pinned pages copy-on-write? The parent's next write
  moves it off the page the device uses. `Fork` must copy them (`hasPinned`).
- Anchors: `pkg/sentry/mm/pma.go` `getPMAsInternalLocked`, `hugepageAligned`,
  `MemoryManager.Pin`; `pkg/sentry/mm/address_space.go` `asyncLoadMapUnit`;
  `pkg/sentry/memmap/memmap.go` `PlatformEffectPopulate`

## Segment edits and iterators

A field written through an iterator changes the whole merged segment.
`Unmap`, `Insert`, a merge, or a dropped lock invalidates held iterators.
- Ask: before setting a field through a VMA or PMA iterator, is the segment
  isolated to the changed range (`Isolate`, then `Unisolate`)? Otherwise the
  next VMA gets the flags, or a read-only page becomes writable.
- Ask: after `Unmap`, `Insert`, a merge, or a dropped lock, is an iterator
  reused without a new lookup and an `Ok()` check?
- Anchors: `pkg/segment/set.go` `Isolate`, `Unisolate`;
  `pkg/sentry/mm/syscalls.go` `MRemap`, `madviseMutateVMAs`

## VMA limits and commitment

(Adds to probes.md, "Resource accounting and limits".) gVisor enforces no
map count limit and no commit budget; procfs reports fixed values. Linux
checks both before `MAP_FIXED` or fixed `mremap` touches the old mapping.
- Ask: if the diff adds a map count limit: does it charge a split that a merge cancels? When a split
  would exceed the limit, Linux's `madvise` returns `EAGAIN`; `mmap`,
  `mremap`, `mprotect`, and `mlock` return `ENOMEM`. A hole is `ENOMEM`. Does a direct segment edit keep `maxGap`?
- Anchors: `pkg/sentry/mm/syscalls.go` `MMap`, `MRemap`

## Check and change under one lock

(Adds to probes.md, "Validate, then commit".) Keep the policy in the
mechanism package, not in `sys_*.go`.
- Ask: does the check read fields that `IPC_SET` changes under another lock?
  After `IPC_RMID`, does a query return `EIDRM`? Is a retained value
  (`SCHED_FLAG_KEEP_POLICY`, an initial cgroup) rechecked under the lock that
  covers enrollment?
  Does a control RPC open a path before checking its type?
- Ask: does the diff write shared state from a read path (under a read
  lock, or in a seqcount reader)? Take the exclusive lock and check that
  the state is still the one that was read, as the overflow reset in
  `CalibratedClock.GetTime` does.
- Anchors: `pkg/sentry/kernel/shm/shm.go` `Shm.MarkDestroyed`;
  `pkg/sentry/kernel/ipc/registry.go` `Registry.Remove`

## Task identity across exec, exit, and PID namespaces

Exec replaces `tg.signalHandlers`. `runExitMain` drops the task's reference
to its FD table while the task is still listed. PIDs are per namespace.
- Ask: does code unlock `tg.signalHandlers.mu` after re-reading the field?
  Use `tg.signalLock()`. Does another task use, or take a reference on, the
  FD table that `runExitMain` released?
- Ask: is a PID or PGID stored as an integer and returned in another namespace
  (`shm_lpid`, `tcgetpgrp`)? Does a failed first allocation roll back PID 1?
  `TaskWithID` returns zombies; is `ExitState() < TaskExitZombie` checked?
  `IDOfProcessGroup` returns 0 for a group that the namespace can't see.
  Does that 0 reach a filter where 0 means "any" (`WaitOptions.SpecificPGID`:
  `wait4(0)` then reaps every child)?
- Anchors: `pkg/sentry/kernel/thread_group.go` `signalLock`;
  `pkg/sentry/kernel/task_exit.go` `runExitMain`;
  `pkg/sentry/kernel/task_start.go` `assignTIDsLocked`

## Other tasks' fields and new tasks

(Adds to probes.md, "Fields owned by another task or object" and "Publish
when complete, unwind on failure".) A thread group can be reaped between two
`TaskSet` lock acquisitions. After `assignTIDsLocked`, others can signal,
wait for, or freeze a new task.
- Ask: for a field read on `Leader()`, a sibling, or a pidfd, ptrace, or
  procfs target, is the lock named in its comment held? Does the diff call
  `ThreadGroupWithID` and `PIDNamespacedIDs` in separate critical sections?
- Ask: can a step after `assignTIDsLocked` fail (pidfd copy-out, cgroup
  charge) without `failCloneAfterTaskCreation`? Is `tg.processGroup` set
  before `decRefWithParent` reads it?
- Anchors: `pkg/sentry/kernel/threads.go` `ThreadGroupWithID`;
  `pkg/sentry/kernel/task_clone.go` `failCloneAfterTaskCreation`

## Stops and fatal signals

gVisor decides that a signal is fatal when a task dequeues it, not when it
is sent. `canReceiveSignalLocked` skips a stopped task. Among fatal
signals, only SIGKILL (`killLocked`, killable stops only) and the wake of
frozen tasks end a stop when the signal is sent; SIGCONT ends a group stop.
New stop and `run*`
types must be saved (see `mech/kernel.md`, "Lifecycles and state
machines"); only the `_save` test variants catch a miss.
- Ask: how does a default-fatal signal reach a task in the new stop? A
  signal whose action is terminate ends a cgroup freeze
  (`wakeFrozenTasksForFatalSignalLocked`); a core-dump signal leaves the
  task frozen until thaw. A fatal signal that
  is dropped at dequeue does not kill the group: a known difference, not a
  finding.
- Ask: replay the exact sequence (stop, `wait4`, seize, interrupt,
  `SIGCONT`, `wait4`; a handled signal pending, then freeze; a fatal signal
  while stopped; write the freeze file, then read the state at once). Name
  the stop type at each step. On `SIGCONT`, a seized task leaves group stop
  only from a listening `*ptraceStop`, so seize must not leave it in
  `*groupStop`.
- Anchors: `pkg/sentry/kernel/task_signals.go` `canReceiveSignalLocked`,
  `wakeFrozenTasksForFatalSignalLocked`, `frozenStop`;
  `pkg/sentry/kernel/task_exit.go` `killLocked`

## Errno order and capability namespace

(Adds to probes.md, "Behavior that existing callers see".) Linux validates
arguments before it allocates resources or checks ownership.
- Ask: did `EBADF`, `EMFILE`, `EPERM`, `EPIPE`, or `EINVAL` move relative to
  the others (a range check before the FD lookup)? Does an early rejection
  skip a side effect? gVisor's own "not supported" `EINVAL` goes after the
  permission check: a valid request on another user's thread still returns
  `EPERM`.
- Ask: does a capability check use the initial namespace
  (`HasRootCapability`) or the target's (`HasCapabilityIn`)? Does an address
  check use the guest's task size, not `mm.layout.MaxAddr`?
- Ask: does a call that used to fail now succeed (a new `madvise` advice)?
  Runtimes act on the old error: jemalloc falls back, and Ruby reused
  stacks after a failed `MADV_FREE`, so a synchronous decommit made it 8.5
  times slower. Ask which runtimes call it, and for a benchmark against the
  old error and native Linux.
- Ask: do both `sethostname` and `setdomainname` have the check? Does SysV IPC removal return the
  registry error and remove an index only after the ownership check?
- Anchors: `pkg/sentry/kernel/task_identity.go` `HasRootCapability`,
  `HasCapabilityIn`

## Guest integers and the allocations they size

(Adds to probes.md, "Untrusted values".)
- Ask: is a guest value narrowed (a `uint64` limit to `int32`) or left
  unsigned where Linux sign-extends (`FUTEX_WAKE_OP` fields)? Can a failing
  call (`close` of a high unopened descriptor) still grow a table?
- Anchors: `pkg/sentry/kernel/fd_table_unsafe.go` `FDTable.set`;
  `pkg/sentry/kernel/futex/futex.go` `atomicOp`

## Checkpoint lifecycle and inspection

Each stage (TPU, exec hook, CUDA) registers its undo after it succeeds and
gets one resume. Several callers own `Kernel.Pause`. `state.Load` runs
restore callbacks even for objects the root never references.
- Ask: who runs each undo, how often? Try a failed save, then Pause/Resume; a
  hookless checkpoint while an undo is pending; a final unpause by another
  caller. Does a deferred hook's result reach `WaitRestore`?
- Ask: when some tasks already detached and a later step fails, are they
  restored first? With `--leave-running` the source keeps running. Undo
  only a failed checkpoint, where the application continues; a failed
  resume or restore returns the error.
- Ask: for each structure that a checkpoint or restore walk visits, which
  lock does its field comment name? Which objects can't the walk reach (an
  unlinked but open tmpfs file, a timerfd held only in a queued
  `SCM_RIGHTS` message)? Do saved reference counts include references from
  objects that restore drops?
- Anchors: `pkg/sentry/control/state.go` `preSave`, `PostResume`;
  `pkg/sentry/kernel/kernel.go` `SaveRestoreExecConfig`;
  `pkg/sentry/kernel/kernel_restore.go` `OnCheckpointAttempt`;
  `pkg/state/state.go` `Load`

## Checkpoint codec callbacks

The graph decoder queues load callbacks that can change a value after it is
decoded. A copy taken earlier keeps the old value; scratch reused early is
overwritten.
- Ask: is a value copied (`SetMapIndex`, an interface data word, a callback
  argument) before queued callbacks that change it run? Is pooled scratch
  returned while a callback or nested `LoadValueTo` can reach it?
- Ask: can `Save` succeed on a value `Load` rejects (a named and a plain view
  of one map, a recursive unregistered type)?
- Anchors: `pkg/state/graph_decode_values_unsafe.go` `decodeMap`,
  `decodeInterface`; `pkg/state/graph_decode_unsafe.go` `valueScratch`

## vDSO clock continuity

(Adds to probes.md, "Save/restore".) A vDSO read must never go below what the
syscall path returns (`monotonicLowerBound`).
- Ask: try a syscall read, then a vDSO read, after `Timekeeper.Pause` and
  resume, 60 s idle, host suspend between samples (TSC keeps counting), and a
  ±2 s realtime step. Is a correction extrapolated over the gap? Can a step
  reach the frequency that checkpoint saves? Does the change add an atomic operation to `GetTime`, which every
  clock read runs?
- Anchors: `pkg/sentry/kernel/timekeeper.go` `monotonicLowerBound`,
  `SetClocks`, `startUpdater`; `pkg/sentry/time/calibrated_clock.go`
  `CalibratedClock.Update`; `pkg/sentry/kernel/vdso.go` `vdsoParams`

## Fault state in signal frames

Linux records the trap number, error code, and syndrome on the thread when it
decides to signal; later signals show them until the next exception.
Synchronous signals go before pending ones.
- Ask: is fault metadata carried in the signal queue or ptrace stops instead
  of the task? Does a new exception (`hlt`) reuse stale values? Does
  `State.Fork` copy a new field?
- Ask: is the access right per platform (ptrace sees a write only on the
  second fault, `lastFaultAddr`)? Check `BusError`→SIGBUS and host SIGBUS.
  Is a kernel-address fault sanitized (arm64 KVM upper-half mappings)?
- Anchors: `pkg/sentry/kernel/task_run.go`; `pkg/sentry/arch/signal_amd64.go`
  `SignalSetup`; `pkg/sentry/arch/arch_x86.go` `State.Fork`;
  `pkg/sentry/platform/ptrace/ptrace.go`

## Platform stubs and Switch

The Sentry is PID 1 and traces each systrap stub; a reaped PID can be reused.
Time spent in `TaskGoroutineRunningApp` counts as guest user time.
- Ask: is a PID signaled after it may be reaped? A nonblocking wait can
  return a ptrace stop. Are adopted workers reaped, on the tracer thread?
- Ask: can `Unmap` return before the host `munmap`? Is the context region
  mapped while a late `interruptStub` wakes it (`aliveMu`)? Does a failed
  optional worker kill a live address space? Does fork map construction
  errors to an errno (`ExtractErrno` panics)?
- Ask: does a new host call fit the Sentry filter (no `openat`)? Is a new FD
  class in `pkg/test/sandboxposture`? Is fault work inside `Switch` charged
  to the Sentry, not `ITIMER_VIRTUAL`?
- Ask: do host failures from an OOM kill, a pids limit (`EAGAIN`), or the
  freezer (seccomp notify `ENOENT`) mark the subprocess dead and return a
  bare errno, not panic or call `BugTracebackf`? Is a field of guest-writable
  sysmsg memory read once (`ThreadID` in `NotifyInterrupt`)?
- Anchors: `pkg/sentry/platform/systrap/subprocess.go` `aliveMu`,
  `kickSysmsgThread`, `numSysmsgStacksOutOfUse`,
  `handlePtraceSyscallRequestError`;
  `pkg/sentry/kernel/task_syscall.go` `ExtractErrno`;
  `pkg/sentry/kernel/task_sched.go` `TaskGoroutineRunningApp`

## Test validity

- Unit test for syscall surface, or a fixture that bypasses the path: ask
  for a syscall test.
- One-page tests miss PMA batching; `ThreadGroups()` map order passes by
  chance; clock benchmarks must warm clocks to ready.
- Platform tests leak traced stubs; stop workers before `Destroy`.
- `TotalUsage` is the backing file's block count; tests on it break with
  shmem THP or ext4 ACLs. A page committed and freed before a scan counts
  in no memory kind.

## Environment matrix

- arm64: `mm_test` does not run on the 64 KiB CI queue. Also check 52-bit
  virtual addresses (VA52). gVisor supports only 4 KiB and 64 KiB host
  pages (`hostarch.IsSupportedPageSize`).
- Platforms: ptrace (write on second fault), systrap, KVM (upper-half
  mappings, reserved vCPU); five-level hosts with a four-level guest.
- Restore: eager, lazy, or throttled load. Host: `waitid(P_PIDFD)` needs
  5.4; FXSAVE-only hosts; QEMU user mode.
- Host: `shmem_enabled=always` changes memfd usage; a full host tmpfs or disk
  under a disk-backed filestore raises SIGBUS through the internal mapping
  (`zeroDiskBacked`); arm64 pointer authentication on KVM; arm64 timer
  frequencies far from 2 GHz.

## Design rules

- Record a decision's state once, on the owning object, where the decision is made; don't carry it through queues, ptrace stops, or checkpoint state.
- Per-thread arch state goes in `arch.State` next to `Regs`, so that `State.Fork` copies it. ABI constants go in `pkg/abi`.
- Keep a permission or ownership check in the mechanism package, not split with `sys_*.go`.
- When a function takes over a reference, say so in its doc comment; put `IncRef` outside the `if` with its cleanup right after.
- Pass restore-only data as arguments (`postRestore`), not in the kernel, which is saved.
- Use the existing accessors instead of a second `t.mu` critical section; keep a counter instead of retaining objects when only the count is read.
- Don't alias calls whose semantics differ (`MADV_FREE` is not `MADV_DONTNEED`). Justify magic constants with measurements.
- Use one decision function or helper where the diff copies the same checks or ref-count block into several places.
- Don't put side effects in getters or new work in `init`; extend the interface instead.
