# gVisor mechanism map: memory (mm, pgalloc, memmap, platform, state)

Reference: read one `##` section, not the file (`review.md`, "Mechanism
probes"). Written against gVisor at `55fa800150`, rechecked at
`3b64c3b400`; some lines were corrected on 2026-12-23. The recheck missed
errors, so other lines can still be wrong or stale. Confirm a fact in the
code before a finding rests on it, and cite the code, not this file.

Paths that start with `pkg/`, `runsc/`, `test/`, or `tools/` are from the
repository root. A shorter path (`vfs/mount.go`) is somewhere under `pkg/`; find it with Glob (`**/vfs/mount.go`).

## Core objects and ownership

- `mm.MemoryManager` (`pkg/sentry/mm/mm.go`). Created by `NewMemoryManager` (users=1) or `Fork` (users=1). Lifetime is `users`: `IncUsers` fails at 0 (CAS loop); `DecUsers` at 0 runs `destroyAIOManager`, drops `executable`, `as.Release()`, `unmapLocked(applicationAddrRange)`. A reader of another task's mm must take `IncUsers()` first (pattern: `pkg/sentry/fsimpl/proc/task_files.go` `if m == nil || !m.IncUsers()`). `as` is non-nil only while users>0.
- `vma` (by value in `vmas vmaSet`, trackGaps=1, `mm/BUILD`). Holds a ref on `id memmap.MappingIdentity`. `vmaSetFunctions.Split` IncRefs `id`; `Merge` DecRefs `vma2.id` (never the last ref). A new field must go in `vma.copy` AND `vmaSetFunctions.Merge` (comment above `type vma`), plus Fork, plus save (see "Save/restore").
- `pma` (by value in `pmas pmaSet`). Holds a `memmap.File.IncRef(fr)` ref on its file range. `private` implies `file == mm.mf`. `huge` implies `private`. Invariant: a pma exists only where a vma exists (`mm.go` pmas comment). Insert/remove must pair with `addRSSLocked`/`removeRSSLocked`.
- `memmap.Mappable` (offsets → `Translation{File, Offset, Perms}`), `memmap.MappingIdentity` (lifetime + /proc name; `vfs.FileDescription` implements it), `memmap.File` (page-refcounted host file).
- `pgalloc.MemoryFile` (`pkg/sentry/pgalloc/pgalloc.go`). Page states Void/Free/Used/Waste/Releasing/Sub-released (struct comment). `Allocate` returns pages with one ref held by the caller. `DecRef` to 0 makes them waste (`decRef`): reclassified `usage.System`, and `cancelWasteLoad` cancels any pending async load. The releaser goroutine decommits waste without `mu` held. The backing file is mapped in 1 GiB chunks (`chunkSize`) and the mappings are reused, so a per-mapping host flag (`MAP_POPULATE`) acts on the whole chunk.
- `platform.AddressSpace` (systrap `subprocess`, kvm `addressSpace`, ptrace `subprocess`). Owned by `mm.as`. Never saved; recreated in `NewMemoryManager`, `Fork` and `MemoryManager.afterLoad`.
- `pagetables.NewWithUpper` (`pkg/ring0/pagetables/pagetables.go`) shares the upper page tables with every address space. They must be `readOnlyShared`; `Map` or `Unmap` on them panics. A lower-half fast path must reject ranges that reach `upperStart` (root index 256 on amd64).
- `platform.Context` (one per task, used on the task goroutine), `arch.Context64`/`arch.State` (`Regs` + `fpState`, `state:"wait"`).
- Borrowed vs owned in code: functions that drop ids return them (`droppedIDs []memmap.MappingIdentity`). The caller must `DecRef` them after `mappingMu` is unlocked (`removeVMAsLocked`, `unmapLocked`, `createVMALocked` comments; `Fork` defers it). File refs dropped under locks go through `pendingFileDecRefs` (`pma.go`), whose `Cleanup` requires that no AddressSpace range is still waiting to be unmapped.

## Locks

Order (`pkg/sentry/mm/mm.go` package doc):
`fs locks (non-Mappable)` → `metadataMu` → `mappingMu` → `Mappable/MappingIdentity locks other than Translate` → `kernel.TaskSet.mu` → `activeMu` → `Translate locks` → `platform.AddressSpace locks` → `memmap.File locks`. Also `mappingMu` → `aioManager.mu` → `AIOContext.mu`.
- Concrete instance: `pkg/sentry/fsimpl/tmpfs/tmpfs.go`: `inode.mu` → `regularFile.mapsMu` (Mappable lock) → `regularFile.dataMu` (Translate lock). Truncate drops `dataMu` before `mapsMu` → `mm.Invalidate` (`regular_file.go`).
- Only `Fork` locks two `activeMu`s: parent, then child via `NestedLock(activeLockForked)`.
- pgalloc: `AsyncPagesFileLoad.amflsMu` → `MemoryFile.mu` → `AsyncPagesFileLoad.mu` (`pgalloc.go`).
- systrap: `subprocessPool.mu` → `subprocess.mu`; `aliveMu` → `syscallThreadMu` / `sysmsgThreadsMu` / `kickSysmsgMu` (`systrap.go`). ptrace: `subprocess.mu` → `context.mu`.
- Guarded fields: `vmas, brk, usageAS, lockedAS, dataAS, defMLockMode` `+checklocks:mappingMu`; `pmas, curRSS, maxRSS, hasPinned, syscallPatchingDisabled, captureInvalidations` `+checklocks:activeMu`; `argv, envv, auxv, executable, vdsoSigReturnAddr` `+checklocks:metadataMu`. `users`, `dumpability`, `membarrier*` are `+checkatomic`. `vma.lastFault` is atomic; fault updates hold `mappingMu`(R) and `activeMu`(W). `as` is unannotated: reads under a user ref, teardown under `activeMu`.
- What may not run under each lock:
  - `mappingMu`: no `MappingIdentity.DecRef` (collect `droppedIDs`); no `usermem.IO` on this mm (`usermem.IO` preconditions: "must not hold mm.MemoryManager.mappingMu or any following locks").
  - `activeMu`: `HandleUserFault` takes it for WRITE on every fault (`syscalls.go` `HandleUserFault`), so any long work under it stalls all faults in the mm. AddressSpace mappings must be unmapped before `pma.file.DecRef` (`invalidateLocked`).
  - `CopyOutFrom`/`CopyInTo` call `src.ReadToBlocks`/`dst.WriteFromBlocks` with `activeMu` held for reading (`withVecInternalMappings`). The callback "must not block on mm.MemoryManager.activeMu or any preceding locks". Taking tmpfs `dataMu` is fine; taking `inode.mu` or `mapsMu` inverts the order. Same for `withInternalMappings` `f` ("must not ... reacquire activeMu, or acquire a mutex preceding it").
  - `MappingSpace.Invalidate` "must not take any locks preceding mm.MemoryManager.activeMu" (`memmap.go`).
  - `pgalloc.EvictableMemoryUser.Evict` is called with no locks held.
  - KVM `bluepill`/ring0 paths: `//go:nosplit` and `+checkescape` (`kvm/bluepill_*.go`, `bluepill_allocator.go`, `pkg/ring0/kernel*.go`, `ring0/pagetables/pagetables.go`). No allocation and no stack growth. This covers code reached from the bluepill signal handler and code between `entersyscall` and `exitsyscall` around the switch to user (also `platform/slimvm`). Don't remove `nosplit` because no caller seems to need it.
- Hidden blocking under `activeMu`: `MemoryFile.MapInternal` and `DataFD` call `amfl.awaitLoad(fr)` while async loading. Paths that block: systrap `MapFile` → `f.DataFD`, kvm `MapFile` → `f.MapInternal`, and COW copies and internal mappings in `getPMAsInternalLocked`. `asyncLoadMapUnit` (32 MiB, `address_space.go`) and `internalMappingsUncached` (`pma.go`) only bound the wait.
- Re-entry: `Mappable.AddMapping` may call `mm2.Invalidate` during `Fork`. That is why `captureInvalidations` exists: the calls are captured, then replayed after the pma copy. `invalidateUnsavableMappings` (`kernel/kernel.go`) holds `TaskSet.mu`(R) and then takes `mappingMu`(R), against the documented order. It is tolerated only because the kernel is paused.

## Contracts

- `Mappable.Translate`: "Translations are valid until invalidated by ... MappingSpace.Invalidate or until the caller removes its mapping". Checked by `memmap.CheckTranslateResult`: first translation covers `required.Start`; contiguous; each one overlaps `required`; within `optional`; `Perms ⊇ at`; error if short. Return `*memmap.BusError` to get SIGBUS (`task_run.go`).
- `Mappable.AddMapping`: writable "must remain constant throughout the lifetime of the mapping". `RemoveMapping`: "writable must match the corresponding call to AddMapping".
- `CopyMapping`: `srcAR.Length()` may differ from `dstAR`, and may be 0 (mremap).
- `InvalidateUnsavable`: "never races with concurrent calls to any other Mappable methods".
- `memmap.File.IncRef`/`MapInternal`/`DataFD`: "At least one reference must be held on all pages in fr." `MapInternal` result is valid only while that ref is held.
- `platform.AddressSpace.MapFile`: references "must continue to be held as long as pages are mapped". Any existing overlap is silently replaced.
- `AddressSpace.PrepareForPtrace`: "On error, the implementation must prevent further execution in this address space." systrap must also revert earlier patches (`usertrap` `UnpatchSyscalls`): the handler of a patched syscall can't be single-stepped, and `gdb` attaches before exec.
- `AddressSpaceOptions`: "must be initialized to match the MemoryManager's state" (fresh AS after fork and restore).
- `platform.Context.Switch`: nil means syscall; `ErrContextSignal` (caller owns the SignalInfo; access type valid only for SIGSEGV); `ErrContextInterrupt` may be spurious; must run on the task goroutine. `PullFullState` before reading non-syscall regs or FP state; `FullStateChanged` after the Sentry writes them (`task_signals.go`, `ptrace_amd64.go`). An unexpected `Switch` error (a killed stub) ends the whole thread group with SIGKILL (`task_run.go`), not one task. A host SIGBUS (systrap: a gofer host FD mapped beyond EOF; KVM: `c.fault(SIGBUS)` on a backing fault) has no access type and goes straight to delivery: a retry of `HandleUserFault` would install the same mapping again.
- `usermem.IO.CopyOut/CopyIn`: if short, "returns a non-nil error". `CopyOutFrom` "calls src.ReadToBlocks at most once", and may return a partial copy without error only if src did.
- `safemem.Reader.ReadToBlocks`: "should not return a full read with an error". `safemem.Block` "may require the use of safecopy".
- `pgalloc.Allocate`: length page-aligned, and huge-aligned if `Huge` (otherwise panic). `AllocateCallerIndirectCommit`: the caller promises to commit every page (short `CopyOutFrom` must account for the rest). For a recycled range, or a fresh one with hugepage advice, `Allocate` switches to `AllocateAndWritePopulate` and commits the whole range.
- Sentry-internal I/O with `ignorePermissions` checks `pma.maxPerms`, not the effective permissions (`existingPMAsLocked`). If the host can't map a file writable, `mmap` must clear `MaxPerms.Write` (as for write-sealed files in `sys_mmap.go`), or a later internal copy fails with `EFAULT`.
- `EnsurePMAsExist` never writes to the range, also for files that need buffered I/O. `getByteSlicePtr` returns zeroed buffers from a pool.
- `pgalloc.FirstSharedRange`/`HasUniqueRef`: race-free only if the caller "is preventing other goroutines from copying it".
- `mm.Pin`: "may return both a non-empty slice of PinnedRanges and a non-nil error". It breaks COW even for read.
- `segment.Set`: `Insert`/`Remove`/`Isolate` invalidate all other iterators. `SetRange*`/`SetStart*`/`SetEnd*` do not update `maxGap`, so they are unsafe in `vmaSet` (trackGaps=1, used by `LowerBoundLargeEnoughGap`).
- `getVMAsLocked`: `mappingMu` "may be temporarily unlocked" (precondition). Revalidate iterators after it.

## Lifecycles

- MM: created (users=1, `SetMmapLayout` before use) → shared via `IncUsers` (CLONE_VM, /proc) → `DecUsers` at 0: AS released, all vmas unmapped. The struct can outlive this (stale pointers): `as==nil` is handled in `unmapASLocked`.
- Fork (`lifecycle.go` `Fork`): `PreFork`/`PostFork` on the parent AS. Locks: `metadataMu` → `mappingMu`(R) to copy vmas (`AddMapping` on mm2; `dontfork` skipped; `mlockMode` reset). Then parent `activeMu` → child `activeMu` to copy only private pmas. They become `needCOW`, parent write mappings are unmapped, and `mf.IncRef`. Pinned or `eagerForkCopy` ranges are copied now (`forkCopyPMALocked`). On error, `abortForkLocked`. The new MM is struct-literal-initialized: every new field must be listed there.
- Fault: `HandleUserFault`: `mappingMu`(R) → `getVMAsLocked` → `activeMu`(W) → `getPMAsLocked` → unlock `mappingMu` → `DowngradeLock` → `mapASLocked`. Allocation is expanded to `hugepageAligned(ar)` inside the vma/pma gap. The mapping is expanded to the whole pma, or to `MapUnit()`, or to 32 MiB while async loading. A COW break copies `hugepageAligned(ar)` within the pma in an ordinary private vma, only the needed pages in an executable vma, and one more page on each side in a stack vma (`isStack`, grows-down). Tests of mixed shared and private pages need `MAP_STACK`.
- Unmap: `unmapLocked` = `Invalidate(InvalidatePrivate)` (AS unmap, then `file.DecRef`), then `removeVMAsLocked` (`RemoveMapping`, ids collected). `createVMALocked` with `Unmap` removes the old mapping BEFORE `AddMapping`. An `AddMapping` error leaves a hole.
- pgalloc page: Free → Used (`Allocate`) → Waste (`refs`==0) → Releasing (releaser, no `mu`) → Free/Sub-released. Recycling goes Waste → Used.
  - Waste in a huge chunk need not be hugepage-aligned (`munmap` frees page-aligned parts of a huge pma); `findRecyclable` picks an aligned range.
  - Recycled and disk-backed pages may have no host backing. Zero them with `manuallyZero` (`zeroDiskBacked`), and check contents with `pread`, not through the mapping: even a read fault can raise SIGBUS.
  - Hole punching (`decommitFile`) can be slow and is serialized per inode on tmpfs. Keep it off the goroutine that drives restore page reads.
- KVM vCPU (`kvm/machine.go`): `vCPUReady`=0, bits `vCPUUser|vCPUGuest|vCPUWaiter`. `Get` CASes Ready→User. A waiter must be notified on every transition. `bounce`/`NotifyInterrupt` force a guest exit. `ConcurrencyCount()` is `userVCPUs`. The CPU clock ticker (`kernel/task_sched.go`) preempts only when running app tasks exceed it, and a task that waits in `machine.Get` counts as running. Reserved vCPUs (`getForPageTables`, used by `MapFile` and `Unmap`) never run app code; `setVCPUCounts` reserves none when KVM allows fewer than two vCPUs. Memory-slot setup (`bluepill_fault.go`) is optimistic: `nextSlot`, swapped to a sentinel, acts as the lock, and `EEXIST` catches a conflict. Its lock-free reader is not a race.
- systrap subprocess: alive → `kill()` (CAS `dead`, `wakeAllContexts`, `aliveMu.Lock` to drain in-flight `MapFile`/`Unmap`/thread creation). Syscalls go through `withAliveRLock`. `Unmap` on a dead subprocess returns silently; `Release` → `DecRef(release)` returns it to `globalPool` only if alive.

## Save/restore

- Save (`kernel.go` `saveToLocked`), with the kernel paused and `ReceiveTaskStates`/`PullFullState` done:
  1. `invalidateUnsavableMappings`, which walks only `Root.tids` task images and `runExecveAfterSiblingExitStop.image`.
  2. `vfs.PrepareSave` (collects private MemoryFiles into `CtxMemoryFileMap`).
  3. `MarkSavable`.
  4. `saveMemoryFiles` runs IN PARALLEL with `state.Save(k)` when `pagesMetadata != nil`. `MemoryFile.SaveTo` takes `f.mu`, but releases it while waste drains and after each chunk of its scan, and assumes that nothing changes the file in those windows. It panics if evictions are pending, if another `SaveTo` runs on the file, or if it finds waste or releasing pages. So a `beforeSave`/`StateSave` that allocates or ref-counts a MemoryFile can run inside such a window: it can invalidate the scan's iterator (`maseg`), be missing from the saved metadata, or cause that panic. `UpdateUsage` runs outside save too (`runsc events --stats`) and returns early while `isSaving`.
  5. Save skips host holes with `SEEK_DATA` only on allowlisted filesystems (`seekDataReportsDirtyPages`): FUSE answers without the pages that the Sentry dirtied through its mapping. Host holes are unallocated ranges; `ExcludeCommittedZeroPages` finds committed pages of zeroes. One does not replace the other.
- `pma.saveFile` panics unless the file is a savable `*pgalloc.MemoryFile`. Any non-MemoryFile translation must be dropped by `InvalidateUnsavable`. An MM reachable only through a non-task path is never invalidated.
- Restore (`kernel.go` `LoadFrom`): `state.Load(featureSet)` → `CheckHostCompatible` → `state.Load(k)` (all `afterLoad`s) → `loadMemoryFiles` (or `WaitMainMFStart` if async) → `SetClocks` → network → `vfs.CompleteRestore`. So in `afterLoad`, MemoryFile CONTENTS are not loaded and clocks are not set.
- `afterLoad` rebuilds:
  - `MemoryManager.afterLoad`: `mf` from `MemoryFileFromContext`, `haveASIO`, and a new AS only if `users != 0`, with `DisableSyscallPatching`.
  - `SpecialMappable.afterLoad`: `mf`.
  - `pma.loadFile`: `MemoryFileMapFromContext`, keyed by ResourceID.
  - `VDSOParamPage.afterLoad`.
  - `arch.State.afterLoad` → `fpu.State.AfterLoad`: re-allocates for the host and checks XSTATE_BV against the host `ValidXCR0Mask`.
- nosave fields: `mm.mf`, `haveASIO`, `mappingMu`, `activeMu`, `metadataMu`, `as`, `capturedInvalidations`, `pma.internalMappings`, `chunkInfo.mapping`. `captureInvalidations` is `state:"zerovalue"` (generated `StateSave` panics if it is non-zero).
- `vma` packs booleans into `realPerms` `state:".(int)"` (`saveRealPerms`/`loadRealPerms` in `mm/save_restore.go`; fields tagged `manual`). A new `manual` bool needs a new bit constant in both functions. Untagged fields save normally.
- Format compatibility: stateify streams load only into a binary with the same `schemaFingerprint()` (`pkg/state/graph_typecache_unsafe.go`). The legacy wire engine rejects field-set mismatches (`pkg/state/types.go`). Cross-version obligations exist only for `pgalloc.proto` (`importMetadataProto` requires `Version == 1`) and the fscheckpoint formats (`.gemini/styleguide.md`). MemoryFile metadata is proto, not stateify (`exportMetadataProto`). Each savable type registers once under a unique name (`pkg/state/types.go` `Register`). No generic type is `+stateify savable`: a generic field needs a wrapper or `state:".(T)"` functions. The wire codec keeps float bits (`pkg/state/wire/wire.go` `Float32`): widening to `float64` sets the quiet bit of a signaling NaN.
- Async load: `LoadOpts.PagesFile`. The loader holds temp refs (`asyncLoadTempRefs`). `SharedBytes` discounts them; `FirstSharedRange` does NOT. `SaveTo` first runs `AwaitLoadAll`.
- statefile: HMAC with optional key; `maxMetadataSize` 16 MiB (`pkg/state/statefile/statefile.go`). `NewStatefileReader` callers "must call Verify on the reader".

## Trust boundaries

- Guest syscall args → `mm.MMap`/`MRemap`/`MProtect`/`Decommit`/`madviseAddrRange`: alignment, overflow, a `RoundUp` failure, `UntaggedUserAddr`, and `isSealedLocked` before any mutation. The errno differs by call: in `MMap` a `RoundUp` failure is `ENOMEM` and an offset+length overflow is `EOVERFLOW`; `MProtect` returns `ENOMEM`; `MRemap`, `MUnmap`, and `madviseAddrRange` (so `Decommit`) return `EINVAL`.
- Guest memory → `usermem.IO`. Internal-mapping faults surface as safecopy errors, not panics. Host-AS I/O (`haveASIO`) is buffered so that `ReadToBlocks` runs only once.
- Guest signal frame → `Context64.SignalRestore` (`signal_amd64.go`): FP state from user memory, then `fpState.SanitizeUser` (bad MXCSR/XSTATE → EFAULT). `PTRACE_SETREGS` → `State.PtraceSetRegs` (segment selectors, `isValidSegmentBase` → EIO).
- systrap shared memory: `sysmsg.ThreadContext` is "necessarily writeable by any thread within the subprocess". All access goes through `sharedContext` getters, with each value read once and validated (`shared_context.go`). On inconsistency, kill the subprocess.
- vDSO param page lives in MemoryFile. `VDSOParamPage.incrementSeq` checks `old != v.seq`. The vDSO treats `*_ready==0` as "use the syscall" (`vdso/vdso_time.cc`). The `params` layout must match `VDSOParamPage` (comment in `vdso_time.cc`).
- Restored state → `state.Load` callbacks run code (host FDs). Integer truncation in the wire decoder: `Failf` (`decode.go`). Checkpoint FP state: `fpu.State.AfterLoad`. CPUID: `CheckHostCompatible`.
- Host faults: KVM `seccompMmapHandler` traps Sentry mmaps to map them into the guest (`seccomp_mmap_unsafe.go`). A new Sentry mmap path on KVM must still be reached by it.

## Trace recipes

**New vma field or madvise/mprotect-style flag**
1. Add it to `vma.copy` and `vmaSetFunctions.Merge` (`vma.go`); decide whether `Split` needs a ref.
2. Fork: does `Fork` (`lifecycle.go`) copy it, reset it (like `mlockMode`), or handle it per pma (like `dontfork`/`eagerForkCopy`)?
3. Mutation goes through `madviseMutateVMAs` (`LowerBoundSegmentSplitBefore` → `SplitAfter` → `MergePrev`/`MergeNext`) under `mappingMu`(W). Check `isSealedLocked` first. Error codes: unmapped hole → `ENOMEM`.
4. Save: an untagged field saves normally; a `manual` field needs a bit in `saveRealPerms`/`loadRealPerms`.
5. Accounting: `usageAS`/`dataAS`/`lockedAS` (`isPrivateDataLocked`) on every split, merge, unmap, and on Fork's `dontfork` subtraction.
6. /proc: `procfs.go` (maps, smaps) output.

**Change to the fault, COW, or populate path**
1. Start at `HandleUserFault` → `getPMAsLocked` → `getPMAsInternalLocked`. What range is allocated, copied, or mapped: `ar`, `hugepageAligned(ar)` ∩ gap, the whole pma, or `MapUnit`?
2. Is a guest-visible result inferred from pma presence? (PMA extents span untouched pages.)
3. Lock mode: `activeMu`(W) for pma mutation, `DowngradeLock` before `mapASLocked`. Any `awaitLoad`, gofer `Translate`, or `ReaderFunc` under it?
4. Ref order: AS unmap before `file.DecRef`; `pendingFileDecRefs` drained after `unmapAR` (defers in `getPMAsInternalLocked`).
5. Interaction with Pin (`hasPinned`, `FirstSharedRange`) and Fork's COW marking.
6. Test with a multi-page touch, on systrap and KVM (`MapUnit`), with arm64 64 KiB pages.

**New memmap.Mappable or Translate implementation**
1. `AddMapping`/`RemoveMapping`/`CopyMapping` keep the reverse map; writable stays symmetric. Lock: a "Mappable lock" (after `mappingMu`).
2. `Translate` locks rank after `activeMu`: no inode or fs locks, no calls back into mm. Run `CheckTranslateResult` mentally. Return `BusError` for SIGBUS semantics.
3. Data changes (truncate, evict, punch) call `ms.Invalidate` for every mapping, holding the Mappable lock but not the Translate lock (tmpfs pattern).
4. `InvalidateUnsavable`: drop any translation to a non-MemoryFile file, or `pma.saveFile` panics at checkpoint.
5. `MayUseHugepages`, and the `memmap.File` behind it: `MapInternal` is required for KVM (`kvm/address_space.go` `MapFile`), `DataFD` for systrap and ptrace.

**New MemoryManager or AddressSpace-level state**
1. Lock annotation and its place in the `mm.go` order.
2. Copy it in Fork's struct literal (`lifecycle.go`); clear it in `DecUsers` if it holds refs.
3. AS state must be recorded in `mm` (saved) and passed via `AddressSpaceOptions` at all three sites: `NewMemoryManager`, `Fork`, `MemoryManager.afterLoad`.
4. stateify: nosave plus rebuild in `afterLoad`, or saved. Remember there are no cross-version obligations.

**New pgalloc feature or MemoryFile field**
1. Which page state does it apply to? Is it updated under `f.mu` in `incRefLocked`, `decRef`, `Decommit`, and the releaser?
2. Accounting: `usage.MemoryAccounting` `Move`/`Dec` on waste and decommit; `knownCommittedBytes`.
3. Async load: `cancelWasteLoad` on waste; `awaitLoad` on every content access (`MapInternal`, `DataFD`, `BufferReadAt`?). Is temp-ref awareness needed (`SharedBytes` vs `FirstSharedRange`)?
4. Persistence: add it to `exportMetadataProto`/`importMetadataProto` and `pgalloc.proto`, and decide on the `Version` bump. Old checkpoints from the past 12 months must still load.
5. `SaveTo` runs in parallel with the kernel save and releases `f.mu` between chunks of its scan. Nothing may change the MemoryFile until it returns.

**Platform change (systrap, KVM, ptrace)**
1. Host syscalls: do they go through `withAliveRLock` (systrap)? `Unmap` panics on error unless `errDeadSubprocess`. Is it still in the seccomp filter (`filters*.go`, `SyscallFilters`)?
2. Shared-memory reads: one load per field via `sharedContext`, validated, with the subprocess killed on garbage.
3. KVM: `nosplit`/`checkescape` on bluepill and ring0 paths. `as.invalidate()` after a mapping changes; `Allocator.Recycle` after unmap.
4. `Switch` error mapping (`task_run.go`); fault access type per platform (ptrace reports the write on the second fault, `lastFaultAddr`).
5. Fork, ptrace, and restore paths that pass `AddressSpaceOptions`; `PrepareForPtrace` is idempotent and stops execution on failure.

**New saved field or hook anywhere in this area**
1. Tag choice: `nosave` (rebuild in `afterLoad`), `wait` (ordering), `zerovalue` (must be zero at save), `.(T)` (save/load funcs).
2. An `afterLoad` must not read MemoryFile contents, clocks, or the network (`LoadFrom` order). Does it need `LoadWait` on a dependency?
3. A `beforeSave` must not mutate a MemoryFile (parallel `SaveTo`) and must not block (kernel paused, `TaskSet.mu` maybe held).
4. Can save reach an object whose state restore can't rebuild (host FD, non-MemoryFile pma)? Reject it at save.
5. Inspectors (`runsc statefile`) must not run `state.Load` callbacks on untrusted files.

**usermem/safemem caller change**
1. Is the caller holding `mappingMu` or later locks? (Forbidden.)
2. For `CopyOutFrom`/`CopyInTo`: which locks does the reader or writer callback take (must rank after `activeMu`)? Does it consume source data before a destination fault can occur? Is a short result returned with an error?
3. For a remote mm, `IncUsers` before and `DecUsers` after.
