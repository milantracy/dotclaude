# gVisor mechanism map: filesystems (VFS, fsimpl, gofer, lisafs)

Reference: read one `##` section, not the file (`review.md`, "Mechanism
probes"). Written against gVisor at `55fa800150`, rechecked at
`3b64c3b400`; some lines were corrected on 2026-12-23. The recheck missed
errors, so other lines can still be wrong or stale. Confirm a fact in the
code before a finding rests on it, and cite the code, not this file.

Paths that start with `pkg/`, `runsc/`, `test/`, or `tools/` are from the
repository root. A shorter path (`vfs/mount.go`) is somewhere under `pkg/`; find it with Glob (`**/vfs/mount.go`).

## Core objects and ownership

- **`vfs.Mount`** (`vfs/mount.go`). VFS creates and destroys it. It holds refs on `fs`, `root`, `key.parent`, and `key.point`. VFS holds one ref on each connected, not-yet-umounted Mount. `refs` MSB = eagerly umounted. Drop Mount refs taken under `mountMu` with `vfs.delayDecRef`, or collect them with `PopDelayedDecRefs` (`vfs/vfs.go`). `unlockMounts` drops them after `Unlock`.
- **`vfs.Filesystem`** (`vfs/filesystem.go`). Each Mount holds a ref on it. At zero refs, VFS calls `FilesystemImpl.Release`. **Dentries hold no ref on their Filesystem**, so drop the Dentry ref before the Mount ref (`vfs/README.md`, "Reference Counting").
- **`vfs.Dentry`** (`vfs/dentry.go`). Its refcount belongs to the impl (`DentryImpl.IncRef/TryIncRef/DecRef`). `TryIncRef` is the only call allowed without a held ref. `dead` and `evictable` are guarded by `Dentry.mu`; `mounts` is atomic. FS impls may cache dentries at 0 refs.
- **`vfs.FileDescription`** (`vfs/file_description.go`). `Init` takes refs on `mnt` and `d`. If the flags are writable and `!opts.SpecialFile`, it also takes `mnt.CheckBeginWrite()`. The final `DecRef` runs in this order: `IN_CLOSE_*` → epoll detach → BSD/OFD unlock → async unregister → `impl.Release` → `EndWrite` → `vd.DecRef`. So **any final `fd.DecRef` sends inotify close events and runs `impl.Release`** (pipe `Release` → `POLLHUP`) in the caller's lock context.
- **`vfs.VirtualDentry`** is a (Mount, Dentry) value. Copying it borrows the refs. `IncRef`/`DecRef` change both refs.
- **gofer** (`fsimpl/gofer/gofer.go`):
  - `dentry.refs`: -1 means destroyed. Each child holds a ref on its parent. Synthetic dentries and `hasEndpointRef` dentries hold one extra ref.
  - `inode` is shared by hard-link aliases through `fs.inodeByKey` (non-directories only). `getOrCreateInode` returns a +1 inode ref. Each dentry holds one inode ref. `inode.refs` is guarded by `fs.inodeMu`.
  - Watches, locks, writeCount, pipe, landlock, and the handles (`readFD`/`writeFD`/`mmapFD`) live on `inode`.
  - On inoKey reuse with a different file type, `getOrCreateInode` creates a new inode and sets `superseded` on the old one. `destroyLocked` deletes the map entry only if it is pointer-equal.
  - Each cached dentry holds a host FD: a directfs control FD, or a lisafs FDID whose host FD lives in the gofer. That is why each mount bounds its dentry cache (`defaultMaxCachedDentries` = 1000, the `dcache` mount option); `--dcache` (default -1) replaces those with one global cache. `--dcache` bounds dentries only. The per-directory `dirents` cache is separate.
  - An evicted dentry is refetched from the host on the next lookup. So state kept only in memory on a dentry (an xattr, a whiteout mark) is lost; it must be written through to the host.
- **overlay** (`fsimpl/overlay/overlay.go` `dentry`): it holds `upperVD` and `lowerVDs` refs. There is **no inode**: hard links do **not** share `watches`, `writeCount`, or `locks` (the field comments say so). `upperVD` changes only once, invalid → valid, under `copyMu` write.
  - `mount(2)` accepts only tmpfs or gofer (`9p`) as the upper layer, else `EINVAL` (`GetFilesystem`; internal mounts are exempt). A gofer upper turns on `userxattr`. The stack depth is capped at `linux.FILESYSTEM_MAX_STACK_DEPTH`.
  - Layer I/O and copy-up run with the mounter's `fs.creds` (`auth.ContextWithCredentials(ctx, d.fs.creds)` in `copy_up.go`). A lower-layer check that reads the context or `rp` credentials sees the mounter, not the caller.
- **tmpfs** (`tmpfs.go` `inode.refs`): the inode holds a self-ref while `nlink != 0`. A directory inode holds a ref on its parent inode.
- **erofs** (`fsimpl/erofs/erofs.go`): dentries hold no host FD, so the dentry cache bounds memory only. `inode.DecRef` drops to zero and deletes the `inodeBucket` entry in one step under `inodeBucket.mu`. Lookups `IncRef` under the same lock, so a found inode never has zero refs.
  - VFS watches don't pin a dentry. `checkCaching` refuses to cache or evict while `watches.Size() > 0`, `evictAndUnlockCachingMu` rechecks under `parent.dirMu`, and `OnZeroWatches` reruns caching. A dentry marked `IsEvictable` (overlay calls `MarkEvictable` on lower dentries) is destroyed at once.
- **kernfs** (`kernfs/kernfs.go` "Reference Model"): a child Dentry holds a ref on its parent. A Dentry holds a ref on its Inode. `Inode.Lookup` returns the inode with +1, and ownership moves to the new Dentry. A `!Keep()` dentry is dropped at the end of the operation through `deferDecRef`.
- **lisafs server** (`lisafs/fd.go`, `connection.go`): `ControlFD` and `OpenFD` are refcounted. `lookupControlFD`/`lookupOpenFD` return +1, which the handler drops with `defer fd.DecRef(nil)`. A type mismatch returns `EINVAL`.

## Locks

**VFS** (`vfs/vfs.go`):
```
EpollInstance.interestMu > FileDescription.epollMu > FS-impl locks (except
PrependPath/IsDescendant/WalkAncestors/InotifyWithParent) > VirtualFilesystem.mountMu >
Dentry.mu > locks taken between Prepare*/Commit*Dentry > genericfstree ancestryMu;
mountMu > filesystemsMu;
FS-impl locks > {devicesMu; fdnotifier.mu > EpollInstance.readyMu; Inotify.mu > Watches.mu > Inotify.evMu};
fsTypesMu is separate (top level)
```
Locking `interestMu` in several epoll instances needs `epollCycleMu`.
- Locking `Dentry.mu` on several dentries requires `mountMu`.
- `Prepare{Delete,Rename}Dentry` return with `d.mu` held (`+checklocksacquire`). You must pair them with `Abort*` or `Commit*`. `Commit*`/`InvalidateDentry` return `[]refs.RefCounter`, which **the caller must DecRef after releasing its FS locks**.
- `RenameBegin` must come before any tree mutation. It bumps `vfs.renameState`. Scoped walks (`RESOLVE_BENEATH`/`IN_ROOT`) fail with `EAGAIN` if a rename races them (`ResolvingPath.checkDotDotRace`).
- Inotify locks sit below FS locks. So `Watches.Notify` may run under FS locks, but `OnZeroWatches` "must not acquire those locks" (`vfs/dentry.go`). gofer and overlay work around this with `CtxCheckCachingList` and `CtxDropList`: `OnZeroWatches` appends the dentry to the caller's `ds` list, and the caller's deferred unlock checks it. A new goroutine would be lost across save/restore.
- A panic between `Prepare*Dentry` and `Commit*`/`Abort*` can hang instead of crashing: a deferred unlock that takes `Dentry.mu` blocks on the held lock (overlay `renameMuUnlockAndCheckDrop` → `checkDropLocked` → `vfsd.IsDead`).
- `devicesMu` sits below FS-impl and FD locks (`/proc/devices` holds `fd.mu` across `Generate`). `ForEachDevice` copies the table and runs the callback unlocked.
- `Inotify.evMu`: "do not access application memory while holding evMu" (`vfs/inotify.go`).

**mm interplay** (`mm/mm.go`): `fs locks (except Mappable) > mm.metadataMu > mappingMu > Mappable/MappingIdentity locks > activeMu > Translate locks`.
- **Copying user memory is legal under FS locks above the `*** memmap` markers. It is illegal under `mapsMu`, `dataMu`, or `handleMu`** (gofer and tmpfs lock-order comments).

**gofer** (`gofer.go`): `fd.mu > fs.renameMu > d.cachingMu > {dentryCache.mu, d.opMu > {d.childrenMu, fs.syncMu, metadataMu > {mapsMu > handleMu > dataMu; ancestryMu, devMu, inoMu, inodeMu}}}`.
- The comment still says `dentry.metadataMu/mapsMu/handleMu/dataMu`. Those fields are now on **`inode`**, shared by aliases.
- Lookup RPCs run under `renameMu` R plus the parent's `opMu` R (`stepLocked` → `getChildAndWalkPathLocked`). `getRemoteChildLocked(checkForRace=true)` resolves duplicate inserts.
- `renameMu` W is held by `RenameAt`, including the host rename RPC, by `evictCachedDentryLocked`, and by `PrepareSave`/`CompleteRestore`.
- `destroyLocked` drops `renameMu` around `destroyDisconnected`, which does dirty writeback and closes FDs, unless `keepRenameMu`.
- `evictLocked` takes `parent.opMu` W and calls `InvalidateDentry` under it.
- Locking `opMu` or `metadataMu` of several dentries requires ancestor-first order, or `renameMu` W (package comment). Shared-mode revalidation holds `metadataMu` of the walked dentries while it locks a directory, so taking a source inode's `metadataMu` under a destination's `opMu` can deadlock.
- Not every cache change holds `renameMu` (`DecRef` → `checkCachingLocked` with `renameMuWriteLocked=false`), so `dentryCache.mu` still guards the LRU list.
- A shared `dentryCache` across filesystems: when the victim belongs to another fs, the eviction code **unlocks** this fs's `renameMu` (`evictCachedDentryLocked`). Code after an eviction cannot assume `renameMu` was held throughout.
- `IncRef` from 0 is legal only under `renameMu` (`dentry.IncRef` comment). `DecRef` → 0 → `checkCachingLocked`, which may take `renameMu` W. **So a gofer `DecRef` under `renameMu` or `opMu` can self-deadlock. Use `decRefNoCaching` plus the `ds` slice, then `renameMuRUnlockAndCheckCaching`.**

**overlay**: `fd.mu > renameMu > dirMu`, then `copyMu > devMu, mapsMu > dataMu, ancestryMu, landlockMu`. An outer overlay's locks come before an inner overlay's (higher `stackDepth` first).

**erofs** (`erofs.go`): `dentry.cachingMu > dentry.dirMu > {inode.dirMu, inodeBucket.mu > inode.inlineTailMu, filesystem.cacheMu}`. `cachingMu` is released before `destroy()`: the cascade can cache the parent, overflow the cache, and evict an unrelated dentry, which would hold two `cachingMu`. `refs = -1`, set under `parent.dirMu`, stops a second destroy.

**tmpfs**: `filesystem.mu` (global RW) `> inode.mu > offMu > mapsMu > dataMu > pagesUsedMu`. `nlink` is guarded by `filesystem.mu`.

**kernfs**:
- `Filesystem.mu > TaskSet.mu > Task.mu`, and `Filesystem.mu > Dentry.dirMu > mountMu > vfs.Dentry.mu`.
- The last `DecRef` of a kernfs dentry needs `fs.mu` for writing, and `Dentry.DecRef` takes that lock itself when the count reaches zero (not for an anonymous inode). So call `Dentry.DecRef` only when `fs.mu` is not held. Under `fs.mu` W, use `decRefLocked`. Under `fs.mu` R, use `deferDecRef`, `SafeDecRef`, `SafeDecRefFD`, or `DeferDecRefFD`. `Getlink` must use `DeferDecRefFD`. The comment on `Filesystem.mu` still shows a `DecRef` call under the write lock; follow the code.
- `processDeferredDecRefs` requires that neither `fs.mu` nor `dirMu` is held.
- `Inode.Lookup` and `Inode.Valid` run under `fs.mu` R plus `parent.dirMu` (`revalidateChildLocked`). For FUSE, that means a **blocking daemon round trip under kernfs locks**.
- `Open` of non-regular files drops `fs.mu` first (`kernfs/filesystem.go` "Open may block").
- Every `dirMu` holder also holds `fs.mu`. With `fs.mu` held for writing, code may drop `dirMu` and the children can't change (`checkCreateOrFindExistingLocked`). procfs sets `NoNegativeDentries`, so a lookup error wins over `EEXIST` at create.

**lisafs server** (`lisafs/lisafs.go`): `Server.renameMu > Node.opMu > Node.childrenMu > Node.controlFDsMu`. Handlers use `safelyRead` (renameMu R + opMu R), `safelyWrite` (opMu W), or `safelyGlobal` (renameMu W). `forEachOpenFD` callbacks must not drop an FD's last ref.

**fuse**: `DeviceFD.mu > connection.mu`. `inode.attrMu` guards attributes (`+checklocks`).

**pipe**:
- `Pipe.mu` guards the buffer.
- **Both `SpliceFromNonPipe` (around `in.Read`) and `SpliceToNonPipe` (around `out.Write`) hold `pipe.mu` across the other file's I/O.** The other file must not block on, or reenter, this pipe.
- `spliceOrTee` locks two pipes through `lockTwoPipes`.

**cgroup2fs**: BPF state is guarded by the filesystem's `treeMu`, not a
per-cgroup mutex: the attach check walks ancestors and needs a stable
tree (`pkg/sentry/fsimpl/cgroup2fs/cgroup.go` `IfBPF`, `WriteBPF`).

## Contracts

- **`FilesystemImpl`** (`vfs/filesystem.go`):
  - "must resolve the path before performing any other checks, including rejection".
  - Unless otherwise specified, the impl does the permission checks.
  - Returning the earliest listed errno "is preferable".
  - Statx uid/gid are KUIDs/KGIDs.
- **Resolve errors**: `*At` methods "If … returns an error returned by ResolvingPath.Resolve*(), then !rp.Done()". Errors from `CheckMount`/`CheckRoot`/`HandleSymlink`/`HandleJump` must reach VFS **unwrapped**, because `rp.handleError` type-switches on `resolveMountPointError` and the other resolve error types. VFS reruns the whole impl method after a mount crossing. **Work done before the resolve error must be idempotent.**
- **`GetDentryAt`/`GetParentDentryAt`** return +1. `LinkAt`/`RenameAt` do "not take ownership of references on vd/oldParentVD".
- **`RenameAt` errno order** (`vfs/filesystem.go` RenameAt comment):
  1. `EINVAL` for flags.
  2. "."/".." → `EEXIST` with `NOREPLACE`, else `EBUSY`.
  3. `EXDEV`.
  4. `ENOTDIR`/`EEXIST`/`ENOENT`.
  5. Descendant → `EINVAL`.
  6. Ancestor replace → `ENOTEMPTY`.
  7. Self-rename → nil.
  8. `EACCES`, `ENOTDIR`/`EISDIR`, removed parent → `ENOENT`, moved dir not writable → `EACCES`, `ENOTEMPTY`.

  The mountpoint `EBUSY` comes from `PrepareRenameDentry`/`PrepareDeleteDentry`.
- **`WalkAncestors`**: visit "must not acquire filesystem locks". **`CachedChild`**: no permissions, no I/O, no revalidation. **`LandlockSlot`**: "must not acquire locks".
- **`FileDescriptionImpl`** (`vfs/file_description.go`):
  - PRead and PWrite "permitted to return partial … with a nil error".
  - `O_APPEND` PWrite ignores the offset.
  - `Stat` with `AT_STATX_SYNC_DONT_SYNC` "cannot take locks preceding memmap.MappingIdentity locks".
  - `Allocate`: `EISDIR`, `ESPIPE`, or `ENODEV`.
  - `OnClose` errors do not stop the close.
  - `RegisterFileAsyncHandler` runs with `flagsMu` held. On error it must leave the handler unregistered.
- **Read of 0 bytes**: lisafs `ClientFD.Read` converts `NumBytes==0 && len(buf)>0` into `io.EOF` (splice depends on this).
- **Writes and `EndWrite`**: finish every inode change (timestamps, link count) between `Mount.CheckBeginWrite` and `EndWrite`. A change after `EndWrite` is outside the write, and a concurrent read-only remount can succeed before it.
- **kernfs open**: `mayOpen` returns `EISDIR` for a directory opened for writing before it calls `CheckPermissions`. A new deny there must not turn `EISDIR` into `EPERM`.
- **tmpfs**: truncate helpers (`truncateNoTimeUpdateLocked`) don't change timestamps; the caller does, so `SetStat` changes ctime once. `Translate` fills and charges a fault-around range (64 KiB, or a huge page) clipped to EOF. If the mount's size limit can't take it, it retries with the required range only. Memfds don't fault around beyond `optional`.
- **`FileDescription.Init`** must come first. `SetCreated` only "before the FD is visible to other goroutines".
- **Landlock**:
  - `vfs.OpenAt` refuses (`EACCES`) any impl `OpenAt` that succeeds without `rp.CheckLandlock*` when the caller has a domain.
  - Mutations without the check only get a warning (`warnIfLandlockUnchecked`).
  - `CheckLandlockCreate` "must pass before the file is created".
  - `LandlockCheckedOps` "must return the same set every time" (`vfs/landlock_gate.go`).
- **kernfs `Inode`**:
  - `Lookup` "must return the child with an extra reference".
  - `Readlink` runs with "no kernfs locks held". `Getlink` returns a +1 `VirtualDentry` for magic links.
  - `Rename` requires the caller to serialize. `RmDir` must update the parent's link count. `NewFile` with `O_EXCL` "never returns an existing file".
- **`memmap.Mappable.Translate`** postconditions: `memmap.CheckTranslateResult`. `AddMapping`/`RemoveMapping` must match `writable`.
- **lisafs wire**:
  - Each RPC has a fixed `MID` (`lisafs/message.go`, last is `ConnectWithGroups = 34`) and a `handlers` array entry (`lisafs/handlers.go`).
  - The server answers `EOPNOTSUPP` to a MID that has no handler or that the connection's `ConnectionImpl.SupportedMessages` doesn't list (`Connection.handleMsg`).
  - The client gates new MIDs on `Client.IsSupported`. Examples: `Flush`, `RenameAt2`, `ConnectWithGroups` → `ConnectWithCreds` (`client_file.go`).
  - A server-side unmarshal failure returns `EIO`. `PReadHandler` bounds `Count` in uint64 (`ENOBUFS`).
  - `PReadResp.CheckedUnmarshal` rejects `NumBytes > len(Buf)`. `chunkify` **panics** if the server reports more bytes than requested.
  - `Client.CloseFD(flush=false)` queues the FDID and sends closes in batches of `fdsToCloseBatchSize` (100). Releasing Sentry dentries doesn't close the gofer's FDs until a flush.
  - Gofer `regularFileFD.OnClose` sends `Flush` on each `close(2)` of a writable FD (skipped in exclusive mode with dirty pages). `Close` releases the FDID. With a donated host FD, writes go to the host directly (`handle.writeFromBlocksAt`), and the gofer sees no `Write` RPC.

## Lifecycles

- **Dentry**: live (refs>0) → cached (refs==0, in LRU, still in `parent.children`) → evicted (`InvalidateDentry`, removed from children) → destroyed (refs=-1). Delete path: `PrepareDeleteDentry` → RPC/impl → `CommitDeleteDentry` (dead=true, `forgetDeadMountpoint` umounts mounts in other namespaces) or `AbortDeleteDentry`.
  - Concurrent observers can `TryIncRef`-fail on a cached dentry (refs 0) and must go through the FS lookup.
  - Gofer `filesystem.Sync` flushes only `syncableDentries`. `destroyDisconnected` removes a dentry from that list, so `sync(2)` never flushes a file that was closed and evicted.
  - Gofer shared-mode `revalidateOne` checks only a child that is already cached. `child == nil` at unlink doesn't prove that no inode holds host FDs opened through that name: a surviving hard-link alias keeps them (`inodeByKey`).
  - inotify: the parent's `IN_DELETE|IN_ISDIR` fires at `rmdir`; the child's `IN_DELETE_SELF`/`IN_IGNORED` fire when its last reference drops (gofer `unlinkAt` comment at `HandleDeletion`, which is idempotent).
  - `checkCachingLocked` tolerates already-destroyed dentries (refs==-1).
- **Mount**:
  - Created disconnected (`NewDisconnectedMount`), then `connectLocked`, or `attachTreeLocked` for propagation.
  - On failure, `abortUncommitedMount` (precondition `mnt.ns == nil`).
  - Removed by `umountTreeLocked`, or by `forgetDeadMountpoint` on mountpoint deletion.
  - Path walks read `vfs.mounts` under the `mounts.seq` seqcount. Writers wrap changes in `BeginWrite`/`EndWrite`.
  - Mount promises: `maybeBlockOnMountPromise` runs before every `OpenAt` retry.
- **Overlay copy-up**: lower-only → `copyMu` W → create the upper file (`copyUpMaybeSyntheticMountpointLocked`, which may drop `renameMu` during data copy if `mayUnlockRenameMu`) → `copiedUp=1`.
  - Open FDs switch lazily in `regularFileFD.currentFDLocked`, which re-opens the upper file with the FD's flags and carries over the offset.
  - Lower mappings are invalidated through `lowerMappings`. Any FD path that skips `currentFDLocked` keeps operating on the lower file.
  - `regularFileFD.OnClose` takes a ref on `cachedFD` before it drops `fd.mu`: another user of the description can copy up and release the cached lower FD.
- **Overlay rename of a directory into a merge directory**: a pure upper directory gets the opaque marker before the upper rename; a merge directory gets it after the rename commits (`checkSetOpaque`, no `redirect_dir`). Overlay keeps no opacity state in memory: after a denied write it reads the marker back.
- **Pipe/FIFO**: `VFSPipe.Open` uses the `rOpen`/`wOpen` counters and `writerGeneration`. "A failed open must neither wake readers nor advance their writer" (`kernel/pipe/vfs.go`). `Release` decrements and notifies.
- **FUSE request**: once the server has read a request, a signal queues `FUSE_INTERRUPT` (`markInterruptedLocked`), and the Sentry keeps waiting; only a fatal signal or a stop ends the wait. A checkpoint stop restarts the syscall, so a non-idempotent request can run twice. Code that may run on `Task.AsyncContext()` (AIO) must not `t.Block`: `blockingTask` compares `GoroutineID` with `goid.Get`.
- **FUSE host transport** (`host_connection.go`): each request is one `SOCK_SEQPACKET` datagram. `InitSend` masks `fuseDatagramUnsafeInitFlags` (`FUSE_BIG_WRITES`), since a `max_write`-sized `FUSE_WRITE` exceeds the datagram limit.
- **FUSE connection**: uninitialized → `InitRecv` (`connection_control.go`) → initialized (`setInitializedLocked`) → `Abort` (`ECONNABORTED`, then `ENOTCONN`). `callFuture` blocks while `numActiveRequests >= maxActiveRequests` unless `r.force`.
- **proc tasks**: `taskOwnedInode.Valid` is false at `TaskExitDead`. `checkTaskState`: zombie → `EACCES`, dead → `ESRCH`. `getMMIncRef` returns `io.EOF` when the mm is gone.

## Save/restore

- **Order** (`vfs/save_restore.go`):
  1. `PrepareSave`: first `detachDeletedLandlockObjects` (descending `LandlockStackDepth`), then each fs's `PrepareSave` in `GetFilesystems` order (unordered).
  2. Stateify `beforeSave`/save.
  3. `BeforeResume` (save path), or on restore: load → `afterLoad` → `CompleteRestore` in ascending `filesystemStackDepth` (0 without `FilesystemImplStackDepth`; overlay returns `stackDepth`).
- **gofer `PrepareSave`**:
  - Requires `iopts.UniqueID.Path`.
  - Runs `evictAllCachedDentriesLocked` under `renameMu` W and `savePipeData` for readable FIFOs.
  - Calls `prepareSaveDead` for dead dentries in `syncableDentries`, then `fs.Sync`, then `prepareSaveRecursive`.
  - `dentry.beforeSave` **panics** if a dead dentry is missing from `savedDeletedOpenDentries`.
- **gofer nosave state**:
  - `client`, `mf`, `inoByKey`, `inodeByKey`, all mutexes, `readFD`/`writeFD`/`mmapFD`, `xattrCache`, `negativeChildrenCache`, `dirents`, `superseded`.
  - `afterLoad` resets the FDs to -1 (`inode`, `directfsInode.controlFD`, `specialFileFD.handle.fd`) and rebinds `fs.mf`.
- **gofer `CompleteRestore`** (`gofer/save_restore.go`), under `renameMu` W:
  1. Requires `procSelfFD` if directfs is on. Gets the server FD from `vfs.RestoreFilesystemFDMapFromContext` by `UniqueID`.
  2. Rebuilds `inoByKey`, `inodeByKey`, and `devMinorByHostDev`.
  3. Runs `restoreRoot` → `restoreDescendantsRecursive` → `restoreDeleted`, which recreates each deleted open file or directory on the host at its original name (at `<name>.tmp-gvisor-restore-<hex>` only when that name exists again, `EEXIST`).
  4. Reopens the special-file FDs; write-only FIFOs go last.
  5. Unlinks the recreated files, then the recreated directories.

  Restore validates file types with `validateRestoredFileType` and returns `vfs.ErrCorruption` on a type or rdev change. Use `ErrCorruption`/`PrependErrMsg` so the error class survives wrapping.
- **Re-derive on the destination**: host device numbers (`devMinorByHostDev`), the host FDs, erofs `shouldUseReadForIO(imageFD)`, the FUSE transport (a host-transport conn is aborted in fuse `PrepareSave`, and `lostHostConn` replaces it). The overlay `dirInoCache` key comes from `dirInoLayer`, which must match `lookupLocked`/`GetFilesystem`.
- **Options**: `PrepareSaveOptions.ValidateMetadata`, `CompleteRestoreOptions.ValidateFileSizes`/`ValidateFileModificationTimestamps`. A new remote-backed fs must honor them.

## Trust boundaries

- **Guest syscall → VFS**: `vfs.OpenAt` masks `ValidOpenFlags`/`ValidOPathFlags` and mode bits. Permissions come from impl calls to `GenericCheckPermissions`, `CheckSetStat`, `MayWriteFileWithOpenFlags`, and `CheckLimit` (`vfs/permissions.go`). User memory enters only through `usermem.IOSequence`.
- **Sentry → gofer** (the gofer distrusts the Sentry):
  - `CheckedUnmarshal` → `EIO`.
  - `checkSafeName` (no "/", ".", "..", "").
  - `c.opts.Readonly` → `EROFS` on every mutating handler.
  - `fd.readable`/`fd.writable` → `EBADF`.
  - The host opens use `O_NOFOLLOW` (`runsc/gofer/fs/lisafs.go` `openFlags`) and re-open through `procSelfFD` with `&^O_NOFOLLOW` only on an already-pinned FD.
  - The seccomp allowlist comes from `hostFSAccess` (`runsc/cmd/gofer.go`) → `HostFSAccess`. Each level adds the syscalls of the RPCs it serves. `rules` starts from a copy of the base `allowedSyscalls` and merges each level's set into it; nothing is removed. The base stays at every level, `HostFSNone` included: `openat` with `O_NOFOLLOW|O_CLOEXEC|O_NOCTTY` (plus `O_NONBLOCK`, `O_PATH`, `O_DIRECTORY`), and `pread64`.
  - Sockets and symlinks use `O_PATH` host FDs, where `f*xattr` and `fchmod` fail with `EBADF`. Their xattrs go by path (`Lgetxattr(fd.Node().FilePath())`), which fails once that name is unlinked. Socket `SetStat` uses `fchmodat` through `procSelfFD`.
- **gofer → Sentry**: response size and count checks (`PReadResp.CheckedUnmarshal`, `SndRcvMessage` "response … too large" → `EIO`). In shared interop, the host can change files at any time: `revalidatePath` covers only the walked path, and `renameMu` does not exclude the host.
- **FUSE daemon → Sentry** (fully untrusted):
  - `Response.Error` maps invalid errnos to `EINVAL`.
  - `UnmarshalPayload` checks **only the minimum size**. Variable-length replies (read, readdir, readlink, xattr) need their own bounds checks, e.g. `read_write.go` "Write more than requested? EIO".
  - A file-type change in a lookup reply makes `inode.Valid` fail, so the dentry is revalidated (`pkg/sentry/fsimpl/fuse/inode.go`).
  - The `Ino` and `Mask` fields of replies need to be checked before use.
- **directfs**: the Sentry makes host syscalls itself. `hostOpenFlags` includes `O_NOFOLLOW`. Those syscalls are allowed only by `hostFilesystemFilters` (`runsc/boot/filter/config/config_main.go`).
- **Mount namespace files**: all namespace IDs come from `lastMountNamespaceID`. `mntNSLoop` compares the file's namespace with the caller's (`canMountNSFile`: the file's namespace must be newer, and an anonymous one never is).
- **proc**: `kernel.ContextCanTrace` gates `/proc/[pid]/{fd,mem,environ,…}` (`proc/task_fds.go`, `task_files.go`).

## Trace recipes

**New FileDescription / file type**
1. Find `fd.Init` and check `FileDescriptionOptions`: `DenyPRead`/`DenyPWrite`, `UseDentryMetadata`, `SpecialFile` (which skips `CheckBeginWrite`), `AllowDirectIO`.
2. Walk the `impl.Release` path. It runs in the final-`DecRef` caller's lock context, including error unwinds after `Init` (inotify close, `POLLHUP`).
3. If it is mmapable: `ConfigureMMap`, then check that the `Translate` locks sit below `activeMu` and run `memmap.CheckTranslateResult`.
4. Check the stateify fields: is each one savable? Is there an `afterLoad` for host state?

**New path syscall or flag**
1. `pkg/sentry/syscalls/linux/sys_*.go` → `vfs.<Op>At` in `vfs/vfs.go`: flag masking and the `handleError` retry loop.
2. Check every `FilesystemImpl` that implements the op: gofer, overlay, tmpfs, kernfs (proc, sys, cgroupfs, fuse), erofs. A missing one silently takes the default.
3. Check that resolution comes before the `EOPNOTSUPP` checks and that the errno order matches the interface comment.
4. Is there a Landlock check (`CheckLandlock*`) before the side effect? Is there an inotify event after success only?

**New gofer operation**
1. Implement it in both `lisafsInode` and `directfsInode`, plus the synthetic `nil` case. `inode_impl.go` type switches panic on default.
2. Lock context: which of `renameMu` R/W, `opMu`, and `metadataMu` are held? Any `DecRef` must go through `decRefNoCaching` plus `ds`.
3. directfs: check that `hostFilesystemFilters` allows the syscall with argument restrictions, in every mode.
4. Shared interop: act on a pinned FD, not by name, after `revalidateOne`.

**New lisafs RPC**
1. Add a new `MID` in `message.go` (see `probes/fs.md`, "lisafs wire compatibility").
2. Add the `handlers` entry. In the handler: `Readonly` → `EROFS`, `CheckedUnmarshal` → `EIO`, `checkSafeName`, a `lookup*FD` with `DecRef`, and the right `safely{Read,Write,Global}`.
3. Add a `ControlFDImpl`/`OpenFDImpl` method (`lisafs/fd.go`) and its implementation in `runsc/gofer/fs/lisafs.go`, plus the gofer seccomp rules (`runsc/gofer/fs/filter/config/config.go`).
4. Client: see `probes/fs.md`, "lisafs wire compatibility".

**New saved field / nosave cache**
1. Check `+stateify savable` and the field tag. If the field is `nosave`, find who rebuilds it (`afterLoad` vs `CompleteRestore`).
2. `afterLoad` runs before `CompleteRestore` and before host FDs exist. Host-dependent values belong in `CompleteRestore`.
3. Stacked filesystems: does it depend on lower layers already being restored (`StackDepth`)?
4. Does save accept a state that restore rejects (`ErrCorruption` paths)?

**New lock or lock-held call**
1. Place it in the package's lock-order comment (`vfs.go`, `gofer.go`, `overlay.go`, `tmpfs.go`, `kernfs.go`, `lisafs.go`).
2. List what runs under it: user copy (forbidden under `mapsMu`/`dataMu`/`handleMu`/`evMu`), `DecRef` (gofer: checkCaching; kernfs: needs `fs.mu` W; vfs: `delayDecRef`), `Watches.Notify` (`OnZeroWatches`), and blocking RPCs or the FUSE daemon.
3. Check the `Commit*Dentry` return values: are they DecRef'd after unlock?

**New kernfs/proc file**
1. Check the `Lookup` ref transfer and `Keep`. Do `Getlink` returns use `DeferDecRefFD`?
2. Per-task files: `checkTaskState`, `getMMIncRef`, `ContextCanTrace`. Write authority must be rechecked at `Write`, not only at open.
3. Check `DynamicBytesFD` write semantics: is the value committed only after a full parse?

**splice or pipe change**
1. Is `consumeLocked(n)` applied exactly once? Check the `ErrWouldBlock` synthesis in `SpliceToNonPipe`.
