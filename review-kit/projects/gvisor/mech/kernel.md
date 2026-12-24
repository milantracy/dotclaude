# gVisor mechanism map: Sentry kernel (tasks, signals, syscalls)

Reference: read one `##` section, not the file (`review.md`, "Mechanism
probes"). Written against gVisor at `55fa800150`, rechecked at
`3b64c3b400`; some lines were corrected on 2026-12-23. The recheck missed
errors, so other lines can still be wrong or stale. Confirm a fact in the
code before a finding rests on it, and cite the code, not this file.

Paths are relative to `pkg/sentry/kernel/` unless given in full.

## Core objects and ownership

- `Task` (`task.go`). Created only by `TaskSet.NewTask` (`task_start.go`); callers are `Task.Clone` and `Kernel.CreateProcess`. Not refcounted: a `*Task` from `PIDNamespace.TaskWithID` is a plain pointer that can be exited or reaped at any time. Field rule (top of `task.go`): "owned by the task goroutine" means only it mutates (still under the named lock) and it may read without a lock. "Exclusive to the task goroutine" means no other goroutine may touch it at all. `runState`, `haveSyscallReturn`, `realSignalMask`, `signalStack`, `syscallRestartBlock`, `cleartid`, and `rseq*` are exclusive.
- `ThreadGroup` (`thread_group.go`). Created by `Kernel.NewThreadGroup`, which takes `pidns.IncRef()`. It becomes visible only after a successful `NewTask`. Released by the last exiter (`exitThreadGroup` returns true, then `tg.Release`).
- `TaskSet` and `PIDNamespace` (`threads.go`). One `TaskSet` per kernel. `PIDNamespace.tasks/tids/tgids/sessions/processGroups` are guarded by `owner.mu` (the TaskSet mutex). Invariant: a task visible in a namespace is visible in every ancestor.
- `SignalHandlers` (`signal_handlers.go`). Not refcounted. CLONE_SIGHAND shares the pointer, and exec always copies (`copyForExecLocked`).
- `FDTable` (`fd_table.go`) is refcounted with `FDTableRefs`. Its last `DecRef` runs `RemoveIf(all)`. `Get` returns an owned file ref (`TryIncRef` loop), and `Remove` transfers the table's ref to the caller.
- `auth.Credentials` (`auth/credentials.go`) are immutable once published. Change them by `Fork()`, edit the copy, then `t.creds.Store` (`commitIDChange`, `task_identity.go`). Readers use `t.Credentials()` (atomic) and need no lock.
- `TaskImage` (`task_image.go`) holds one MM user (`IncUsers` in `Fork`; `release` does `DecUsers` and nils the pointers).
- `TaskConfig` refs (`task_start.go`): on success `NewTask` transfers every ref in cfg to the task; on failure it releases them itself. The caller must not DecRef after either outcome.
- `ProcessGroup` and `Session` (`sessions.go`) use counts that require the TaskSet mutex for writing: `incRefWithParent`, `decRefWithParent`, `Session.DecRef`. Lookups (`ProcessGroupWithID`, `Session`) take no ref.
- `futex.Manager` (`futex/futex.go`) is one per address space. `privateBuckets` is `state:"zerovalue"`, so waiters are never saved. `sharedBucket` is shared through `Manager.Fork`.

## Locks

Documented order (`kernel.go` header):
`Kernel.extMu` → {`TTY.mu`, `ThreadGroup.timerMu` → ktime.Timer locks → {`TaskSet.mu` → `SignalHandlers.mu` → `Task.mu` → `FSContext.mu`; `runningTasksMu` → `Timekeeper.updateMu`}}.
- To lock several `SignalHandlers.mu`, first take `TaskSet.mu` for writing. To lock several `Task.mu`, first take all of their signal mutexes. Lockdep classes are in `BUILD` (`declare_mutex`): `task_mutex` has nested class `child` (`EnterInitialV1Cgroups` uses `NestedLock(taskLockChild)`), and `signal_handlers_mutex` has nested class `tg` (`handleOrphan` uses `signalHandlersLockTg`). A third task or signal mutex at the same time needs a new class, or lockdep panics. Lockdep records classes, not instances: after two same-class locks are taken in address order, `NestedUnlock` may release either one (`futex/futex.go` `unlockBuckets`).
- Other documented orders: `Kernel.checkpointMu` → `CheckpointWait.mu` (`kernel.go`); `ipc.Registry.Mu` → mechanism mu (`ipc/object.go`); `mm.mappingMu` → shm registry → `Shm.mu` (`shm/shm.go`); cgroupfs `tasksMu` → `signalHandlers.mu` (`task_cgroup.go` `ApplyFreezeTasksLocked`); fasync `regMu` → waiter-queue locks → `mu` (`fasync/fasync.go`). The cgroup registry mutex is a leaf (`cgroup.go` `CgroupRegistry.Register`): task creation takes it under the new thread group's signal mutex, so take no lock under it.
- `TaskSet.ForEachThreadGroup` holds TaskSet.mu for reading. Inside it, use `ForEachTaskLocked`, not `ForEachTask`: the second `RLock` deadlocks once a writer (`Pause`, fork, exit) queues.
- What the signal mutex guards: `Task.pendingSignals`, `signalMask` writes, `stop`, `groupStop*`, `trapStopPending`, `exitStatus` writes, and the seccomp pointer writes. It also guards `tg.exiting` (false to true only), `tg.exitStatus`, and `tg.tty`. `tg.tasks/tasksCount/activeTasks` need both: mutating them needs TaskSet.mu (write) plus the signal mutex, and reading needs either one.
- What TaskSet.mu guards: `parent/children`, `tg.leader`, `tg.execing`, `exitState` transitions (`advanceExitStateLocked` needs write), the `ptrace*` fields (except `ptraceSeized`: writing it needs TaskSet.mu (write) plus the signal mutex, and reading needs either one), `processGroup`, `terminationSignal`, `liveTasks`, and `vforkParent`.
- What `Task.mu` guards: `image`, `fdTable`, `fsContext` (atomic read through `FSContext()`), namespaces, `cgroups`, `noNewPrivs`, and `parentDeathSignal`. `Task.MemoryManager()` requires the task goroutine or `t.mu` (`task_image.go`).
- `tg.signalHandlers` changes only in exec (`runExecveAfterSiblingExitStop`, under TaskSet.mu plus the old sh.mu). Off the task goroutine, lock it with `tg.signalLock()` (re-reads in a loop) or hold TaskSet.mu. Do not use `t.tg.signalHandlers.mu.Lock()` from a foreign goroutine without TaskSet.mu. `SetSignalMask` may skip TaskSet.mu only because its precondition is "running on t's goroutine, not zombie".
- Forbidden under task locks:
  - `TaskImage.release` / `mm.DecUsers` under `t.mu`: it may take `mappingMu` (comment in `task_exec.go`; see also the `runExitMain` ordering).
  - `Cgroup.decRef` under `Task.mu` (`cgroup.go`).
  - `cg.DecRef` and the PIDs-charge rollback under TaskSet.mu (`newTask` defers both).
  - `inhTTY.DecRef` under locks (`newTask`).
  - `oldTTY.DecRef` under TaskSet.mu (`CreateSession`).
  - `commitCgroupV2()` under the signal mutex (`newTask`).
  - `destroyIntervalTimers` under TaskSet.mu, because `timerMu` precedes it: exec drops and retakes the lock.
  - Taking `extMu` while holding TaskSet.mu (`globalInit` comment).
  - Copying to or from user memory under any of these locks, because a fault takes `mm.mappingMu`, which ranks before TaskSet.mu in `mm`'s lock order.
- ktime: `Listener.NotifyTimer` "cannot call any Timer methods or take any locks preceding the Timer". `Timer.Set`'s `f` has the same rule (`pkg/sentry/ktime/ktime.go`). `IntervalTimer.NotifyTimer` takes the signal mutex through `signalLock()`. So never call `Timer.Set` or `Get` while holding the signal mutex or TaskSet.mu. `itimerRealListener` (`task_acct.go`) takes TaskSet.mu for reading through `tg.SendSignal`.
- Futex: "LoadUint32, SwapUint32, ... may run synchronously with bucket mutexes held. They must not reenter" (`futex.Target`). `GetSharedKey` runs before bucket locks. `WaitComplete`: "caller must not hold the waiter's current bucket mutex".
- Other callbacks: `RemoveIf` cond and `ForEach` fn run under `FDTable.mu`; `Registry.ForAllObjects` "must return with Mu held"; `taskWork` runs after `taskWorkMu` is dropped (`runApp`).

## Contracts

- `SyscallFn` result handling (`task_syscall.go` `doSyscallInvoke`):
  - If `ctrl != nil`, `err` is ignored completely, and `rval` is stored unless `ignoreReturn`.
  - If `err != nil`, `rval` is discarded. A partial transfer must return `(n, nil)`. Use `HandleIOError(t, n != 0, err, ERESTARTSYS, op, f)` (`pkg/sentry/syscalls/linux/error.go`).
- `ExtractErrno` panics on an unknown error type ("Unknown syscall %d error"). Any new error a syscall can return must be an `*errors.Error`, a `unix.Errno`, or registered with `linuxerr.TranslateError`. Wrapping with `fmt.Errorf` panics the Sentry.
- Restart errnos (`pkg/errors/linuxerr/internal.go`; handling in `task_signals.go` `deliverSignal`, `task_run.go` `runApp`):
  - A raw `ErrInterrupted` becomes EINTR unconditionally. Blocking syscalls must use `ConvertIntr(err, ERESTARTSYS)`.
  - `ERESTARTNOHAND` gives EINTR if a handler runs, otherwise a restart.
  - `ERESTART_RESTARTBLOCK` requires `SetSyscallRestartBlock` first. The block is one-shot (`SyscallRestartBlock()` nils it) and saved, so the block type must be `+stateify savable`.
  - A syscall may return `ERESTARTSYS` with no interrupt pending: `runApp` restarts it anyway. TTY job control (`tty.go`) relies on this.
  - Relative timeouts must restart with the remaining time (`sys_futex.go` `futexWaitRestartBlock`, `sys_time.go`), not restart the full interval.
- `Task.Block*` (`task_block.go`): task goroutine only. They return `ErrInterrupted` on any interrupt, including a checkpoint. `BlockKillable` ignores non-fatal signals but still returns for `StopRequested()`. A block that ignores interrupts prevents checkpointing (`Kernel.Pause` waits on `runningGoroutines`).
- `TaskStop.Killable`: data-free stops must be typed nil pointers (`(*groupStop)(nil)`), so equality survives save/restore (`task_stop.go`). `beginInternalStop` panics if `t.stop != nil`. `endInternalStopLocked` needs the signal mutex, and the caller must verify that the stop is the one it expects.
- `Task.Clone` "may return both a non-zero thread ID and a non-nil error". After `NewTask` succeeds, failures must go through `failCloneAfterTaskCreation(nt)`, never by dropping `nt`.
- `TaskSet.newTask`: nothing may fail after `assignTIDsLocked` ("there is no rollback"; `cu.Release()`).
- `Task.Start`: "must be called exactly once for each task returned by NewTask"; a no-op if `runState == nil` (a restored, exited task).
- `PIDNamespacedIDs`: "t MUST not be reaped"; "the other keys in the map *MUST NOT* be dereferenced" (`threads.go`).
- `CanTrace` "is immediately stale". Callers that access target memory must use `CanTraceAndGetMM` and `DecUsers` afterwards (`ptrace.go`). Exec marks the new MM not-dumpable before it stores the new credentials, so a check reads credentials first and dumpability second (`canTraceStandardWithMM`).
- `GetFileAndFlags` is safe cross-task (takes `t.mu`). `Task.GetFile` and `FDTable()` are task-goroutine only.
- `Kernel.SaveTo` "takes ownership of stateFile, pagesMetadata, pagesFile, and fsOpts, even if it returns a non-nil error"; precondition: the kernel is paused. `Pause` nests and must be matched by `Unpause`.
- `SupervisorContext`: "only ... goroutines outside the control of the emulated kernel". Use `AsyncContext()` for goroutines that act for a task.
- `RecordSocket`: "Caller must hold a reference"; the table holds none.
- `syscalls.Supported` / `PartiallySupported` / `Error` / `CapError` (`pkg/sentry/syscalls/syscalls.go`) set `SupportLevel`, which feeds the generated compatibility docs.

## Lifecycles and state machines

- Run states: `g3doc/run_states.dot`; README "Implementation".
  - A state before which a stop may occur is a `taskRunState` (`run*`, `+stateify savable`, and its fields are saved). Otherwise it is a `do*` method.
  - `Task.run` alternates `doStop()` and `runState.execute`.
  - A syscall that must wait across a stop returns `SyscallControl{next: &runX{...}}` (examples: `runExecveAfterExecveCredsLock`, `runSeccompAfterExecveCredsLock`, `runPtraceAfterExecveCredsLock`, `ctrlStopBeforeSyscallExit`).
  - Never hold a `sync.Mutex` across a state boundary. Exec/ptrace/TSYNC serialization uses `execveCredsMutex*` plus an internal stop for this reason (`thread_group.go`).
- Exit (`task_exit.go`):
  - `TaskExitNone` → `Initiated` (`exitThreadGroup`; leaves group stops and signal routing).
  - `runExitMain` releases mm, FS, the FD table, cgroups, and namespaces; it reparents and detaches tracees.
  - `Zombie` (`runExitNotify`/`exitNotifyLocked`) → `Dead` once `exitTracerAcked && exitParentAcked`. At that point TIDs are deleted from every namespace, the task leaves `tg.tasks`, and `execOnDestroyActions` runs on an `aioGoroutines`-tracked goroutine.
  - `runState == nil` means ExitDone.
  - What observers see mid-exit: `t.fdTable` is DecRef'd but never set to nil, so a released table may be empty. `t.image.MemoryManager == nil` after `runExitMain` (use `userDumpable`). `t.parent` is kept after reaping on purpose. `exitStatus` can be read with only TaskSet.mu only after Zombie.
- Exec (`task_exec.go`):
  - `Execve` → `runExecveAfterExecveCredsLock` → `siblingExitStop` → `runExecveAfterSiblingExitStop`.
  - That last state clears `tg.execing`, swaps TIDs (`promoteLocked`), drops POSIX timers, replaces `signalHandlers`, unshares the FD table, applies close-on-exec, stores creds before swapping the image (the dumpability order), and releases the old image outside `t.mu`.
  - `NewTask` refuses with EINTR while `tg.exiting || tg.execing != nil`.
- Stops: internal stops (`t.stop`, saved; `afterLoad` restores `stopCount=1`) and external stops (counted; `TaskSet.stopCount` is copied into new tasks in `newTask`). Stop types: group stop, `ptraceStop` (with `frozen` and `listen`), `vforkStop`, `siblingExitStop`, `frozenStop` (cgroup freeze), `sigsegvLockStop`.
- Signal routing: `sendSignalTimerLocked` → `signalIgnoredLocked` (blocked signals are always queued) → `applySignalSideEffectsLocked` → enqueue → `canReceiveSignalLocked`/`findSignalReceiverLocked` → `interrupt()`. A signal is forced when it comes from the sentry, the host, the control plane, or a sender outside the target's pidns (`signalForcedFrom`). On an unkillable init, only a forced SIGKILL or SIGSTOP takes effect; other default-fatal or stop signals reach it only if it installed a handler (`initSignalDiscarded`).
- Seccomp: `doSyscall` → `ptraceSyscallEnter` → `doSyscallSeccomp` → `checkSeccompSyscall`, which compares `SECCOMP_RET_ACTION_FULL`-masked results as signed `int32`. The per-sysno `cache` is valid only while `cacheAuditNumber` matches `image.st.AuditNumber`. `populateCache` runs before `Store`, and `AppendSyscallFilter` holds the signal mutex. TSYNC overwrites every sibling's filter and NNP. It does not run Linux's check that siblings' filters are ancestors.

## Save/restore

- Order: `Kernel.SaveTo`: `armSeccompRestartSyscallBypasses` → `quiescePausedAnd` (takes `extMu`, pauses fdnotifier, `pauseTimeLocked`, evicts MF) → `invalidateUnsavableMappings` → `vfs.PrepareSave` → `MarkSavable` on each MemoryFile → `state.Save(featureSet)` → netstack `Pause` → `state.Save(k)` → memory files. With a separate pages file (`pagesMetadata != nil`), `saveMemoryFiles` instead runs on a goroutine started before `state.Save(featureSet)`, in parallel with the rest (see `mech/mm.md`, "Save/restore").
- `LoadFrom`: `state.Load(featureSet)` → `CheckHostCompatible` → `state.Load(k)` (all `afterLoad` hooks run here, before clocks exist) → MF load → `Timekeeper.SetClocks` → network reconfigure → `vfs.CompleteRestore` → the `applicationCores` check. Tasks start later through `Task.Start`.
- Hooks:
  - `Task.afterLoad` rebuilds `interruptChan`, `stopCount`, `endStopCond.L`, `futexWaiter`, and `p` (`Platform.NewContext`), and sets `rseqPreempted=true`.
  - `Task.run` builds `blockingTimer` because "SetClocks() hasn't been called yet" in afterLoad.
  - `TaskSet.afterLoad` sets `zeroLiveTasksCond.L`.
  - `Timekeeper.beforeSave` and `afterLoad`; `Shm.afterLoad` (`mf` from context); `TaskImage.saveSt` and `loadSt` re-look up the syscall table by (OS, Arch) and panic if it is missing.
  - `FDTable.save/loadDescriptorTable` rebuilds `fdBitmap` and drops the extra ref.
  - `pendingSignals.save/loadSignals`.
- Nosave fields that must be rebuilt or must be zero at save: every mutex; `TaskSet.stopCount` (reset to 0); `runningGoroutines` and `aioGoroutines` (must be 0); `liveGoroutines`; `goid`; `copyScratchBuffer`; `rseqPreempted`; `blockingTimer*`; `Kernel.saver`.
- Every new goroutine that touches kernel state must be counted (`QueueAIO`, the `aioGoroutines` pattern in `execOnDestroyActions`) or justified with `// S/R-SAFE:`.
- Checkpointing appears to tasks as an interrupt. Interrupted syscalls follow the restart rules above. `bypassSeccompRestartSyscall` lets a resumed `restart_syscall` pass filters, and it is cleared by internal stops, handlers, and any other syscall. `runApp` rewrites the registers for `restart_syscall` and clears `haveSyscallReturn` before `Switch` faults in the page. A second checkpoint can land in between, so state for that window must be a saved field, not derived in `afterLoad`.
- `afterLoad` hooks must not read clocks, arm timers, or use the platform beyond `NewContext`. Restore-only data goes in arguments (`LoadFrom` params), not in the saved `Kernel`.

## Trust boundaries

- Syscall arguments: every `arch.SyscallArgument` is guest-controlled. Validate flags against a supported mask (`SupportedCloneFlags`; the seccomp `flags&^TSYNC` check) before any side effect. Reject `sig.IsValid()` and range errors before lookups.
- User memory: `CopyIn`/`CopyOut` through `t.MemoryManager()`. Cross-task access uses `taskCopyContext` (`task_usermem.go`; it takes `t.mu` and `IncUsers`, and returns ESRCH when the target's mm is gone). Read each guest value once; double reads are TOCTOU.
- Signal frames: `SignalReturn` → `arch.Context64.SignalRestore` (`pkg/sentry/arch/signal_amd64.go`, `signal_arm64.go`). On error it forces SIGSEGV, and the mask is cleared of `UnblockableSignals`.
- ptrace register writes: `State.PtraceSetRegs` (`pkg/sentry/arch/arch_x86.go`, `isValidSegmentBase`; `arch_aarch64.go`).
- BPF from the guest: `bpf.MaxInstructions` length check, then `bpf.Compile` (`pkg/sentry/syscalls/linux/sys_seccomp.go`), then `maxSyscallFilterInstructions` across filters (`AppendSyscallFilter`, ENOMEM).
- Robust futex list: `exitRobustList` is bounded by `linux.ROBUST_LIST_LIMIT` (`task_futex.go`). `cleartid` CopyOut failure is ignored.
- Identity: map IDs with `UserNamespace.MapToKUID` and check `Ok()`. Capability checks: `HasCapabilityIn(cp, targetNS)` for objects owned by a namespace (pidns.userns, the IPC `Object.UserNS`); `HasSelfCapability` for the caller's namespace; `Task.HasRootCapability` for the kernel's root userns.
- Control plane and host: `Kernel.CreateProcess`, `SendExternalSignal*`, and `SendContainerSignal` hold `extMu` and send forced signals.

## Trace recipes

**New syscall or syscall flag**
1. Table: the `AMD64` and `ARM64` maps in `pkg/sentry/syscalls/linux/linux64.go` (arm64 has no legacy calls). Check the support level, and whether a seccheck point is needed (`points.go`, `SupportedPoint`).
2. Order of checks: unknown flags → EINVAL, then argument ranges, then FD lookup, then permissions, then allocation. The work belongs in the mechanism package (`kernel/`, `mm/`), not in `sys_*.go`.
3. If it blocks, trace to `Task.Block*`. Is the interrupt converted (`ConvertIntr`, a restart block with the remaining timeout)? Can a checkpoint interrupt it?
4. Return paths: check `(n, nil)` for partial results, and make sure every error type survives `ExtractErrno`.
5. Host side: if it adds a host syscall, check `runsc/boot/filter`.

**New Task / ThreadGroup field**
1. Name its guard with `+checklocks` or one of the ownership phrases in the `task.go` header. Grep every reader off the task goroutine: `/proc` (`pkg/sentry/fsimpl/proc`), ptrace, wait, signals.
2. Fork and clone: copy or reset it in `Task.Clone`/`TaskConfig`/`newTask`. Exec: reset it in `runExecveAfterSiblingExitStop`? Exit: release it in `runExitMain`, and keep it consistent for zombies.
3. Save: make it saved, or `nosave` plus a rebuild in `afterLoad` or `Task.run`. Pointers to tasks need `save*/load*` (`kernel_state.go`).
4. Per-thread arch state belongs in `arch.State` so that `State.Fork` copies it.

**New lock or lock use**
1. Place it in the `kernel.go` order. List the callbacks that run under it (timer listeners, `waiter` notify, cgroup `Charge`, `RemoveIf` cond).
2. Does any `DecRef`, `TaskImage.release`, `DecUsers`, `Cgroup.decRef`, `TTY.DecRef`, CopyIn/Out, or `Timer.Set` run under it?
3. More than one task or signal mutex at once: does it hold TaskSet.mu (write) first, and does it use a nested lockdep class?
4. Cross-thread-group signal lock: use `signalLock()`, not `tg.signalHandlers.mu` directly.

**New stop, wait, or multi-step syscall**
1. Use a typed-nil `TaskStop`. Decide `Killable`, and what ends the stop (`endInternalStopLocked` under the signal mutex).
2. Add a `run*` state (`+stateify savable`) instead of holding a lock across the stop. In `execute`, check `t.killed()` first and release any held logical lock (`runSeccompAfterExecveCredsLock` pattern).
3. Group-stop and ptrace interaction: does `participateGroupStopLocked` or `ptraceFreeze` see the new stop?

**Task creation, exit, or reparent change**
1. In `newTask`, is everything that can fail before `assignTIDsLocked`? After `NewTask`, are failures sent through `failCloneAfterTaskCreation`?
2. Rollback: on error, `assignTIDsLocked` deletes TIDs but does not reset `ns.last`. Check PID-1 and init semantics.
3. Exit: walk `exitNotifyLocked` for both the leader and non-leader cases (`tc == 1` notify, `processGroup.decRefWithParent`, PIDFD notify), and `exitChildrenLocked`/`findReparentTargetLocked` for subreapers and pidns init.

**Signal, ptrace, or seccomp change**
1. `sendSignalTimerLocked`: the ignored/forced split, timer `signalRejectedLocked`, and freeze wakeup.
2. `deliverSignal`: the restart errno matrix and the `bypassSeccompRestartSyscall` clear.
3. ptrace: `Task.Ptrace` holds TaskSet.mu (read) only for the tracer check and `ptraceFreeze()`, and releases it before it waits for the tracee and acts. The frozen `ptraceStop` (`Killable()` is `!frozen`) keeps the tracee in the stop, not TaskSet.mu; `ptraceUnfreeze` takes only the signal mutex. Does every return after the freeze unfreeze? Does access go through `CanTraceAndGetMM`? Is exec serialized through `execveCredsMutex*`?
4. seccomp: the `RET_ACTION_FULL` signed compare, cache invalidation on arch change, and the SIGSYS rollback register per arch (`checkSeccompSyscall`).

**SysV IPC / cgroup change**
1. Do the check and the change under the mechanism's `mu` while `Registry.Mu` is held (`ipc/registry.go` `Remove`, `shm.Registry.FindByID` uses `TryIncRef`).
2. Cgroups: `CanEnter`/abort/commit order in `newTask`; `PrepareMigrate`/`CommitMigrate`/`AbortMigrate` (`CgroupImpl`). Migration is serialized by TaskSet.mu (`ThreadGroup.MigrateCgroup`).
