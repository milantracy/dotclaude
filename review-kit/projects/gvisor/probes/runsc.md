# gVisor probes: runsc

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").

| Section | Lenses |
|---|---|
| Saved state and which config applies | correctness, catch-all |
| Cgroups that runsc does not own | correctness, catch-all, concurrency, security |
| What runs inside the sandbox cgroup | correctness, catch-all, security |
| Device grants match their consumers | correctness, catch-all, security |
| Mount configuration sources | correctness, catch-all, design |
| Restore lifecycle states | correctness, catch-all, concurrency |
| Partial setup seen by sandbox handlers | correctness, catch-all, concurrency |
| Restore must not widen security state | correctness, catch-all, security |
| Which process owns the logic | correctness, catch-all, design |
| Seccomp filters and host-FS levels | correctness, catch-all, security, performance |
| Authority and FDs handed to the sandbox | correctness, catch-all, security, hardening |
| Host paths from callers | correctness, catch-all, security |
| Startup control flow and deps | correctness, catch-all, design |
| Test validity | catch-all, tests |
| Checks and CI steps that cannot fail | catch-all, tests |
| Internal build compatibility | design, catch-all |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## Saved state and which config applies

(Adds to probes.md, "`runsc` lifecycle and persisted state".)
The next `runsc update` fills omitted fields from the spec that
`Container.Update` saved, so saved values must match what is enforced. A
policy decided at create (`Sandbox.DeviceCgroup`) wins over later commands' flags.
- Ask: update only memory, PIDs, or `Unified["cpu.max"]`, then update again.
  Is the first undone? Can `cgroupV1.Update` skip a controller and still save it?
- Ask: does `start`, `restore`, or a subcontainer read its own flag where saved
  state applies, or accept a conflict create rejects? Does a saved field's
  zero value suit old state files? Is explicit zero distinct from unset?
- Anchors: `runsc/container/container.go` `Container.Update`, `Container.reloadLocked`;
  `runsc/cgroup/cgroup.go` `cgroupV1.Update`; `runsc/sandbox/sandbox.go`
  `Sandbox.DeviceCgroup`; `runsc/config/flags.go` `Config.IsFlagExplicitlySet`

## Cgroups that runsc does not own

A pre-created, pod-parent, or shared cgroup holds others' state. runsc changes
only what it recorded as its own (the `trusted.gvisor.devices` filter).
- Ask: does the diff replace a filter or limit someone else installed? Does a
  crash between record and attach fail closed? Can two sandboxes interleave a
  read-compute-write without a cross-process lock?
- Ask: does limit discovery handle v1 co-mounted controllers, a leaf-only
  mount, and a mount root that does not contain runsc's cgroup (`../x`)?
  Does guest memory and CPU sizing keep a tighter parent bound?
- Ask: when a cgroup write or the xattr write fails partway, which limit or
  BPF filter stays in effect? Is the app left uncapped, or the old filter
  left without its record? A crash between the attach and the final xattr
  write fails closed; don't report it. Does `setupCgroupForSubcontainer`
  honor `--ignore-cgroups`?
- Anchors: `runsc/cgroup/devices.go` `devicesXattr`, `cgroupV2.AllowDevices`;
  `runsc/cgroup/cgroup.go` `cgroupV1.MemoryLimit`; `runsc/cgroup/cgroup_v2.go`
  `cgroupV2.MemoryLimit`; `runsc/sandbox/sandbox.go` `calculateCPUNum`;
  `runsc/container/container.go` `Container.setupCgroupForSubcontainer`

## What runs inside the sandbox cgroup

Sandbox and gofer processes spawn in `cgroup.RunInCgroup`. With systemd or v1,
runsc itself joins, and its later device opens are filtered.
- Ask: does a spawn or helper (subcontainer gofer) now run outside
  `RunInCgroup`, escaping the `pids` limit and CPU charge? The FD parking
  sidecar (`Sandbox.startFDParking`) runs outside on purpose; don't report it.
- Ask: does runsc open a device after the join (NVIDIA version lookup)? A
  device-backed `--log` path is the operator's choice; don't report it. Does
  setup that adds majors (module load) run before rules are collected? Is a
  shared filter extended before the new sandbox's first process runs? Does
  `--ignore-cgroups` skip a needed warning?
- Anchors: `runsc/cgroup/cgroup.go` `RunInCgroup`; `runsc/container/container.go`
  `nvProxyPreGoferHostSetup`, `setupCgroupForSubcontainer`; `runsc/donation/donation.go`;
  `runsc/sandbox/fdparking.go` `Sandbox.startFDParking`

## Device grants match their consumers

Device cgroup rules, dev gofer creation, and gofer mounts must use the
predicate of the code that opens the node (`SetupDev`, proxy registration).
An unused grant widens host access; a missing one gives `EPERM`.
- Ask: who opens each newly granted node, under `--no-root-container`, hooks,
  passthrough, and privileged Docker? Is it matched by type, major and minor
  (OCI device type `u` means the same as `c`, so match both), not a name or minor range (Intel render nodes are `226:128`)?
  Does one cgroup v2 rule cover the whole access of each open (`O_RDWR`
  needs one `rw` rule, not `r` plus `w`)?
- For device policy the spec is trusted: runsc creates the node the spec
  names. Passthrough allows only the devices in `linux.devices`, never a
  wildcard. When the filter can't be installed, the default is to fail.
- Ask: does runsc repeat a host probe the gofer also runs, so a driver rebind
  between them splits the decision? Does the gofer open existing destination
  nodes (`O_CREAT`) when it sets up mountpoints?
- Anchors: `runsc/container/devices.go` `sandboxDeviceRules`,
  `specDeviceFilter.needsHostAccess`; `runsc/container/container.go` `shouldCreateDeviceGofer`;
  `runsc/cmd/sandboxsetup/gofer_mount.go` `SetupDev`, `ShouldExposeDevice`,
  `safeSetupAndMoveMount`; `runsc/boot/vfs.go` `createDeviceFile`

## Mount configuration sources

Each mount takes its config from one source (hint, rootfs annotation, or
`--overlay2`). Only lisafs and EROFS mounts in `c.GoferMountConfs` have an FD.
- Ask: does a new `--overlay2` option leak into hinted mounts? Can the FD index
  drift from the conf index (`/proc` has no conf; rootfs is separate)?
- Ask: with an EROFS or read-only rootfs, can the Sentry still create
  mountpoints? Synthetic mountpoint directories (`ForSyntheticMountpoint`)
  do this; an overlay only to hold mount points is not needed. Does `mountTmp` cover explicit OCI mounts below it?
- Anchors: `runsc/specutils/gofer_conf.go` `GoferMountConf`; `runsc/specutils/specutils.go`
  `HasMountConfig`; `runsc/boot/sentryapi/mount_hints.go` `PodMountHints.FindMount`;
  `runsc/container/container.go` `createGoferFilestores`; `runsc/boot/vfs.go` `mountTmp`

## Restore lifecycle states

(Adds to probes.md, "Save/restore".)
`StartSubcontainer` turns `restoringUnstarted` into a restore; the kernel starts
at the last one. Restore replaces `l.k` before it takes `l.mu` (`mu` doesn't
guard `Loader.k`). It takes `l.mu` before it installs the seccomp filters,
and holds it across `Kernel.LoadFrom`.
- Ask: in each new state or failure, what do `containerRuntimeState`,
  `waitContainer`, checkpoint, signal forwarding, and `Destroy` return? Does
  `Container.startImpl` then save `Created` for a failed start?
- Ask: is a failure published (`WaitRestore` woken) before blocking teardown?
  Does only the first failure mark containers? Is the wait status packed
  (raw `1` is SIGHUP; use `linux.WaitStatusExit`)?
- Post-resume work is asynchronous by design, with an RPC to wait for it.
  Overlapping saves are serialized, not rejected: `saveWithOpts` holds
  `Loader.saveMu`, and each save waits for the previous resume to finish
  (`waitResumeForSave`). A checkpoint before a restore starts (state
  `created` or `restoringUnstarted`) is rejected (`waitRestoreIfInProgress`).
- Ask: is a new `Sandbox.RestoreSubcontainer` argument also set in
  `Sandbox.StartSubcontainer`? In a pod restore, subcontainers arrive there.
- Ask: can a waiter get the result of an operation that started after it?
  Does resume need `l.mu` while `destroySubcontainer` holds it across `WaitExited`?
- Anchors: `runsc/boot/controller.go` `containerManager.StartSubcontainer`;
  `runsc/boot/loader.go` `restoringUnstarted`, `restoreFailed`, `failedToStart`,
  `Loader.containerRuntimeState`, `Loader.waitContainer`; `runsc/boot/restore.go` `restorer.restore`

## Partial setup seen by sandbox handlers

(Adds to probes.md, "Publish when complete, unwind on failure".)
A panic in a `containerManager` handler kills every container in the
sandbox. Process entries, `pidnsPath`, a `RestoreReply`, and `l.k` swapped
by restore are read by other handlers, so they must be valid on every error return.
- Ask: for each error return in `startSubcontainer`, `createContainerProcess`,
  or `RestoreSubcontainer`, what do `Destroy`, `Wait`, `Signal`, and
  `onRestoreFailed` read? Can any of it be nil, or a namespace joined
  without a reference?
- Ask: on failure, are goroutines blocked on `startChan` or `restoreDone`
  released?
- Anchors: `runsc/boot/loader.go` `Loader.startSubcontainer`,
  `Loader.createContainerProcess`, `pidnsPath`, `restoreDone`;
  `runsc/boot/controller.go` `containerManager.RestoreSubcontainer`,
  `containerManager.onRestoreFailed`, `startChan`

## Restore must not widen security state

A checkpoint restores Task state as saved (`Task.seccomp`, ptrace policy,
nvproxy caps, TPU VFIO groups).
- Ask: can a restore-spec annotation skip `Seccomp` or capability validation
  without an administrator opt-in?
- Ask: when the restore command omits a flag, does the checkpoint's stricter
  value survive? Are saved device assignments checked per container against
  the destination gofer, before image reads start?
- Ask: does the spec check ignore rlimit order and a tmpfs `size=` that
  differs per node? Are each container's pidns and cgroupns paths
  restored? Does a corrupt checkpoint fail, not fall back to a weaker setting?
- Anchors: `runsc/specutils/restore.go` `validateSpecs`,
  `validateSpecForContainer`, `validateMounts`, `extractAnnotationsToValidate`;
  `pkg/sentry/kernel/task.go` `Task.seccomp`; `runsc/boot/restore.go`

## Which process owns the logic

The gofer owns the filesystem; the Sentry owns restore. A subcontainer's gofer
starts at `runsc start`. One shim can serve several containers (task v3).
- Ask: does the diff assume a subcontainer's gofer exists at create (hooks)?
  Does sandbox-wide behavior land in the shim or CLI instead of the Sentry?
- Ask: is per-container shim state (extension, log writer, cgroup entry) kept
  per container and released on delete, distinct from pod-shared sandbox
  resources? For shared resources (for example, `oom_v2.go` watching the
  shared `c.SandboxPid()` cgroup), cumulative counters need a baseline on
  `add` and long-lived watch goroutines must ignore late events after
  container delete or ID reuse. Is a root container routed by task ID, and an
  annotated sandbox ID validated before socket derivation?
- Ask: is per-container shim state keyed by something that is never reused
  (not an eventfd number)? Can one container's failure (publish error, nil
  IO, empty ID) panic the shim, or block others with I/O under `epoller.mu`
  or the service lock?
- Anchors: `runsc/container/container.go` `Container.createGoferProcess`;
  `pkg/shim/v1/manager.go` `resolveGrouping`; `pkg/shim/v1/extension/extension.go`
  `NewExtension`; `pkg/shim/v1/runsc/oom_v2.go` `watcherV2`; `pkg/shim/v1/runsc/epoll.go`
  `epoller.add`, `epoller.process`; `pkg/shim/v1/runsc/service.go` `runscService.Delete`

## Seccomp filters and host-FS levels

(Adds to probes.md, "Sentry-to-host boundary".)
The host-FS level (`HostFSNone` < `HostFSReadOnly` <
`HostFSReadWriteExistingFiles` < `HostFSReadWrite`) must follow the mounts that
use directfs at start or restore. A new `Options` field that changes the rule structure must be added to the
hand-written `ConfigKey`; values known only at run time (`ProcSelfFD`,
`ControllerFD`) must not be.
- Ask: does new host I/O in the Sentry (`os.ReadFile` in hostinet) run before
  or after the filters are installed? After, only allowed raw syscalls work.
- Ask: can a layout get a wider level than needed (single-file bind,
  caller-run gofer, render-only dev gofer), or is one that started at base
  rejected (goferless EROFS, `directfs=off`, tmpfs hint)? Is the level checked
  before the gofer FD is handed off? Is a new level ever selected?
- Ask: is a rule argument as narrow as its one caller (`EqualTo(procSelfFD)`),
  and tied to its mode? Can an internal path skip the bound the rule assumes
  (xattr size on copy-up), so the filter kills the Sentry with `SIGSYS`?
- Ask: does `optionsToPrecompile` cover the field or new level now (count
  the generated configs that set it), or double the table for an opt-in?
- Ask: does a per-mount `SuppressDirectFS` widen the gofer's filter again
  (see `mech/runsc.md`, "Contracts")? Before you ask to narrow a rule, check
  that the filter allows no equivalent primitive (path `openat` plus
  `AT_EMPTY_PATH` `statx` equals path `statx`).
- Ask: can OCI profile conversion or the BPF optimizer give any syscall and
  argument a more permissive result than the input (`errnoRet` truncated or
  dropped, an argument index past 5, a rewrite that ignores X or scratch)?
  Is precompiled output deterministic? Filters are built by adding rules to
  a base set, never by removing them.
- Anchors: `runsc/boot/filter/config/config.go` `HostFSAccess`, `Options.ConfigKey`;
  `runsc/boot/filter/config/config_precompiled.go` `optionsToPrecompile`;
  `runsc/boot/loader.go` `containerHostFSAccess`, `checkSubcontainerHostFSAccess`;
  `runsc/specutils/seccomp/seccomp.go` `convertAction`, `withErrnoRet`, `convertRules`;
  `pkg/bpf/optimizer.go` `removeRedundantLoads`, `rewriteAllJumpsToReturn`

## Authority and FDs handed to the sandbox

A donated FD has least authority and one owner.
- Ask: is a donated FD writable when read-only works? With directfs the
  Sentry can reopen any FD it holds in any mode, so read-only needs a
  read-only mount, not `O_RDONLY`. Does runsc write into the
  image-controlled rootfs where a symlink resolves on the host? Does a
  read-only bind mount get a second remount (bind ignores `MS_RDONLY`)?
- Ask: when expanding FD-reopen authority (such as `procSelfFD`) or auditing
  open FDs, did you check implicit FDs opened by the Go runtime or inherited
  environment — not only FDs donated by `runsc`? For example, Go's cgroup-aware
  `GOMAXPROCS` holds the cgroup's `cpu.max` FD open unless `sentryGODEBUG` sets
  `containermaxprocs=0` (and Go reads only the first `GODEBUG` env var). When a
  change adds a new open-FD or mount-flag invariant, should `validateOpenFDs`
  or `TestBootPosture` enforce it so future callers cannot regress it?
- Ask: is `cleanup.Release` called where ownership moves? Does a dup made after
  `SetCloExeOnAllFDs` use `F_DUPFD_CLOEXEC`? Who closes the file a writable
  `container.Load` returns? Are RPC FD payloads consumed in documented order?
- Ask: does a retried `runsc start` donate another FD or fork another helper?
  Can a netns switch strand an OS thread, or exit a child's `Pdeathsig` thread?
- Ask: can a forked helper inherit the RPC socket (opened without
  `SOCK_CLOEXEC`), so RPCs keep working after the sandbox dies? Is data from
  the sandbox (metrics, replies) checked against what runsc registered
  before the workload started? Does a host ID 0 mapping happen only through
  `WithHostRootIDMapping`?
- Anchors: `runsc/specutils/specutils.go` `SafeSetupAndMount`;
  `runsc/container/state_file.go` `Load`; `runsc/boot/fdparking.go`;
  `runsc/specutils/namespace.go` `StartInNS`; `pkg/unet/unet.go`;
  `pkg/prometheus/prometheus_verify.go` `NewVerifier`, `MetaMetricPrefix`;
  `sandboxexec/sandbox/sandbox.go` `WithHostRootIDMapping`;
  `runsc/sandbox/sandbox.go` `sentryGODEBUG`;
  `runsc/cmd/sentry/sentrycmd/boot.go` `validateOpenFDs`

## Host paths from callers

Paths from flags, annotations, and specs go through one validated opener.
Annotations and spec contents can come from the workload (a pod author, an
image), so a defect there is a finding. For an operator flag, report only a
correctness defect (a FIFO that hangs, a truncated file), not hardening.
- Ask: does an open bypass `specutils.OpenAndTruncateRegularFile` or
  `log.OpenFile`? Can a FIFO block it? Is `S_IFREG` checked on the opened FD
  (pidfds have zero type bits, or `S_IFREG` on 6.9)?
- Ask: does a check use a literal or cleaned path (`"/tmp"`, `"/proc"`,
  `filepath.Abs` collapsing `x/..`) while the kernel resolves another object,
  or an earlier volume redirects a later one? Stat-then-open instead of a pin?
- Anchors: `runsc/specutils/regular_file.go` `OpenAndTruncateRegularFile`;
  `runsc/specutils/specutils.go` `pidfdIdentity`; `pkg/log/file.go` `OpenFile`;
  `runsc/boot/vfs.go` `makeMountPoint`; `runsc/cmd/alias/bwrap/cli.go`

## Startup control flow and deps

- Ask: is code placed after `sandboxsetup.CallSelfAsNobody` (never returns)?
  A `runtime.KeepAlive` there is correct; it keeps an FD open across the exec.
- Ask: can a killed `runsc create` leave children with no state file? Does an
  import add a host package to the Sentry (via `runsc/cmd/sandboxsetup`)?
  Does runsc link a new library for a small job? Each adds size and `init`
  work to every `runsc` call; the device filter uses raw `bpf(2)`.
- Ask: is a startup or restore speed-up timed to the guest's first work, not
  the CLI return, in alternating base and head pairs on a pinned CPU? Restore
  I/O needs cold and warm page cache.
- Anchors: `runsc/cmd/sentry/sentrycmd/boot.go`; `runsc/cmd/sentry/BUILD`
  `gvisor_sentry_deps_test`; `runsc/BUILD` `runsc_deps_test`; `tools/deps.bzl`

## Test validity

- Root tests skip silently in CI; missing tools need `t.Skip`.
- Reach the intended failure: an unstarted loader or a nonexistent path fails
  early; a manual `cpu.max` write hides the bug. Assert a sentinel.
- Checkpoint tests: output from before the checkpoint can pass post-restore
  checks; gate on a marker written after `Restore`. `conn.Write` returns
  before the sandbox ACKs: poll `TCP_INFO` until `Unacked == 0`, not a sleep.
- Hardening (seal, capability drop): `TestBootPosture` must fail when the
  hardening is removed.
- PID 1 exit kills its namespace and hides a fan-out bug; matching a child's
  SKIP line hides failures (check exit status first).
- Don't change host state: use `CLONE_NEWNS` (`MaybeRunAsRoot` returns early
  as root); no `rmmod` or `signal.Reset`.
- CI: the v2 job has a read-only `subtree_control` (set `IgnoreCgroups`); GPU
  Make targets need `load-basic_alpine` for `IsGVisorRuntime`.

## Checks and CI steps that cannot fail

An analyzer, deps test, lint script, sharding change, or CI step is only
useful if it fails on a known-bad input. Several have passed for months
while checking nothing.
- Ask: does the change show a planted violation failing the check (a
  forbidden dep, an unannotated lock, an escaping call)?
- Ask: can the script exit zero on failure: `set -e` turned off by `||`,
  `if f`, or a loop; `make -i`; an exit status read before the process
  finished; a timeout or a fallback to the non-race build counted as a pass?
- Ask: does every test and subtest still run on some shard?
- Known blind spots: `deps_test` is an analysis test and runs no validation
  actions. A data race does not fail the Sentry (race runtime
  `halt_on_error=0`). The checklocks analyzer misses double locks of `pkg/sync` mutexes
  (`probes.md`, "Locks, blocking, and wakeups").
- Ask: does a CI trust decision use a variable that a `trigger` step can
  override? Only `BUILDKITE_SOURCE` proved unforgeable.
- Anchors: `tools/deps.bzl` `_deps_check_impl`; `tools/checklocks`;
  `tools/checkescape`; `tools/checkconst`; `tools/lint.sh`;
  `.buildkite/hooks/post-command`

## Internal build compatibility

The internal build replaces `tools/bazeldefs`. BUILD and `.bzl` files must
load rules only through `//tools:defs.bzl`, and use only attributes that
its wrappers pass through.
- Ask: does a new `load`, rule, or attribute (`x_defs` on `go_test`,
  `static`, `malloc`, a transition) bypass `//tools:defs.bzl` or need
  something the internal wrapper lacks? Does a test parse flags in `TestMain`?
- Ask: does a target that only master-only steps build ("Build everything")
  also run in presubmit, for example `library =` pointing at a `go_binary`?
- Anchors: `tools/defs.bzl`; `tools/bazeldefs/go.bzl`

## Environment matrix

- Cgroups: v1 (co-mounted, leaf-only) and v2; systemd (scope spelling
  `system.slice:cri-containerd:<id>`) versus cgroupfs; rootless engines that
  run `create` without `--rootless`; `--ignore-cgroups`; shared pod cgroups.
- Kernel: `BPF_F_REPLACE` needs 5.6; with and without pidfs, and 6.9 and 6.10, where pidfd file types differ; no `close_range` or `mount_setattr` (make the call return `ENOSYS` in a test).
- Shape: `--no-root-container`, goferless EROFS root, `directfs=off`, privileged Docker.
- GPU and ecosystem: with and without `nvidia-uvm`; mixed vendors; MIG with CDI
  or legacy hook; CRI-O and containerd 1.x reject shim bootstrap v3; old passt.

## Design rules

- Match runc on CLI semantics and output; use upstream tools instead of copying them.
- runsc runs sidecar binaries from `gvisor-bin/` next to itself and must not
  link the Sentry. Don't design for one self-contained binary.
- The Sentry re-executes itself with its flags, so a flag's `Set(String())`
  must be idempotent. Its environment is asserted exactly: a new variable or
  `GODEBUG` entry updates the posture and env tests, and stays out of the gofer.
- Use an enum, not a `bool` parameter, and an options struct once there is a second option.
- Validate the config once after all overrides (`Config.Validate`). A flag's zero value must be a valid default; use -1 for "unset" when zero means something.
- A new flag must survive `Config.ToFlags` into the gofer and boot processes, and be checked after bundles and annotation overrides (`Config.ApplyBundles`, `Config.Override`), applied in a fixed order. Per-request values do not belong in `Config`.
- No mutable package-level variables set by `main`; pass hooks as options.
- Document the order of FD payloads in an RPC and consume them one at a time. FD 0 is valid.
- Add a new option to the existing table (`optionsMap`); switch on enums so that new values break the build.
- No top-level `runsc` flag for per-workload policy; use an annotation. No new boolean flags; use `auto|always|never` or an enum. Derive a tunable from the sandbox CPU count or image size before you add a flag.
- Observability goes through the metric server and seccheck, not new control RPCs.
