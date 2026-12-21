# gVisor probes: filesystem

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").

| Section | Lenses |
|---|---|
| lisafs wire compatibility | correctness, catch-all, design |
| Seccomp rules that depend on the mount mode | correctness, catch-all, security, hardening |
| Dentry caches, revalidation, and the rename lock | correctness, catch-all, concurrency, performance, security |
| Inode identity and state shared by aliases | correctness, catch-all |
| Filesystem save/restore | correctness, catch-all |
| Linux-visible results: errno order and metadata | correctness, catch-all |
| Overlay markers and multi-step upper changes | correctness, catch-all |
| Credentials and authority at the point of use | correctness, catch-all, security |
| Sysctl and control-file I/O | correctness, catch-all, security |
| Per-namespace proc files | correctness, catch-all, security |
| splice holds `pipe.mu` across the source read | correctness, catch-all, concurrency |
| Open, close, and inotify events | correctness, catch-all, concurrency |
| Host mappings and per-open handles | correctness, catch-all, performance |
| Mount authority and mount targets | correctness, catch-all, security |
| Gofer rootfs setup | correctness, catch-all, security |
| Page accounting and per-mount state | correctness, catch-all, performance |
| Test validity | catch-all, tests |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## lisafs wire compatibility

An old Sentry can talk to a new gofer (a subcontainer started by a newer
`runsc`). An existing lisafs message must never change; new behavior needs a
new message ID that the client checks.
- Ask: does the diff change a `*Req` or `*Resp` struct that already exists? Report it as a rule finding.
- Ask: does the client of a new RPC call `Client.IsSupported` and fall back? Does it reject a returned count larger than the request?
- Anchors: `pkg/lisafs/client.go` `IsSupported`, `SndRcvMessage`, `SupportedMs`; `pkg/lisafs/client_file.go`; `pkg/lisafs/handlers.go`.
- Seen in: #7896, #11291, #12977, #18519

## Seccomp rules that depend on the mount mode

(Adds to probes.md, "Sentry-to-host boundary".) The Sentry's host-FS syscalls
are added only when directfs is on. The gofer's allowlist shrinks when every
mount uses directfs (it then requires `O_NOFOLLOW` on `openat`). A new host
syscall on a path that runs in another mode kills the sandbox with `SIGSYS`.
An `err != nil` check can't catch that.
- Ask: in which modes does the new syscall run? Check `--directfs=false`, a per-mount lisafs opt-out, imported stdio or PTY, `exec --exec-fd`, and a bind mount whose root is a FIFO or device.
- Ask: is the rule restricted by argument (non-negative FD, empty path, `AT_EMPTY_PATH`), so that it can't walk host paths? Can an optional feature probe be killed by an inherited allowlist instead of failing?
- Ask: does a new host operation resolve a path or follow a final symlink where it could act on the FD (reopen through `procSelfFD`, open with `hostOpenFlags`)?
- Anchors: `pkg/sentry/fsimpl/gofer/directfs_inode.go` `procSelfFD`, `hostOpenFlags`; `runsc/boot/filter/config/config_main.go` `hostFilesystemFilters`; `runsc/gofer/fs/filter/config/config.go` `HostFSAccess`; `runsc/cmd/gofer.go` `hostFSAccess`; `pkg/fsutil/fsutil_unsafe.go`.
- Seen in: #13684, #13099, #14035, #18234

## Dentry caches, revalidation, and the rename lock

(Adds to probes.md, "Lifetimes and references" and "Locks, blocking, and wakeups".)
A child dentry holds a reference on its parent; a parent holds none on its
children. Each `IncRef` must check caching again. Gofer `renameMu` (write)
and a parent's `dirMu` block every lookup on the mount, so host I/O must not
run under them.
- Ask: can two goroutines whose `DecRef` overflows the cache pick the same victim? Is a lock dropped between "remove from cache" and "destroy"?
- Ask: does eviction, writeback, host close, or copy-up data transfer now run under `renameMu` or `dirMu`? What is the latency of the lookup that triggers eviction of N victims?
- Ask: does a batch drop a victim's `inodeByKey` entry before its turn, so a reopen creates a second inode with stale data?
- Ask (shared interop): revalidation follows only the accessed path, and `renameMu` doesn't exclude host writers. If the host replaces the entry between the walk and a mutating RPC by name (unlink, setstat, cleanup), what is destroyed? Act on a pinned FD or fail closed.
- Anchors: `pkg/sentry/fsimpl/gofer/revalidate.go`; `pkg/sentry/fsimpl/gofer/gofer.go` `checkCachingLocked`, `evictCachedDentryLocked`, `destroyLocked`, `renameMu`, `syncCachedFile`; `pkg/sentry/fsimpl/gofer/filesystem.go` `renameMuRUnlockAndCheckCaching`, `dentrySlicePool`.
- Seen in: #13199, #17406, #18595, #18289, #18733

## Inode identity and state shared by aliases

The inode owns `st_ino`, nlink, timestamps, `vfs.Watches`, file locks, a
FIFO's pipe, and Landlock rules. Every name of one inode (hard links, two
bind paths to one host file) must share them. Once copy-up or a replacement
breaks the link, the identities must differ.
- Ask: create links A and B, attach state through A (watch, flock, FIFO reader), use B. Do `stat`, `flock`, the pipe, and nlink agree? After copy-up of A? After A is unlinked or evicted?
- Ask: does a gofer creation race with a lookup through another path and install a second inode? Does ownership of host FDs move when the owning dentry is evicted?
- Ask: are overlay `dirInoCache` keys computed the same way at lookup and at restore? Is `stat.Mask` checked before a field is used? FUSE leaves `Ino` zero without `STATX_INO`.
- Anchors: `pkg/sentry/fsimpl/gofer/gofer.go` `inodeByKey`, `(*dentry).Watches`; `pkg/sentry/fsimpl/overlay/overlay.go` `newDirIno`, `dirInoCache`; `pkg/sentry/fsimpl/overlay/filesystem.go` `lookupLocked`; `pkg/sentry/vfs/inotify.go` `HandleDeletion`.
- Seen in: #16024, #17117, #18180, #17995, #18733

## Filesystem save/restore

(Adds to probes.md, "Save/restore".) Gofer `PrepareSave` evicts cached dentries
and captures deleted-but-open files. `PrepareSave` runs filesystems in no
particular order; only the Landlock detach runs stacked filesystems first
(descending `LandlockStackDepth`). `CompleteRestore` runs filesystems in
ascending `filesystemStackDepth` (0 when `StackDepth` is missing, as for
gofer), so layers restore before an overlay on them. A checkpoint that reports success must
restore.
- Ask: does save accept state that restore will reject (an ACL, a missing path for a pinned device)? Reject it at save time instead.
- Ask: can a restore hook wait on guest-served I/O? A FUSE daemon is paused until `Kernel.LoadFrom` returns. Use cached metadata (`AT_STATX_DONT_SYNC`) and the mount's own credentials.
- Ask: is a `state:"nosave"` cache rebuilt? Does `nosave` plus an `afterLoad` scan cost O(n) at restore where saving the field is cheaper?
- Ask: on restore onto another image or host, are values derived from the backing recomputed (erofs `shouldUseReadForIO`, device minors), or is the restore rejected? Does code compare against a package global that is not rebound?
- Anchors: `pkg/sentry/vfs/save_restore.go` `filesystemStackDepth`, `PrepareSave`, `CompleteRestore`; `pkg/sentry/fsimpl/overlay/overlay.go` `computeStackDepth`; `pkg/sentry/fsimpl/gofer/save_restore.go` `PrepareSave`, `prepareSaveDeletedRegularFile`; `pkg/sentry/fsimpl/erofs/erofs.go` `shouldUseReadForIO`.
- Seen in: #16425, #17975, #18151, #18289, #18565

## Linux-visible results: errno order and metadata

Linux checks path errors in a fixed order: with a trailing slash, `ENOENT`
before `ENOTDIR`; rename across mounts gives `EXDEV` first; within one
mount, renaming or removing a mountpoint gives `EBUSY` before `ENOTEMPTY`.
Each operation also has fixed metadata effects: ctime on link, unlink,
rename, and `chown(-1, -1)` (by path and by FD); atime on reads; SUID/SGID
cleared on write; no size or offset change for an empty write.
- Ask: where does a new early check sit relative to the lookup and `PrepareRenameDentry`? Try the target missing, a directory, a mountpoint, and non-empty.
- Ask: which timestamps, mode bits, and size does the new path change? Does a write that returns n == 0 still extend the size? Does a partial write skip SUID clearing (adds to probes.md, "Validate, then commit")?
- Ask: does an internal copy (copy-up) apply guest-write side effects (mtime, SUID clear) or drop the caller's `RLIMIT_FSIZE`?
- Anchors: `pkg/sentry/vfs/dentry.go` `PrepareRenameDentry`; `pkg/sentry/fsimpl/overlay/filesystem.go` `UnlinkAt`; `pkg/sentry/fsimpl/kernfs/inode_impl_util.go` `TouchAtime`; `pkg/sentry/fsimpl/gofer/regular_file.go` (`ClearSUIDAndSGID`).
- Seen in: #15305, #14073, #17896, #18576, #18752

## Overlay markers and multi-step upper changes

The mount-time xattr probe must keep an existing opaque marker. Only
must-copy xattrs stop a copy-up. Once an upper rename or unlink has
committed, a later failed step can't be undone.
- Ask: can a step fail after the upper change committed? Prefer one atomic primitive (`RENAME_WHITEOUT`, `RENAME_EXCHANGE`).
- Ask: does one inode's permission error turn on `noxattr` for the whole mount? Does a failed copy-up leave partial pages charged to the upper?
- Anchors: `pkg/sentry/fsimpl/overlay/overlay.go` `noxattr`, `xattrOpaque`; `pkg/sentry/fsimpl/overlay/copy_up.go` `mustCopyXattr`, `copyUpDescendantsLocked`.
- Seen in: #14073, #12797, #16478, #16701

## Credentials and authority at the point of use

An application can change its UID, so credentials go into each RPC, never
into connection state. Linux checks sysctl permission again on every write,
against the namespace bound to the file. kernfs DAC lets `CAP_DAC_OVERRIDE`
through, which Linux sysctls do not.
- Ask: for a new writable `/proc/sys`, cgroupfs, or net-policy file: is the writer's current authority (global euid 0, or the capability in the target namespace's owning user namespace) checked in `Write`, not only at open? Try an FD opened as root and written after `setuid`, a passed FD, and a non-root opener with only `CAP_DAC_OVERRIDE`.
- Ask: does an AIO write (`io_submit`) use the submitter's credentials? `Task.QueueAIO` gives the callback a live task context.
- Ask: does `fsconfig(FSCONFIG_CMD_CREATE)` check the current caller, not the credentials saved at `fsopen`? Does a ptrace-style check use fsuid and effective capabilities where Linux does?
- Anchors: `pkg/sentry/fsimpl/kernfs/inode_impl_util.go` `InodeAttrs.CheckPermissions`; `pkg/sentry/vfs/permissions.go` `GenericCheckPermissions`; `pkg/sentry/kernel/aio.go` `QueueAIO`; `pkg/sentry/fsimpl/fsconfigfd/fsconfigfd.go` `DoCmdCreate`; `pkg/sentry/kernel/context.go` `ContextCanTrace`.
- Seen in: #18466, #18512, #18535, #18636, #17173

## Sysctl and control-file I/O

Sysctl I/O differs from a regular file. Linux returns `ENOMEM` for an
oversized count before touching user memory. A copy fault returns `EFAULT`
and consumes nothing. A zero-byte write is a no-op. Numbers parse with C
prefixes. `RLIMIT_FSIZE` doesn't apply, but `DynamicBytesFD` writes go
through `CheckLimit`.
- Ask: try a 64 MiB write, a write with an unreadable last byte, an empty write, `0x200` and `01000`, a two-byte `RLIMIT_FSIZE`, and a splice into a 64 KiB pipe. Does a short write install a truncated value?
- Ask: does a one-byte read format and keep the whole value per FD? Does `fdinfo` seek the FD?
- Anchors: `pkg/sentry/fsimpl/kernfs/dynamic_bytes_file.go` `DynamicBytesFD`; `pkg/sentry/vfs/file_description_impl_util.go` `CheckLimit`; `pkg/sentry/fsimpl/proc/tasks_sys.go`.
- Seen in: #18470, #18506, #18577, #18536, #18561

## Per-namespace proc files

A file under `/proc/sys/net` or `/proc/sys/kernel` describes the namespace
it was resolved in. Through a bind mount it keeps describing its source.
kernfs revalidation treats an invalid child as removed and calls
`InvalidateDentry`, which can detach a mount.
- Ask: does the file read `k.RootNetworkNamespace()` where it needs the namespace of the lookup? A `--network=host` sandbox can have netstack child namespaces.
- Ask: with namespace A's file bind-mounted and the caller in B, which namespace does a write change? Can a lookup from B unmount a bind mount over A's file?
- Ask: do the cache key and the inode come from one namespace reference? An async walk (`runsc debug --drain-dcache`) can race a namespace switch.
- Anchors: `pkg/sentry/fsimpl/proc/tasks_sys.go` (`RootNetworkNamespace`); `pkg/sentry/fsimpl/kernfs/filesystem.go` `revalidateChildLocked`.
- Seen in: #17051, #18479, #18555, #18506

## splice holds `pipe.mu` across the source read

`VFSPipeFD.SpliceFromNonPipe` holds `pipe.mu` while it calls the source's
read. The source must not block there, and must not consume data before the
pipe accepts it.
- Ask: with a full pipe and `SPLICE_F_NONBLOCK`, does the new read return `EAGAIN` without waiting (VMIN, a rate limit, a daemon reply) and without consuming input (a log cursor, a buffered value)? With the read end closed, `EPIPE`?
- Ask: does an EOF fast path return before `CopyOutFrom` checks the pipe?
- Anchors: `pkg/sentry/kernel/pipe/vfs.go` `SpliceFromNonPipe`.
- Seen in: #18433, #18476, #18598, #18566

## Open, close, and inotify events

`IN_CREATE` fires only after the open succeeds. `FileDescription.DecRef`
sends `IN_CLOSE_*`, and a pipe end's release broadcasts `POLLHUP`. A final
`DecRef` can run teardown inside the caller's locks.
- Ask: on an error path after the FD was built (`EMFILE`, an interrupted FIFO open), does releasing it send a close event or a hangup for an open that never completed?
- Ask: is `HandleDeletion` reachable twice?
- Ask: can the last reference drop inside a copy or under a filesystem lock (`Inotify.evMu`, the kernfs lock that `deferDecRefVD` exists for)?
- Anchors: `pkg/sentry/vfs/file_description.go` `DecRef`; `pkg/sentry/vfs/inotify.go` `HandleDeletion`; `pkg/sentry/fsimpl/kernfs/filesystem.go` `deferDecRefVD`.
- Seen in: #12854, #16024, #18155, #18180, #17911

## Host mappings and per-open handles

`dentry.Translate` returns the host mapping when `mmapFD >= 0` and
`forcePageCache` is off. Then `MAP_SHARED` stores never reach Sentry dirty
tracking, writeback accounting, or io limits. `disable_file_handle_sharing`
(set by runsc for NFS and FUSE binds) gives each open its own handle.
- Ask: does the feature's claim hold for a shared mapping of a gofer file with a host FD? With per-open handles? With read and write handles split?
- Ask: on a handle upgrade (`ensureSharedHandle`), is the old handle's close error or mapping kept consistent with the new FD?
- Anchors: `pkg/sentry/fsimpl/gofer/regular_file.go` `Translate` (`mmapFD`, `forcePageCache`); `pkg/sentry/fsimpl/gofer/gofer.go` `ensureSharedHandle`, `disable_file_handle_sharing`.
- Seen in: #18491, #18564, #18381, #18534, #17839

## Mount authority and mount targets

A propagation change needs the root of a mount (`vd.dentry == vd.mount.root`)
and `CAP_SYS_ADMIN` in that mount namespace's owner. A remount wakes only the
target's namespace. Removing a mountpoint dentry must return `EBUSY`.
- Ask: reached through an `O_PATH` procfd or a bind alias, which mount does the operation change?
- Ask: can unlink, revalidation, or invalidation detach a mount installed by someone else? Use `PrepareDeleteDentry`.
- Ask: does a cross-parent directory rename check write permission on the moved directory (`..` changes), as tmpfs `RenameAt` does?
- Anchors: `pkg/sentry/vfs/propagation.go` `SetMountPropagationAt`; `pkg/sentry/vfs/mount.go` (`ns.notify`); `pkg/sentry/vfs/dentry.go` `PrepareDeleteDentry`; `pkg/sentry/fsimpl/tmpfs/filesystem.go` `RenameAt`.
- Seen in: #18046, #18155, #18474, #18576

## Gofer rootfs setup

These steps are part of gVisor's security setup. First bind
`spec.Root.Path`, then apply `RootfsPropagation`, then create bind mounts.
Setup must not write into the image or into OCI bind sources.
- Ask: did the order of mount, propagation, hook, and `pivot_root` change? Do the EROFS and read-only-root cases still work?
- Ask: does setup create a placeholder or symlink in a bind source or the image? Is a device selected by its number, not by its guest path? Do the bind and its check resolve the destination the same way?
- Anchors: `runsc/cmd/sandboxsetup/gofer_mount.go` `SetupRootFS`, `SetupDev`, `ShouldExposeNvidiaDevice`; `runsc/specutils/fs.go` `PropOptionsToFlags`.
- Seen in: #13034, #13530, #18088, #17261

## Page accounting and per-mount state

(Adds to probes.md, "Resource accounting and limits" and "Hot-path side effects".) Charge
pages before you insert segments. Build per-mount and per-FD trees lazily.
- Ask: on failure or a duplicate entry, are pages released exactly once? Can lookup or readdir grow a cache without a limit (negative dentries, merged dirents)? Does a directory listing pin one inode per entry until the namespace dies?
- Ask: does the change allocate per sysfs mount, per open FD, or per `stat` for state that most workloads never read (use `lazyDir`)? Does `IterDirents`, which requests only `STATX_INO`, now compute owners?
- Anchors: `pkg/sentry/fsimpl/tmpfs/fscheckpoint.go` `accountPages`; `pkg/sentry/fsimpl/gofer/directory.go` `cacheNegativeLookupLocked`; `pkg/sentry/fsimpl/sys/sys.go` `lazyDir`; `pkg/sentry/fsimpl/kernfs/fd_impl_util.go` `IterDirents`.
- Seen in: #14222, #9308, #18472, #17863, #18479

## Test validity

- Backing fs already fails: tmpfs returns `EOPNOTSUPP` for some xattrs, so the test runs no gVisor code. (#13262)
- Overlay on native: renaming a lower hard link can return `ESTALE`; Linux `index=on` changes hard-link results. (#15751, #18180)
- Save variants (`probes/syscall-tests.md`, "Save/restore variants"): a loop of expected errors restores thousands of times. Scope `DisableSave`. Lockdep order doesn't survive a restore. (#18272, #18126)
- Identity across checkpoints: path-based stats lose the dentry before the save. Hold FDs open. (#17117)
- Cache paths: enumerate through the FD that stays open, and use exclusive access; shared mounts skip the cache. (#16700, #18151)
- Mount namespaces: keep the thread locked after `unshare`, and make the tree rslave before binding. (#18088)

## Environment matrix

- Gofer path: directfs vs lisafs (`_systrap_directfs` vs `_shared`), and the per-mount opt-out.
- Caching: exclusive vs shared interop; `--dcache` 0, small, and above 1000.
- Overlay: `--overlay2=all:memory|self`, stacked overlays, gofer upper, lower-only, FUSE lower.
- Handles: `disable_file_handle_sharing` (NFS, FUSE); mountinfo escapes (`\040`) in paths.
- Native kernels: unbindable lost on unshare (6.17+), `linkat(AT_EMPTY_PATH)` before 6.10, no `mount_setattr` before 5.12, read-only `/sys` in the runner; arm64 64 KiB pages (tmpfs `size=` rounds up, erofs block shift caps at 16).

## Design rules

- One gofer server serves all connections; pick each connection's implementation at mount. The lisafs protocol carries filesystem meaning, never one backend's convenience fields. (#12950, #12977)
- Fix a bug in the layer every filesystem shares (`pkg/sentry/syscalls/linux/sys_xattr.go`, VFS), not in one filesystem. (#18444, #15773)
- Don't gate a change on directfs when lisafs takes the same host path; lisafs also donates host FDs. (#18757, #17974)
- Simplify locking instead of threading new types through it: collect dentries, hold `renameMu` once for the batch. (#17406)
- Size concurrency for blocking host calls with a constant, not `GOMAXPROCS`. (#18757)
- Restore cost counts: saving a field can be cheaper than `state:"nosave"` plus an O(n) rebuild. (#17975)
- Document the reference model, lock order, and preconditions. (#9308, #13199)
