# gVisor probes: Sentry kernel and memory

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").

| Section | Lenses |
|---|---|
| Async page loading | correctness, catch-all, concurrency |
| Lock scope and bounded work | correctness, catch-all, concurrency, performance |
| PMA extents are not pages | correctness, catch-all, performance |
| VMA limits and commitment | correctness, catch-all, performance |
| Check and change under one lock | correctness, catch-all, concurrency, security |
| Task identity across exec, exit, and PID namespaces | correctness, catch-all, concurrency |
| Errno order and capability namespace | correctness, catch-all, security |
| Checkpoint lifecycle and inspection | correctness, catch-all, concurrency, security |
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
- Ask: if the diff stops holding a lock across the wait, what did it order?
  Can a filesystem-private MemoryFile (tmpfs `filesystem.Release`) be
  destroyed during the wait? Does `Fork` (`FirstSharedRange`) treat the
  temporary reference as a pin?
- Ask: do destinations stay referenced until the reader drains, even when
  `Close` fails? After a fatal read error, does a new `LoadFrom` fail?
- Anchors: `pkg/sentry/pgalloc/save_restore.go` `asyncMemoryFileLoad`,
  `IsAsyncLoading`; `pkg/sentry/pgalloc/pgalloc.go` `cancelWasteLoad`,
  `FirstSharedRange`; `pkg/sentry/mm/syscalls.go` `MemoryManager.Decommit`;
  `pkg/sentry/fsimpl/tmpfs/tmpfs.go` `filesystem.Release`
- Seen in: #15721, #17473, #17990, #17991, #17992, #18561

## Lock scope and bounded work

(Adds to probes.md, "Locks, blocking, and wakeups" and "Bounded work under
locks".) `HandleUserFault` takes `activeMu` for writing, even for an
unrelated page. A scan under MM locks or `TaskSet.mu` blocks faults, or
blocks forks in other containers.
- Ask: is `activeMu` held across a checkpoint read, a gofer fill, or a wait?
  Does a hot path take the write lock where a read-locked
  `existingPMAsLocked` hit would do?
- Ask: is MM work bounded by `ar`? Find holes with
  `vmas.LowerBoundLargeEnoughGap`, not `VirtualMemorySizeRange`; clip PMA
  walks to the VMA range intersected with `ar`. When the caller needs one
  word, map only the page that holds it, not the whole PMA. A guest splits mappings into thousands of VMAs with `mprotect`.
- Ask: does a kernel walk cover `Root.tgids` or every task's mutex where the
  caller's PID namespace or a private-resource fast path would do? Does a
  reclaim scan keep apart "unfinished" and "no candidates" (an OOM kill)?
- Anchors: `pkg/sentry/mm/syscalls.go` `HandleUserFault`,
  `VirtualMemorySizeRange`; `pkg/sentry/mm/pma.go` `existingPMAsLocked`;
  `pkg/segment/set.go` `LowerBoundLargeEnoughGap`
- Seen in: #17253, #17842, #17949, #18486, #18489, #18455, #18579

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
- Anchors: `pkg/sentry/mm/pma.go` `getPMAsInternalLocked`, `hugepageAligned`;
  `pkg/sentry/mm/address_space.go` `asyncLoadMapUnit`;
  `pkg/sentry/memmap/memmap.go` `PlatformEffectPopulate`
- Seen in: #17932, #18082, #18368, #18403, #18608, #18610

## VMA limits and commitment

(Adds to probes.md, "Resource accounting and limits".) Linux checks the map
count and commit budget before `MAP_FIXED` or fixed `mremap` touches the old
mapping. Copies into user memory commit the whole destination first.
- Ask: on a failed check, is the old mapping intact? Does the
  `max_map_count` check charge a split that a merge cancels? When a split
  would exceed `max_map_count`, `madvise` returns `EAGAIN`; `mmap`,
  `mremap`, `mprotect`, and `mlock` return `ENOMEM`. A hole is `ENOMEM`. Does a direct segment edit keep `maxGap`?
- Ask: does `CopyOutFrom` charge `SHM_NORESERVE` pages a short read never
  writes, or consume stream data before a destination fault? Does a
  reservation take a shared mutex when `MinimumTotalMemoryBytes` equals
  `MaximumTotalMemoryBytes` (default runsc)?
- Anchors: `pkg/sentry/mm/syscalls.go` `MMap`, `MRemap`; `pkg/sentry/mm/io.go`
  `CopyOutFrom`; `pkg/sentry/usage/memory.go` `TotalMemory`
- Seen in: #16105, #18481, #18493, #18535, #18536

## Check and change under one lock

(Adds to probes.md, "Validate, then commit".) Keep the policy in the
mechanism package, not in `sys_*.go`.
- Ask: does the check read fields that `IPC_SET` changes under another lock?
  After `IPC_RMID`, does a query return `EIDRM`? Is a retained value
  (`SCHED_FLAG_KEEP_POLICY`, an initial cgroup) rechecked under the lock that
  covers enrollment?
  Does a control RPC open a path (FIFO, device) before checking its type?
- Anchors: `pkg/sentry/kernel/shm/shm.go` `Shm.MarkDestroyed`;
  `pkg/sentry/kernel/ipc/registry.go` `Registry.Remove`
- Seen in: #14401, #17127, #18086, #18331, #18646

## Task identity across exec, exit, and PID namespaces

Exec replaces `tg.signalHandlers`. `runExitMain` drops the FD table while the
task is still listed. PIDs are per namespace.
- Ask: does code unlock `tg.signalHandlers.mu` after re-reading the field?
  Use `tg.signalLock()`. Does a thread-group loop handle a nil FD table?
- Ask: is a PID or PGID stored as an integer and returned in another namespace
  (`shm_lpid`, `tcgetpgrp`)? Does a failed first allocation roll back PID 1?
- Anchors: `pkg/sentry/kernel/thread_group.go` `signalLock`;
  `pkg/sentry/kernel/task_exit.go` `runExitMain`;
  `pkg/sentry/kernel/task_start.go` `assignTIDsLocked`
- Seen in: #18537, #18326, #18455, #18489, #18466

## Errno order and capability namespace

(Adds to probes.md, "Behavior that existing callers see".) Linux validates
arguments before it allocates resources or checks ownership.
- Ask: did `EBADF`, `EMFILE`, `EPERM`, `EPIPE`, or `EINVAL` move relative to
  the others (a range check before the FD lookup)? Does an early rejection
  skip a side effect?
- Ask: does a capability check use the initial namespace
  (`HasRootCapability`) or the target's (`HasCapabilityIn`)? Does an address
  check use the guest's task size, not `mm.layout.MaxAddr`?
- Anchors: `pkg/sentry/kernel/task_identity.go` `HasRootCapability`,
  `HasCapabilityIn`
- Seen in: #16947, #17251, #18484, #18599, #18405

## Checkpoint lifecycle and inspection

Each stage (TPU, exec hook, CUDA) registers its undo after it succeeds and
gets one resume. Several callers own `Kernel.Pause`. `state.Load` runs
restore callbacks even for objects the root never references.
- Ask: who runs each undo, how often? Try a failed save, then Pause/Resume; a
  hookless checkpoint while an undo is pending; a final unpause by another
  caller. Does a deferred hook's result reach `WaitRestore`?
- Ask: when some tasks already detached and a later step fails, are they
  restored first? With `--leave-running` the source keeps running.
- Ask: does an inspector (`runsc statefile`) call `state.Load`? Callbacks can
  open host FDs. Are untrusted lengths and nesting bounded while read, while
  `MemoryFile.LoadFrom` keeps its exact-size read?
- Anchors: `pkg/sentry/control/state.go` `preSave`, `PostResume`;
  `pkg/sentry/kernel/kernel.go` `SaveRestoreExecConfig`;
  `pkg/sentry/kernel/kernel_restore.go` `OnCheckpointAttempt`;
  `pkg/state/state.go` `Load`; `runsc/cmd/sentry/forwardcmd/statefile.go`
- Seen in: #16509, #17916, #18500, #18653, #18660, #18429, #18571

## vDSO clock continuity

(Adds to probes.md, "Save/restore".) A vDSO read must never go below what the
syscall path returns (`monotonicLowerBound`). Zeroed params mean "not ready".
- Ask: try a syscall read, then a vDSO read, after `Timekeeper.Pause` and
  resume, 60 s idle, host suspend between samples (TSC keeps counting), and a
  ±2 s realtime step. Is a correction extrapolated over the gap? Can a step
  reach the frequency that checkpoint saves? Does the change add an atomic operation to `GetTime`, which every
  clock read runs?
- Anchors: `pkg/sentry/kernel/timekeeper.go` `monotonicLowerBound`,
  `SetClocks`, `startUpdater`; `pkg/sentry/time/calibrated_clock.go`
  `CalibratedClock.Update`; `pkg/sentry/kernel/vdso.go` `vdsoParams`
- Seen in: #14002, #18502, #18521, #18522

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
- Seen in: #17254, #18038, #18401, #18608, #18609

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
- Anchors: `pkg/sentry/platform/systrap/subprocess.go` `aliveMu`,
  `kickSysmsgThread`, `numSysmsgStacksOutOfUse`;
  `pkg/sentry/kernel/task_syscall.go` `ExtractErrno`;
  `pkg/sentry/kernel/task_sched.go` `TaskGoroutineRunningApp`
- Seen in: #17938, #18411, #18585, #18775, #18401, #18608

## Test validity

- Unit test for syscall surface, or a fixture that bypasses the path: ask
  for a syscall test. (#13982, #17261, #18082)
- `testutil.Boot` leaks a memfd per run; release it with `k.Release`.
  (#18268)
- nogo panics on promoted `threadGroupNode` fields in a `ThreadGroup`
  literal; checklocks loses a closure-captured `mm2`; `TryLock` under the
  checklocks tag panics. (#18110, #18491, #18407)
- One-page tests miss PMA batching; `ThreadGroups()` map order passes by
  chance; clock benchmarks must warm clocks to ready. (#18082, #18331, #18758)
- Platform tests leak traced stubs; stop workers before `Destroy`. (#17952)

## Environment matrix

- arm64: `hostarch.PageSize` is a `uintptr`; 64 KiB pages give 512 MiB huge
  pages, and `mm_test` does not run on the 64 KiB CI queue. Also check 16 KiB
  pages and 52-bit virtual addresses (VA52).
- Platforms: ptrace (write on second fault), systrap, KVM (upper-half
  mappings, reserved vCPU); five-level hosts with a four-level guest.
- Restore: eager, lazy, or throttled load. Host: `waitid(P_PIDFD)` needs
  5.4; FXSAVE-only hosts; QEMU user mode.

## Design rules

- Record a decision's state once, on the owning object, where the decision is made; don't carry it through queues, ptrace stops, or checkpoint state. (#18401, #18609)
- Per-thread arch state goes in `arch.State` next to `Regs`, so that `State.Fork` copies it. ABI constants go in `pkg/abi`. (#18038)
- Keep a permission or ownership check in the mechanism package, not split with `sys_*.go`. (#14401)
- When a function takes over a reference, say so in its doc comment; put `IncRef` outside the `if` with its cleanup right after. (#12055)
- Pass restore-only data as arguments (`postRestore`), not in the kernel, which is saved. (#14817)
- Use the existing accessors instead of a second `t.mu` critical section; keep a counter instead of retaining objects when only the count is read. (#18638, #18413)
- Don't alias calls whose semantics differ (`MADV_FREE` is not `MADV_DONTNEED`). Justify magic constants with measurements. (#15014, #18351)
