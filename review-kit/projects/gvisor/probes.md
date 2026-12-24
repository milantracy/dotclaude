# gVisor mechanism probes

Part of the gVisor review overlay (`review.md`). Read by the code-reviewer
agent: each reviewer reads only the probes for its lens.

This file has the probes that apply to any part of gVisor. The deeper
probes for each subsystem are in `probes/` in this directory. This table
is the only list of which file covers which paths. Each entry is a path
prefix from the repository root. Read every file whose row matches a path
in the diff (a path can match more than one row), and in each file only
the sections that its table gives your lens:

| Diff touches | File |
|---|---|
| `pkg/sentry/vfs`, `pkg/sentry/fsimpl`, `pkg/sentry/fsutil`, `pkg/fsutil`, `pkg/sentry/fscheckpoint`, `pkg/sentry/kernel/fscheckpoint.go`, `runsc/boot/fscheckpoint.go`, `pkg/sentry/kernel/pipe`, `pkg/sentry/syscalls/linux/sys_splice.go`, `pkg/sentry/syscalls/linux/sys_xattr.go`, `pkg/lisafs`, `runsc/gofer`, `runsc/cmd/sandboxsetup/gofer_mount.go` | `probes/fs.md` |
| `pkg/sentry/kernel`, `pkg/sentry/mm`, `pkg/sentry/pgalloc`, `pkg/sentry/memmap`, `pkg/sentry/platform`, `pkg/sentry/arch`, `pkg/sentry/time`, `pkg/sentry/syscalls`, `pkg/sentry/control`, `pkg/sentry/usage`, `pkg/sentry/hostmm`, `pkg/sentry/loader`, `pkg/sentry/state`, `pkg/sentry/ktime`, `vdso`, `pkg/state`, `pkg/safemem`, `pkg/usermem`, `pkg/hostarch`, `pkg/segment`, `pkg/ring0` | `probes/kernel-mm.md` |
| `pkg/tcpip`, `pkg/sentry/socket`, `pkg/sentry/inet`, `pkg/sentry/syscalls/linux/sys_socket.go`, `pkg/sentry/devices/tundev`, `pkg/xdp`, `pkg/buffer`, `test/packetimpact`, `test/packetdrill`, `test/rtnetlink` | `probes/net.md` |
| `runsc` (except `runsc/gofer`), `sandboxexec`, `pkg/shim`, `shim`, `pkg/urpc`, `pkg/seccomp`, `pkg/bpf`, `tools`, `images`, `.buildkite`, `.github`, `Makefile`, and `BUILD` or `*.bzl` files under `runsc` or `tools` or at the repository root | `probes/runsc.md` |
| `pkg/sentry/devices/nvproxy`, `pkg/sentry/devices/tpuproxy`, `pkg/sentry/devices/rdmaproxy`, `pkg/abi/nvgpu`, `pkg/abi/tpu`, `pkg/abi/ib`, `pkg/abi/gasket`, `pkg/rdma`, `test/gpu` | `probes/devices.md` |
| `test/syscalls`, `test/rtnetlink`, `test/util`, `test/runner`, `test/e2e`, `test/root`, `test/benchmarks`, `pkg/test` | `probes/syscall-tests.md` |

Some packages serve every subsystem and have no file of their own:
`pkg/sync`, `pkg/refs`, `pkg/waiter`, `pkg/context`, `pkg/errors`,
`pkg/cleanup`, `pkg/atomicbitops`, and `pkg/abi/linux`. For a diff there,
use the probes in this file and `mech/primitives.md`, find the callers that
the change affects, and read the files for the callers' paths.

Each file's table says who reads its sections. "Test validity" goes to the
tests lens (and catch-all), except in `probes/syscall-tests.md`, where most
sections also go to correctness: the diff changes test code, and whether
those tests are valid is part of the change's correctness.

For each probe that the diff touches and your lens covers, trace it
through the code. Report only what you can trigger (the "Finding standard"
in `review.md`). Under CHECKED, name the probes that you traced on one
line, by heading only. Add detail (the entry points and paths that you
followed) for at most the three probes closest to the diff, one line
each.

Read only the sections for your lens: Grep for the `## <probe>` heading,
then Read that range. The table lists every lens that reads a probe. A
lens that isn't in the table (style-description, docs) reads none, unless
its objective names some.

| Probe | Lenses |
|---|---|
| Lifetimes and references | correctness, catch-all, concurrency |
| Save/restore | correctness, catch-all, security |
| Locks, blocking, and wakeups | correctness, catch-all, concurrency, performance |
| Sentry-to-host boundary | correctness, catch-all, security, hardening |
| `runsc` lifecycle and persisted state | correctness, catch-all, security |
| Resource accounting and limits | correctness, catch-all, security, performance |
| Bounded work under locks | correctness, catch-all, performance, security |
| Validate, then commit | correctness, catch-all, concurrency, security |
| Behavior that existing callers see | correctness, catch-all, design |
| Environment matrix | correctness, catch-all, tests |
| Hot-path side effects | performance |
| Untrusted values | correctness, catch-all, security |
| Calls made under a lock | correctness, catch-all, concurrency |
| Publish when complete, unwind on failure | correctness, catch-all, concurrency |
| Every entry point and sibling | correctness, catch-all, concurrency, security |
| Restore on a different host | correctness, catch-all, security |
| Fields owned by another task or object | correctness, catch-all, concurrency |

## Lifetimes and references

- On every return, failure, and retry path: does each `IncRef` have its
  `DecRef`, and each registration its removal? Is `pkg/cleanup` used where
  there are several steps? A leaked `pkg/refs` reference fails
  `--ref-leak-mode` even when `Destroy()` is empty (only kernfs inodes
  embedding `InodeNoopRefCount` are exempt).
- `TryIncRef` and speculative counts: can a failed attempt take the count
  to zero without running the destructor? Only `DecRef` runs it.
- Reachability: does a closure, goroutine, or field keep a large object
  alive after its last use (a reader and its buffer, decoded specs, a whole
  `restorer`)? Can the wait that keeps it alive last for the sandbox's
  lifetime?
- Host FDs and mappings: is each one closed on error, and pinned across
  unlocked I/O?

## Save/restore

- Ordering in `afterLoad` and restore hooks: does the hook read the clock,
  arm a timer, or call into a subsystem that isn't ready yet? For example,
  `Kernel.LoadFrom` (`pkg/sentry/kernel/kernel.go`) calls `SetClocks` only
  after `state.Load` returns. A hook that reads `NowMonotonic` before that
  panics if `Timekeeper.afterLoad` hasn't run yet, and blocks restore if
  it has (`Timekeeper.GetTime`).
- In-flight work at save time: pending packets, queued I/O, async page
  loads (`pkg/sentry/pgalloc/save_restore.go`), partial reassembly. Is it
  saved, dropped, or does it stop the checkpoint?
- With lazy or async page loading: can the application change a page that
  is still unloaded (`MADV_DONTNEED`, unmap, decommit), so that a later load
  brings back stale data?
- Formats with a compatibility promise: the filesystem checkpoint files
  and the pgalloc metadata must still load from binaries up to 12 months
  old, so a layout change needs a version bump (`.gemini/styleguide.md`).
  The main state stream has no such promise: it loads only into a binary
  with the same schema. `state:"nosave"` fields must be rebuilt.
- Readiness: can a restored sandbox reach the state that later operations
  (start a subcontainer, `runsc update`) need, while background loading
  continues?
- A checkpoint that reports success must be restorable. Reject state that
  restore can't rebuild at save time, not at restore.
- State that was published and then reset on restore (a shared page, a
  cached value): what does a reader see before the first update? The zero
  value must mean "not ready" and make the reader fall back.
- A restore must not give the workload more than the destination allows
  (security state, device grants, limits saved in the checkpoint).

## Locks, blocking, and wakeups

- Is a lock held across a host syscall, a gofer RPC, a checkpoint read, or
  a wait? Who else takes that lock, and on which path?
- When the diff *stops* holding a lock across a wait or I/O: list every
  operation that the lock used to serialize with the waiter (discard,
  fork, destroy, a second fault), and check that each one is safe while
  the wait is in progress. After the wait, revalidate what the lock
  protected.
- Recursive read locks deadlock once a writer is queued. Under
  `--config=lockdep`, a second `Lock` or `RLock` of the same class on one
  goroutine panics, also on a different object, unless it uses
  `NestedLock`. Lockdep tracks only the generated mutex types
  (`declare_mutex`); it doesn't see a plain `sync.Mutex`. The checklocks
  analyzer (nogo) doesn't report a double `Lock` or an unbalanced `Unlock`
  of a `pkg/sync` mutex; trace those by hand. `nogo.yaml` also suppresses
  three checklocks reports for the repository's code: "return with
  unexpected locks held", "incompatible return states", and "may require
  checklocks annotation". So nogo doesn't stop a function that returns with
  a lock still held: trace the lock state at each return by hand. The
  `checklocks` build tag panics on a double lock at run time, but only on
  paths that a test runs.
- Lock order across callers and callbacks; compare with existing orders
  (for example `Inotify.mu` → `Watches.mu` → `Inotify.evMu`).
- `waiter.Queue`: can a registration miss a notify? Can a sender write to a
  closed channel? Can repeated releases be missed by a queued waiter?
- Does a blocking wait hold a host thread per caller?
- `checklocks` annotations, also in test code: does the test read a field
  without its lock?

## Sentry-to-host boundary

Treat the Sentry as compromised.
- Does `runsc` (on the host) read data that the sandbox can write (a file, an
  FD, an urpc reply)? Is its size bounded *while reading*, before it is
  decoded or allocated?
- New host syscalls, wider seccomp filters (`runsc/boot/filter`), new
  capabilities, or opens without `O_NOFOLLOW` / `O_CLOEXEC`: at least a RED
  FLAG until justified. This is a rule finding (`review.md`, "Finding
  standard") for any lens that reports it: no trigger is needed.
- Can a compromised Sentry do more after the change than before it?
- Label each security finding with the attacker prerequisite and the impact
  category (`REVIEW.md` Review 4, `SECURITY.md`).

## `runsc` lifecycle and persisted state

- Side effects before validation: does a step create a file, cgroup, or
  mount (especially with `O_EXCL`) before a check that can fail? Can the
  user then retry, or does the retry fail on the leftover?
- Persisted container state (`runsc/container/state_file.go`): does a
  second `runsc` command load the state, change one field, and write back a
  stale copy of another? Does `Container.reloadLocked` reload the new
  field?
- Status values: can one saved status mean two things (for example
  `Created` after a failed poststart hook)?
- Concurrent CLI commands on the same sandbox, and work done under the
  saver lock that `Destroy` also needs.
- Each runtime setup on its own: k8s with the systemd or cgroupfs driver,
  Docker, standalone `runsc`, cgroup v1 and v2, rootless. Bugs hide in the
  setup the author didn't test.
- Order of cgroup writes: does a new order make a valid update fail (for
  example lowering `cpu.max` while the old `cpu.max.burst` is larger)?

## Resource accounting and limits

- Memory and cgroup accounting after the change: are pages charged once,
  released, and visible to `memory.current`?
- Is a per-socket charge used to bound a queue that many sockets share?
- Can sandbox-controlled input make a queue or map grow without a bound, or
  cost more per operation (a scan under a lock on each enqueue)?

## Bounded work under locks

- Name the lock and the loop bound. Is the cost proportional to the
  requested range or object, or to every VMA, PMA, task, NIC, or dentry in
  the sandbox? Can an unprivileged guest make that number large
  (fragment with `mprotect`, fork, leave zombies, fill a cache)?
- Is a scan that holds a lock given a budget and a cursor to resume? An
  unfinished scan must not be treated as "nothing found".
- Is a total kept incrementally, or recomputed by a scan on each
  operation?

## Validate, then commit

- Check and act under the same lock: does the check read state that
  another path changes under a lock the check doesn't hold? Is the lock
  dropped between the check and the change?
- Resolve once and act on the object that passed the check: a path
  resolved twice, or a name looked up again, can reach a different object.
  Opens can have side effects (a FIFO registers a reader, a device runs its
  open handler), so check the type before the open.
- Check budgets and limits before destroying the old state (`MAP_FIXED`
  over an existing mapping, a replace that unmaps first). On failure, is
  the old state intact?
- Partial progress with an error (a fault after a prefix was copied, an
  interrupt mid-operation): do the offsets, queues, and counters advance by
  exactly what was reported? Do the side effects of the committed prefix
  still run (wakeups, SUID clearing, size changes)?

## Behavior that existing callers see

- Find every caller of the changed function, option, or code path
  (`git grep`). What did each one get before, and what does it get now?
  Look outside the PR's target: other socket types, other network stacks
  (netstack, hostinet, plugin), ordinary containers when the PR targets a
  special mode.
- A request that used to fail (`EOPNOTSUPP`, `EINVAL`) and now succeeds
  without effect is a regression: the caller can no longer detect that its
  setting didn't apply.
- Counters and `/proc` / `/sys` values: same row, same moment, and same
  conditions as Linux (`/proc/net/snmp` vs `/proc/net/snmp6`).

## Environment matrix

- Arch: on arm64, `hostarch.PageSize` is a `uintptr` variable, not an
  untyped constant, so mixed-type arithmetic that compiles on amd64 fails.
  With 64 KiB pages, `hostarch.HugePageSize` is 512 MiB.
- Platforms: systrap, KVM, ptrace.
- Native kernels in syscall tests: see `probes/syscall-tests.md`, "Native
  kernels and host configs".

## Hot-path side effects

- Does the change add work for workloads that don't use the new feature
  (an extra clone, allocation, map lookup, or lock on every packet or
  syscall)? Name the path and the measurement that would show it.

## Untrusted values

Values from outside the Sentry's trust: syscall arguments, user memory,
packets, netlink and iptables blobs, FUSE replies, and device ioctl
sizes. At the gofer and at `runsc`, values from the Sentry.
- For each new index, slice, narrowing cast, `count * size`, allocation,
  or `panic`: what happens with 0 bytes, one byte short, the maximum plus
  one, a negative value, and the other address family or file type?
  Compute bounds in 64 bits, and reject before allocating.
- Can another path reach this code without the check it relies on (a
  forwarded or ICMP-embedded packet, loopback, a second FD type)? Is the
  value read twice, so that a concurrent writer changes it between the
  check and the use?
- Does an error that came from the peer or the host reach a consumer that
  panics on unknown values? `kernel.ExtractErrno` panics on an error that
  is not an errno, and a `fmt.Errorf` wrap is enough. Reject bad input from
  the guest, a peer, or a FUSE server with an errno, or drop and count it.
  `log.BugTracebackOnce` is for gVisor bugs, not bad input (its doc says so).

## Calls made under a lock

- List what the new code calls while it holds each lock. These can take
  other locks or block: a final `DecRef` (it runs the release hook, sends
  inotify events, and can take filesystem locks), `TaskImage` release,
  rendering a cgroup or file path (also as a log argument, which is
  evaluated even when the log level is off), `Watches.Notify`, waiter
  callbacks, `Readiness`, timer `Set`, and copies to or from user memory
  (a fault takes `MemoryManager.mappingMu`, which `mm`'s order ranks
  before `TaskSet.mu`, then `activeMu`).
- Is each of those ranked after the held lock in the documented order (the
  `Lock order` comment at the top of the package)? If not, collect the
  references and release them after unlocking.
- `defer` runs last in, first out: does a cleanup registered after the
  unlock's `defer` run with the lock still held?
- A panic under a deferred unlock can turn into a silent hang when the
  unwind path takes the same lock.

## Publish when complete, unwind on failure

- Find the point where the new object becomes visible to other
  goroutines (a map insert, a list push, `assignTIDsLocked`, a registry, a
  reply to an urpc caller). Every step that can fail, and every field that
  others read, must come before it.
- For each error return after the first side effect: what stays behind (a
  created file or device, a held lock, a half-moved link; references and
  registrations are in "Lifetimes and references")? What do concurrent
  readers see, and can any of it be nil?
- Is anything released twice on the error path (an FD closed by both the
  helper and the caller, a root destroyed and then `DecRef`'d)?
- Are goroutines that wait on the object released when setup fails?

## Every entry point and sibling

- Several paths usually reach the same operation. Find them all and check
  that each one has the new check or fix: sibling syscalls (`clone`,
  `unshare`, `setns`; `openat` and `openat2`), both TCP accept paths (with
  and without SYN cookies), each socket type behind one implementation,
  each filesystem implementation, each FD type that reaches a handler, and
  the IPv6 counterpart. A sibling needs the fix only if it supports the
  operation (a read-only filesystem never reaches a truncate fix).
- Find every path that reaches the same data and skips the changed
  function: read, `mmap`, cached entries, `fsync`, a reopen.
- For a new enum value, flag, or capability: grep every `switch` and table
  that consumes the set. Does one panic on, or silently drop, the new
  value?
- When a helper's contract changes (who owns the reference, which lock is
  held), find every caller in the checkout, and say in the finding that
  the contract changed: callers added on `master` since the fork point
  still compile, and only the coordinator's merge check sees them.

## Restore on a different host

(Adds to "Save/restore".) The destination can have other NICs, devices,
device numbers, sysctls, kernel version, and ports in use.
- What does restore do when it can't rebuild one object? It must fail that
  object (close the socket, mark the FD dead) with a warning, and not panic
  the Sentry. A panic is right only for state that the code can't produce.
- Does a saved field hold a secret, a host FD number, a host path, or a
  value derived from the source host? Re-derive it on the destination, or
  reject the restore with the old and new values in the error.
- Are saved and current configurations compared by meaning (nil and empty
  are equal, order doesn't matter, values that differ by node are
  skipped), and for every container, not one?
- Can the workload keep an object alive that makes every checkpoint fail?

## Fields owned by another task or object

- For each field read or written on an object that the caller doesn't own
  (another task, a sibling thread, a parent dentry, a mount): which lock
  does the field's comment or `+checklocks` annotation name, and is it
  held? "Owned by the task goroutine" allows lock-free reads only on that
  goroutine.
- Are related fields read under one acquisition, so that they are
  consistent with each other?
- A prose `Preconditions:` comment is not checked. For a new guarded field
  or a new locked helper, ask for `+checklocks` annotations, and for an
  update of the package's lock-order comment when the diff adds a lock.
  When checklocks can't follow a lock, suppress it on the one line that
  needs it, with the reason; don't widen the method's annotation.
