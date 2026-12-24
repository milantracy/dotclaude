# gVisor probes: filesystem

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").

| Section | Lenses |
|---|---|
| lisafs wire compatibility | correctness, catch-all, design |
| FUSE replies and lisafs requests are untrusted | correctness, catch-all, security, hardening |
| Seccomp rules that depend on the mount mode | correctness, catch-all, security, hardening |
| Dentry caches, revalidation, and the rename lock | correctness, catch-all, concurrency, performance, security |
| Inode identity and state shared by aliases | correctness, catch-all |
| Filesystem save/restore | correctness, catch-all |
| Filesystem checkpoint format and version | correctness, catch-all, design |
| Linux-visible results: errno order and metadata | correctness, catch-all |
| Overlay markers and multi-step upper changes | correctness, catch-all |
| Credentials and authority at the point of use | correctness, catch-all, security |
| Sysctl and control-file I/O | correctness, catch-all, security |
| Per-namespace proc files | correctness, catch-all, security |
| splice holds `pipe.mu` across the source read | correctness, catch-all, concurrency |
| Open, close, and inotify events | correctness, catch-all, concurrency |
| Host mappings and per-open handles | correctness, catch-all, performance |
| Mount authority and mount targets | correctness, catch-all, security |
| Unwinding a failed mount or filesystem construction | correctness, catch-all |
| Gofer rootfs setup | correctness, catch-all, security |
| Page accounting and per-mount state | correctness, catch-all, performance |
| Zero-length and partial transfers | correctness, catch-all |
| Directory offsets that getdents resumes from | correctness, catch-all |
| cgroup counters aggregated over the tree | correctness, catch-all |
| Test validity | catch-all, tests |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## lisafs wire compatibility

`runsc` ships the gofer with the Sentry, but internal builds release them
separately, so an old Sentry can talk to a newer gofer and the reverse. An existing lisafs message must never change; new behavior needs a
new message ID that the client checks.
- Ask: does the diff change a `*Req` or `*Resp` struct that already exists? Report it as a rule finding.
- Ask: does the client of a new RPC call `Client.IsSupported` and fall back? Does it reject a returned count larger than the request?
- Anchors: `pkg/lisafs/client.go` `IsSupported`, `SndRcvMessage`, `SupportedMs`; `pkg/lisafs/client_file.go`; `pkg/lisafs/handlers.go`.

## FUSE replies and lisafs requests are untrusted

(Adds to probes.md, "Untrusted values".) A FUSE server is part of the
workload, and the gofer reads requests from a Sentry that may be compromised.
Replies from the gofer to the Sentry are trusted ("Not findings").
- Ask: try `hdr.Len` shorter than the header, `PReadReq.Count` near 2^32, and a payload length that wraps.
- Ask: does a negative errno from a FUSE reply pass through a check that rejects values that are not valid Linux errnos before `linuxerr.ErrorFromUnix`? Does a reply that "can't happen" (`EEXIST` from `FUSE_LOOKUP`, an unknown file type, an empty payload) return an error instead of panicking or dereferencing nil?
- Anchors: `pkg/sentry/fsimpl/fuse/request_response.go` `UnmarshalPayload`, `(*Response).Error`; `pkg/sentry/fsimpl/fuse/connection_control.go` `InitRecv`; `pkg/errors/linuxerr/linuxerr.go` `ErrorFromUnix`; `pkg/syserr/syserr.go` `IsValid`; `pkg/lisafs/sock.go` `rcvMsg`; `pkg/lisafs/message.go` `CheckedUnmarshal`.

## Seccomp rules that depend on the mount mode

(Adds to probes.md, "Sentry-to-host boundary".) The Sentry's host-FS syscalls
are added only when directfs is on. The gofer's allowlist shrinks when every
mount uses directfs (it then requires `O_NOFOLLOW` on `openat`). A new host
syscall on a path that runs in another mode kills the sandbox with `SIGSYS`.
An `err != nil` check can't catch that.
- Ask: in which modes does the new syscall run? Check `--directfs=false`, a per-mount lisafs opt-out, imported stdio or PTY, `exec --exec-fd`, and a bind mount whose root is a FIFO or device.
- Ask: is the rule restricted by argument (non-negative FD, empty path, `AT_EMPTY_PATH`), so that it can't walk host paths? Can an optional feature probe be killed by an inherited allowlist instead of failing?
- Ask: does a new host operation resolve a path or follow a final symlink where it could act on the FD (reopen through `procSelfFD`, open with `hostOpenFlags`)?
- Ask: does a handler keep a syscall "only for case X" (a directory FD, a failed FD donation)? Seccomp sees neither the FD type nor the donation result. The handler option and the filter level must come from one effective setting, and each level only adds rules to the base set (see `mech/fs.md`, "Trust boundaries").
- Anchors: `pkg/sentry/fsimpl/gofer/directfs_inode.go` `procSelfFD`, `hostOpenFlags`; `runsc/boot/filter/config/config_main.go` `hostFilesystemFilters`; `runsc/gofer/fs/filter/config/config.go` `HostFSAccess`; `runsc/cmd/gofer.go` `hostFSAccess`; `runsc/gofer/fs/filter/config/config_main.go` `allowedSyscalls`; `pkg/fsutil/fsutil_unsafe.go`.

## Dentry caches, revalidation, and the rename lock

(Adds to probes.md, "Lifetimes and references" and "Locks, blocking, and wakeups".)
A child dentry holds a reference on its parent; a parent holds none on its
children. Each `IncRef` must check caching again. Gofer `renameMu` held for
writing blocks every lookup on the mount, and a parent's `opMu` held for
writing blocks lookups in that directory, so host I/O must not run under
them.
- Ask: can two goroutines whose `DecRef` overflows the cache pick the same victim? Is a lock dropped between "remove from cache" and "destroy"? Watches don't pin a dentry: does eviction skip a dentry with watches, and does `OnZeroWatches` rerun caching?
- Ask: does new per-file state live only on a gofer dentry (an xattr, a marker)? Eviction drops it; write it through. For a cache or a retained resource, count the Sentry's host FDs and live heap after N operations with no guest FD open, at `--dcache` 0, the default, and above 1000, and with a low `RLIMIT_NOFILE`.
- Ask: does eviction, writeback, host close, or copy-up data transfer now run under `renameMu` or a parent's `opMu`? What is the latency of the lookup that triggers eviction of N victims?
- Ask: does a batch drop a victim's `inodeByKey` entry before its turn, so a reopen creates a second inode with stale data?
- Ask (shared interop): revalidation follows only the accessed path, and `renameMu` doesn't exclude host writers. If the host replaces the entry between the walk and a mutating RPC by name (unlink, setstat, cleanup), what is destroyed? Act on a pinned FD or fail closed.
- Ask (adds to probes.md, "Fields owned by another task or object"): is a gofer or kernfs `dentry.name` or parent read during a concurrent rename without `renameMu`, or are mount flags read directly instead of through `Mount.Options()`?
- Anchors: `pkg/sentry/fsimpl/gofer/revalidate.go`; `pkg/sentry/fsimpl/gofer/gofer.go` `checkCachingLocked`, `evictCachedDentryLocked`, `destroyLocked`, `renameMu`, `syncCachedFile`; `pkg/sentry/fsimpl/gofer/filesystem.go` `renameMuRUnlockAndCheckCaching`, `dentrySlicePool`; `pkg/sentry/vfs/mount.go` `(*Mount).Options`; `pkg/sentry/fsimpl/erofs/erofs.go` `checkCaching`, `OnZeroWatches`.

## Inode identity and state shared by aliases

In tmpfs and gofer the inode owns `st_ino`, nlink, timestamps,
`vfs.Watches`, file locks, a FIFO's pipe, and Landlock rules, and every name
of the inode (hard links, two bind paths to one host file) shares them.
Overlay has no inode: its hard links deliberately do not share watches,
`writeCount`, or file locks. Once copy-up or a replacement breaks a link, the
identities must differ. The host can reuse a (device, inode number) key for a
file of another type.
- Ask: create links A and B, attach state through A (watch, flock, FIFO reader), use B. Do `stat`, `flock`, the pipe, and nlink agree? After copy-up of A? After A is unlinked or evicted?
- Ask: does a gofer creation race with a lookup through another path and install a second inode? Does ownership of host FDs move when the owning dentry is evicted?
- Ask: before the change adopts a cached inode (`getOrCreateInode`) or a file reopened by path (restore, rebind), does it check the file type, the inode number, and a device's number, and fail with an error instead of panicking in a metadata update? A synthetic child has no remote file, so a remote `O_EXCL` create does not detect it. All tmpfs whiteouts share one inode but are not hard links.
- Ask: does the fix filter names that fail lookup out of a gofer listing? Native overlayfs lists them too. Handle `ENOENT` in overlay's whiteout checks, not in the gofer: the filter costs a stat per entry and hides the overlay bug from the test.
- Ask: are overlay `dirInoCache` keys computed the same way at lookup and at restore? Is `stat.Mask` checked before a field is used? FUSE leaves `Ino` zero without `STATX_INO`.
- Anchors: `pkg/sentry/fsimpl/gofer/gofer.go` `inodeByKey`, `(*dentry).Watches`; `pkg/sentry/fsimpl/overlay/overlay.go` `newDirIno`, `dirInoCache`; `pkg/sentry/fsimpl/overlay/filesystem.go` `lookupLocked`; `pkg/sentry/vfs/inotify.go` `HandleDeletion`; `pkg/sentry/fsimpl/gofer/gofer.go` `getOrCreateInode`; `pkg/sentry/fsimpl/gofer/save_restore.go` `validateRestoredFileType`; `pkg/sentry/fsimpl/tmpfs/tmpfs.go` `ovlWhiteout`.

## Filesystem save/restore

(Adds to probes.md, "Save/restore".) Gofer `PrepareSave` evicts cached dentries
and captures deleted-but-open files. `PrepareSave` runs filesystems in no
particular order; only the Landlock detach runs stacked filesystems first
(descending `LandlockStackDepth`). `CompleteRestore` runs filesystems in
ascending `filesystemStackDepth` (0 when `StackDepth` is missing, as for
gofer), so layers restore before an overlay on them.
- Ask: does save accept state that restore will reject (an ACL, a missing path for a pinned device)?
- Ask: can a restore hook wait on guest-served I/O? A FUSE daemon is paused until `Kernel.LoadFrom` returns. Use cached metadata (`AT_STATX_DONT_SYNC`) and the mount's own credentials.
- Ask: does a `nosave` cache plus an `afterLoad` scan cost O(n) at restore where saving the field is cheaper?
- Ask: on another image or host, are values derived from the backing (erofs `shouldUseReadForIO`, device minors) recomputed? Does code compare against a package global that is not rebound?
- Ask: restore reopens files by path. If the path is now occupied, or holds another file type, does restore use a temporary name or fail cleanly? Are deleted open files recreated before special-file FDs reopen their handles? Can a restore-time error latched in a `sync.Once`, under an interruptible context, disable the mount for every later caller?
- Anchors: `pkg/sentry/vfs/save_restore.go` `filesystemStackDepth`, `PrepareSave`, `CompleteRestore`; `pkg/sentry/fsimpl/overlay/overlay.go` `computeStackDepth`; `pkg/sentry/fsimpl/gofer/save_restore.go` `PrepareSave`, `prepareSaveDeletedRegularFile`; `pkg/sentry/fsimpl/erofs/erofs.go` `shouldUseReadForIO`; `pkg/sentry/fsimpl/gofer/save_restore.go` `restoreDeleted`.

## Filesystem checkpoint format and version

(Adds to probes.md, "Save/restore".) The filesystem checkpoint files and the
pgalloc metadata have a compatibility target that the main state stream
doesn't have: `runsc` at head restores a checkpoint saved up to 12 months ago
(`AGENTS.md`, "Filesystem checkpoint versioning"). proto3 ignores unknown
fields, so an older `runsc` reads a newer checkpoint without an error.
- Ask: does the diff change `fscheckpoint.proto`, `pgalloc.proto`, or an on-disk encoding (for example the `multitar` regular-file encodings in tmpfs)? If restore must tell the old form from the new one, or an older `runsc` would misread the new form, is `Manifest.version` or `MemoryFileMetadataProto.version` incremented?
- Ask: after an increment, does restore still accept each version from the past 12 months? Does the diff remove a branch that only an old version takes?
- Ask: an old checkpoint doesn't have a new field. Is the field's zero value what restore needs for that checkpoint?
- Anchors: `pkg/sentry/fscheckpoint/fscheckpoint.proto` `Manifest`; `pkg/sentry/kernel/fscheckpoint.go` (sets the version); `runsc/boot/fscheckpoint.go` (checks it); `pkg/sentry/pgalloc/pgalloc.proto` `MemoryFileMetadataProto`; `pkg/sentry/pgalloc/save_restore.go` `importMetadataProto`; `pkg/sentry/fsimpl/tmpfs/fscheckpoint.go`

## Linux-visible results: errno order and metadata

Linux checks path errors in a fixed order: with a trailing slash, `ENOENT`
before `ENOTDIR`; rename across mounts gives `EXDEV` first; within one
mount, renaming or removing a mountpoint gives `EBUSY` before `ENOTEMPTY`.
Each operation also has fixed metadata effects: ctime on link, unlink,
rename, and `chown(-1, -1)` (by path and by FD); atime on reads; SUID/SGID
and `security.capability` cleared on an unprivileged write, chown, or
truncate; no size or offset change for an empty write.
- Ask: where does a new early check sit relative to the lookup and `PrepareRenameDentry`? Try the target missing, a directory, a mountpoint, and non-empty.
- Ask: when a filesystem passes rename to a server (FUSE through kernfs), does it still reject locally a source that is an ancestor of the new parent, and a trailing slash on a non-directory? A server that accepts the rename otherwise creates a cycle in the dentry tree, and later ancestor walks never end.
- Ask: which timestamps, mode bits, and size does the new path change? Does each change finish before `Mount.EndWrite`, so that a read-only remount can't succeed in between? Does a write that returns n == 0 still extend the size? Does a partial write skip SUID clearing (adds to probes.md, "Validate, then commit")?
- Ask: does an internal copy (copy-up) apply guest-write side effects (mtime, SUID clear) or drop the caller's `RLIMIT_FSIZE`?
- Anchors: `pkg/sentry/vfs/dentry.go` `PrepareRenameDentry`; `pkg/sentry/fsimpl/overlay/filesystem.go` `UnlinkAt`; `pkg/sentry/fsimpl/kernfs/inode_impl_util.go` `TouchAtime`; `pkg/sentry/fsimpl/gofer/regular_file.go` (`ClearSUIDAndSGID`).

## Overlay markers and multi-step upper changes

The mount-time xattr probe must keep an existing opaque marker. A failed
xattr copy stops a copy-up, except `EOPNOTSUPP` from the lower `ListXattrAt`
(returns nil) or from the upper `SetXattrAt` for a name that is not
must-copy (`copyXattrsLocked`). Once an upper rename
or unlink has committed, a later failed step can't be undone. The workload
can change the upper layer directly (user-mounted overlays), so an
unexpected upper state must not panic the Sentry.
- Ask: can a step fail after the upper change committed? Prefer one atomic primitive (`RENAME_WHITEOUT`, `RENAME_EXCHANGE`).
- Ask: does one inode's permission error turn on `noxattr` for the whole mount? Does a failed copy-up leave partial pages charged to the upper?
- Ask: if another user of the upper layer removes or replaces a temporary whiteout or a renamed directory between two steps, does the code fall back or return an error instead of panicking? Does copy-up keep the SUID and SGID bits, and open the upper file `O_RDWR` so that existing mappings can move to it?
- Anchors: `pkg/sentry/fsimpl/overlay/overlay.go` `noxattr`, `xattrOpaque`; `pkg/sentry/fsimpl/overlay/copy_up.go` `mustCopyXattr`, `copyUpDescendantsLocked`.

## Credentials and authority at the point of use

An application can change its UID, so credentials go into each RPC, never
into connection state. Linux checks sysctl permission again on every write,
against the namespace bound to the file. kernfs DAC lets `CAP_DAC_OVERRIDE`
through, which Linux sysctls do not.
- Ask: for a new writable `/proc/sys` or net-policy file: is the writer's current authority (global euid 0, or the capability in the target namespace's owning user namespace) checked in `Write`, not only at open? Try an FD opened as root and written after `setuid`, a passed FD, and a non-root opener with only `CAP_DAC_OVERRIDE`. cgroupfs differs: Linux checks most cgroup files at open, and checks a `cgroup.procs` or `cgroup.threads` migration with the opener's credentials, so a root-opened FD still works after `setuid`. Check with a native test when unsure.
- Ask: does an AIO write (`io_submit`) use the submitter's credentials? `Task.QueueAIO` gives the callback a live task context.
- Ask: does `fsconfig(FSCONFIG_CMD_CREATE)` check the current caller, not the credentials saved at `fsopen`? Does a ptrace-style check use fsuid and effective capabilities where Linux does?
- Ask: in which user namespace is each new capability checked? Kernel-wide settings (trusted xattrs, key limits, non-network sysctls) need the root user namespace (`HasRootCapability`). `linkat(AT_EMPTY_PATH)` uses the user namespace of the FD's opener (`FileDescription.Credentials`). A network-namespace sysctl uses the namespace that owns that network namespace. A file owned by root of the procfs mount's PID namespace lets a user namespace's root change kernel-wide state.
- Ask: does a check that must use the requesting task (a procfs ptrace check) take the credentials of the VFS operation? Overlay passes its mounter's credentials to the lower `OpenAt` and to copy-up, so through an overlay those are not the caller's. Repeat the probe through an overlay on the target, as an unprivileged user, and check that any fallback branch can run.
- Ask: is the owner of a cached `/proc/[pid]` entry recomputed on each access, so it follows the task's `setuid`? Is per-process state (the `mm` of `/proc/[pid]/mem`) bound when the file is opened?
- Anchors: `pkg/sentry/fsimpl/kernfs/inode_impl_util.go` `InodeAttrs.CheckPermissions`; `pkg/sentry/vfs/permissions.go` `GenericCheckPermissions`; `pkg/sentry/kernel/aio.go` `QueueAIO`; `pkg/sentry/fsimpl/fsconfigfd/fsconfigfd.go` `DoCmdCreate`; `pkg/sentry/kernel/context.go` `ContextCanTrace`; `pkg/sentry/kernel/auth/credentials.go` `HasRootCapability`; `pkg/sentry/vfs/file_description.go` `Credentials`; `pkg/sentry/fsimpl/proc/task.go` `taskOwnedInode`.

## Sysctl and control-file I/O

Sysctl I/O differs from a regular file. Linux returns `ENOMEM` for an
oversized count before touching user memory. A copy fault returns `EFAULT`
and consumes nothing. A zero-byte write is a no-op. Numbers parse with C
prefixes. `RLIMIT_FSIZE` doesn't apply, but `DynamicBytesFD` writes go
through `CheckLimit`.
- Ask: try a 64 MiB write, a write with an unreadable last byte, an empty write, `0x200` and `01000`, a two-byte `RLIMIT_FSIZE`, and a splice into a 64 KiB pipe. Does a short write install a truncated value?
- Ask: are parse failures returned as `EINVAL` (never a raw `strconv` error)? Do the stored value, the return count, and the errno for extra tokens (`"0 1"` to a one-number file) match Linux? Linux's generic integer files store values left to right and return a short count; files that take a tuple (`SetPortRange`) check the whole input first. Check with a native test. Does the file's cached value change only after the stack or kernel setter returns nil? After a failed registration (`SetAsyncHandler`), is the old state intact?
- Ask: does a one-byte read format and keep the whole value per FD? Does `fdinfo` seek the FD?
- Anchors: `pkg/sentry/fsimpl/kernfs/dynamic_bytes_file.go` `DynamicBytesFD`; `pkg/sentry/vfs/permissions.go` `CheckLimit`; `pkg/sentry/fsimpl/proc/tasks_sys.go` `ParseInt32Vec`, `SetPortRange`; `pkg/sentry/vfs/file_description.go` `SetAsyncHandler`.

## Per-namespace proc files

A file under `/proc/sys/net` or `/proc/sys/kernel` describes the namespace
it was resolved in. Through a bind mount it keeps describing its source.
kernfs revalidation treats an invalid child as removed and calls
`InvalidateDentry`, which can detach a mount.
- Ask: does the file read `k.RootNetworkNamespace()` where it needs the namespace of the lookup? A `--network=host` sandbox can have netstack child namespaces.
- Ask: with namespace A's file bind-mounted and the caller in B, which namespace does a write change? Can a lookup from B unmount a bind mount over A's file?
- Ask: do the cache key and the inode come from one namespace reference? An async walk (`runsc debug --drain-dcache`) can race a namespace switch.
- Anchors: `pkg/sentry/fsimpl/proc/tasks_sys.go` (`RootNetworkNamespace`); `pkg/sentry/fsimpl/kernfs/filesystem.go` `revalidateChildLocked`.

## splice holds `pipe.mu` across the source read

`VFSPipeFD.SpliceFromNonPipe` holds `pipe.mu` while it calls the source's
read. The source must not block there, and must not consume data before the
pipe accepts it.
- Ask: with a full pipe and `SPLICE_F_NONBLOCK`, does the new read return `EAGAIN` without waiting (VMIN, a rate limit, a daemon reply) and without consuming input (a log cursor, a buffered value)? With the read end closed, `EPIPE`?
- Ask: does an EOF fast path return before `CopyOutFrom` checks the pipe?
- Anchors: `pkg/sentry/kernel/pipe/vfs.go` `SpliceFromNonPipe`.

## Open, close, and inotify events

`IN_CREATE` fires only after the open succeeds. `FileDescription.DecRef`
sends `IN_CLOSE_*`, and a pipe end's release broadcasts `POLLHUP`.
- Ask: on an error path after the FD was built (`EMFILE`, an interrupted FIFO open), does releasing it send a close event or a hangup for an open that never completed?
- Ask: is `HandleDeletion` reachable twice?
- Ask: can the last reference drop inside a copy or under a filesystem lock (`Inotify.evMu`, the kernfs lock that `deferDecRefVD` exists for)?
- Ask (adds to probes.md, "Calls made under a lock"): which callbacks does the change run with filesystem locks held? `Watches.Notify` can expire an `IN_ONESHOT` watch and call `OnZeroWatches`; the references returned by `CommitDeleteDentry` and `InvalidateDentry` can release a dead mountpoint's filesystem; `Generate` can call `Seek`; a copy-out can take `mappingMu`. Can any of them take `renameMu`, `mountMu`, `Inotify.evMu`, or a dentry mutex that the caller holds? To defer the work, append to the caller's `ds` list; a new goroutine is lost across save/restore.
- Ask: does code drop `fd.mu` and then call a wrapped FD (overlay `cachedFD`) without its own reference? Another user of the same description can copy up and release it.
- Anchors: `pkg/sentry/vfs/file_description.go` `DecRef`; `pkg/sentry/vfs/inotify.go` `HandleDeletion`; `pkg/sentry/fsimpl/kernfs/filesystem.go` `deferDecRefVD`; `pkg/sentry/vfs/inotify.go` `(*Watches).Notify`; `pkg/sentry/vfs/dentry.go` `CommitDeleteDentry`, `InvalidateDentry`; `pkg/sentry/fsimpl/proc/task_fds.go` `(*fdInfoData).Generate`; `pkg/sentry/fsimpl/overlay/regular_file.go` `OnClose`.

## Host mappings and per-open handles

`dentry.Translate` returns the host mapping when `mmapFD >= 0` and
`forcePageCache` is off. Then `MAP_SHARED` stores never reach Sentry dirty
tracking, writeback accounting, or io limits. `disable_file_handle_sharing`
(set by runsc for NFS and FUSE binds) gives each open its own handle.
- Ask: does the feature's claim hold for a shared mapping of a gofer file with a host FD? With per-open handles? With read and write handles split?
- Ask: on a handle upgrade (`ensureSharedHandle`), is the old handle's close error or mapping kept consistent with the new FD?
- Ask: who owns each host FD, and can it be closed twice (at restore and at `Loader.Destroy`) or used after close? Is the stored FD set to -1 before the close? Does a mapping upgrade replace a live mapping with `MAP_FIXED` when `mprotect` would do? Does close flush a host FD that lisafs donated?
- Anchors: `pkg/sentry/fsimpl/gofer/regular_file.go` `Translate` (`mmapFD`, `forcePageCache`); `pkg/sentry/fsimpl/gofer/gofer.go` `ensureSharedHandle`, `disable_file_handle_sharing`.

## Mount authority and mount targets

A propagation change needs the root of a mount (`vd.dentry == vd.mount.root`)
and `CAP_SYS_ADMIN` in that mount namespace's owner. A remount wakes only the
target's namespace. Removing a dentry that is a mountpoint in the caller's
mount namespace returns `EBUSY` (`PrepareDeleteDentry`). When it is a
mountpoint only in other namespaces, the removal succeeds and those mounts
are detached (`CommitDeleteDentry`); `InvalidateDentry` detaches them too.
- Ask: reached through an `O_PATH` procfd or a bind alias, which mount does the operation change?
- Ask: does an unlink or rmdir skip `PrepareDeleteDentry`, or a rename skip `PrepareRenameDentry`, so that it removes a mountpoint of the caller's own namespace without `EBUSY`? Detaching mounts of other namespaces is by design.
- Ask: does a cross-parent directory rename check write permission on the moved directory (`..` changes), as tmpfs `RenameAt` does?
- Ask: bind, `open_tree`, `move_mount`, propagation, and overlay layers all copy mounts. Does the new path make the same checks as the others (`umounted`, namespace membership, unbindable, locked children, `MountTooRevealing`), so that it can't reverse a detach or reveal what a locked mount hides? What does propagation attach in peer and slave mounts? A propagated mount-namespace file creates a reference cycle.
- Anchors: `pkg/sentry/vfs/propagation.go` `SetMountPropagationAt`, `propagateMount`; `pkg/sentry/vfs/namespace.go` `CloneTreeToAnonNS`; `pkg/sentry/vfs/mount.go` `MountTooRevealing`; `pkg/sentry/vfs/mount.go` (`ns.notify`); `pkg/sentry/vfs/dentry.go` `PrepareDeleteDentry`; `pkg/sentry/fsimpl/tmpfs/filesystem.go` `RenameAt`.

## Unwinding a failed mount or filesystem construction

(Adds to probes.md, "Publish when complete, unwind on failure".) When
`GetFilesystem`, a bind, a clone, or an attach fails partway, the root is
released with `DecRef`, not destroyed.
- Ask: make each step after the first allocation fail. What is left behind: a cgroup registry entry, a clone still in a peer group, a directory created before validation (an overlay `work` directory)? Does cleanup `DecRef` a clone's empty mount key?
- Anchors: `pkg/sentry/vfs/propagation.go` `abortUncommitedMount`; `pkg/sentry/vfs/mount.go` `cloneMountTree`, `BindAt`; `pkg/sentry/fsimpl/overlay/overlay.go` `GetFilesystem`; `pkg/sentry/fsimpl/cgroupfs/cgroupfs.go` `Release`; `pkg/sentry/kernel/cgroup.go` `RemoveCgroup`.

## Gofer rootfs setup

These steps are part of gVisor's security setup. First bind
`spec.Root.Path`, then apply `RootfsPropagation`, then create bind mounts.
Setup must not write into the image or into OCI bind sources.
- Ask: did the order of mount, propagation, hook, and `pivot_root` change? Do the EROFS and read-only-root cases still work?
- Ask: does setup create a placeholder or symlink in a bind source or the image? Is a device selected by its number, not by its guest path? Do the bind and its check resolve the destination the same way?
- Anchors: `runsc/cmd/sandboxsetup/gofer_mount.go` `SetupRootFS`, `SetupDev`, `ShouldExposeNvidiaDevice`; `runsc/specutils/fs.go` `PropOptionsToFlags`.

## Page accounting and per-mount state

(Adds to probes.md, "Resource accounting and limits" and "Hot-path side effects".) Charge
pages before you insert segments. Build per-mount and per-FD trees lazily.
- Ask: on failure or a duplicate entry, are pages released exactly once? Can lookup or readdir grow a cache without a limit (negative dentries, merged dirents)? Does a directory listing pin one inode per entry until the namespace dies?
- Ask: does the change allocate per sysfs mount, per open FD, or per `stat` for state that most workloads never read (use `lazyDir`)? Does `IterDirents`, which requests only `STATX_INO`, now compute owners? Does readdir now look up each entry? Measure a merged directory after a copy-up of the parent.
- Anchors: `pkg/sentry/fsimpl/tmpfs/filesystem.go` `accountPages`; `pkg/sentry/fsimpl/gofer/directory.go` `cacheNegativeLookupLocked`; `pkg/sentry/fsimpl/sys/sys.go` `lazyDir`; `pkg/sentry/fsimpl/kernfs/fd_impl_util.go` `IterDirents`.

## Zero-length and partial transfers

A zero-byte write returns 0, even to a full queue. A transfer that copies n
bytes and then faults returns n. `Translate` returns an error whenever it
can't cover the whole required range. An io_uring completion never carries an
`ERESTART*` errno.
- Ask: in a new Read, Write, Translate, or splice path, is `ErrWouldBlock` returned only when the request was non-empty and nothing moved? After a fault at byte n, does the call return n and advance the offset by n? Does splice consume exactly what it peeked?
- Ask: does a new failure (an alignment rule, a blocking wait) reach internal callers that pass their own buffers or context? Splice and sendfile pass the pipe's buffer, copy-up reads the lower file, and AIO runs on `Task.AsyncContext()`, where `t.Block` panics. A flag such as `O_DIRECT` must never fail I/O that works without it.
- Anchors: `pkg/sentry/fsimpl/devpts/line_discipline.go` `inputQueueWrite`; `pkg/sentry/memmap/memmap.go` `CheckTranslateResult`; `pkg/sentry/kernel/pipe/pipe.go` `consumeLocked`; `pkg/sentry/fsimpl/iouringfs/iouringfs.go`; `pkg/sentry/kernel/task_context.go` `AsyncContext`; `pkg/sentry/fsimpl/fuse/connection.go` `blockingTask`.

## Directory offsets that getdents resumes from

When the buffer fills, `IterDirents` saves an offset, and the next call
resumes from it. The offset must name a stable position (a PID, not an entry
count), and an offset past the end must return no entries.
- Ask: if entries are added or removed between two calls, does the next call repeat or skip stable entries? Does an offset beyond the last entry slice out of range? Can an entry that disappears mid-listing be printed with ID 0?
- Anchors: `pkg/sentry/fsimpl/proc/tasks.go` `IterDirents`; `pkg/sentry/fsimpl/devpts/devpts.go` `IterDirents`.

## cgroup counters aggregated over the tree

A cgroup's populated state, freeze credits, and pids and cpu usage depend on
its own tasks and on its descendants. A walk up the tree must run only when
the aggregate changes, and a newly enabled controller starts from its
existing tasks.
- Ask: when a mid-level cgroup's own count drains while a child stays populated, does an ancestor's counter still change? Is a controller enabled in `subtree_control` charged for the tasks already present? Does disabling a controller fold its usage into the parent?
- Anchors: `pkg/sentry/fsimpl/cgroup2fs/cgroup.go` `updatePopulated`, `propagateHasCreditsLocked`, `rebuildCtrlsLocked`.

## Test validity

- Backing fs already fails: tmpfs returns `EOPNOTSUPP` for some xattrs, so the test runs no gVisor code.
- Overlay on native: renaming a lower hard link can return `ESTALE`; Linux `index=on` changes hard-link results.
- Save variants (`probes/syscall-tests.md`, "Save/restore variants"): a loop of expected errors restores thousands of times. Scope `DisableSave`. Lockdep order doesn't survive a restore.
- Identity across checkpoints: path-based stats lose the dentry before the save. Hold FDs open.
- Cache paths: enumerate through the FD that stays open, and use exclusive access; shared mounts skip the cache.
- Still passes with the fix reverted: the default `Ioctl` already returns `ENOTTY`, lisafs recovers a handler panic as `EREMOTEIO`, or no test reaches the changed filesystem. Check that each new assertion fails without the fix.
- Mount namespaces: keep the thread locked after `unshare`, and make the tree rslave before binding.
- Race fixes: show that the base fails, and count how often the fixed run reaches the window. A run that never reaches it proves nothing.

## Environment matrix

- Gofer path: directfs vs lisafs (`_systrap_directfs` vs `_shared`), and the per-mount opt-out.
- Caching: exclusive vs shared interop; `--dcache` 0, small, and above 1000.
- Overlay: `--overlay2=all:memory|self`, stacked overlays, gofer upper, lower-only, FUSE lower.
- Network stack for `/proc/sys/net`: netstack vs hostinet, which enforces nothing in the Sentry. `--landlock=enabled` for Landlock paths.
- Which filesystem serves the path: with the default overlay the rootfs has a tmpfs upper, so a rootfs test shows tmpfs behavior, not gofer behavior. Rerun without the overlay before you report a gofer difference.
- Handles: `disable_file_handle_sharing` (NFS, FUSE); mountinfo escapes (`\040`) in paths.
- Native kernels: unbindable lost on unshare (6.17+), `linkat(AT_EMPTY_PATH)` before 6.10, no `mount_setattr` before 5.12, read-only `/sys` in the runner; arm64 64 KiB pages (tmpfs `size=` rounds up, erofs block shift caps at 16).

## Design rules

- One gofer server serves all connections; pick each connection's implementation at mount. The lisafs protocol carries filesystem meaning, never one backend's convenience fields.
- Fix a bug in the layer every filesystem shares (`pkg/sentry/syscalls/linux/sys_xattr.go`, VFS), not in one filesystem.
- Don't gate a change on directfs when lisafs takes the same host path; lisafs also donates host FDs. Put a host-side operation behind one small lisafs RPC, not shim options, `runsc` flags, saved fields, or `FilesystemImpl` signature changes.
- `pkg/lisafs` imports no Sentry package, and a filesystem doesn't import `pkg/sentry/syscalls/linux`. Credentials go from the gofer client into each lisafs call.
- No gVisor-only behavior on a standard interface (FUSE ioctl sizing): implement Linux's behavior or the real feature.
- For an NFS or FUSE quirk of shared host handles, use `disable_file_handle_sharing` before per-dentry tracking or a `statfs` per create.
- Simplify locking instead of threading new types through it: collect dentries, hold `renameMu` once for the batch.
- `/proc/sys/net` files read and write through `inet.Stack` getters and setters. Don't check for netstack by type or cache the value in the file.
- Document the reference model, lock order, and preconditions.
