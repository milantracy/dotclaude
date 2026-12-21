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
| Restore must not widen security state | correctness, catch-all, security |
| Which process owns the logic | correctness, catch-all, design |
| Seccomp filters and host-FS levels | correctness, catch-all, security, performance |
| Authority and FDs handed to the sandbox | correctness, catch-all, security, hardening |
| Host paths from callers | correctness, catch-all, security |
| Startup control flow and deps | correctness, catch-all, design |
| Test validity | catch-all, tests |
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
  `Sandbox.DeviceCgroup`; `runsc/config/flags.go` `IsFlagExplicitlySet`
- Seen in: #13741, #16744, #18059, #18124, #17505, #18683

## Cgroups that runsc does not own

A pre-created, pod-parent, or shared cgroup holds others' state. runsc changes
only what it recorded as its own (the `trusted.gvisor.devices` filter).
- Ask: does the diff replace a filter or limit someone else installed? Does a
  crash between record and attach fail closed? Can two sandboxes interleave a
  read-compute-write without a cross-process lock?
- Ask: does limit discovery handle v1 co-mounted controllers, a leaf-only
  mount, and a mount root that does not contain runsc's cgroup (`../x`)?
  Does guest memory and CPU sizing keep a tighter parent bound?
- Anchors: `runsc/cgroup/devices.go` `devicesXattr`, `AllowDevices`;
  `runsc/cgroup/cgroup.go` `cgroupV1.MemoryLimit`; `runsc/cgroup/cgroup_v2.go`
  `cgroupV2.MemoryLimit`; `runsc/sandbox/sandbox.go` `calculateCPUNum`
- Seen in: #16485, #16798, #18059, #18611, #18273, #18768

## What runs inside the sandbox cgroup

Sandbox and gofer processes spawn in `cgroup.RunInCgroup`. With systemd or v1,
runsc itself joins, and its later device opens are filtered.
- Ask: does a spawn or helper (sidecar, subcontainer gofer) now run outside
  `RunInCgroup`, escaping the `pids` limit and CPU charge?
- Ask: does runsc open a device or log after the join (`--log=/dev/kmsg`,
  NVIDIA version lookup)? Does setup that adds majors (module load) run
  before rules are collected? Is a shared filter extended before the new
  sandbox's first process runs? Does `--ignore-cgroups` skip a needed warning?
- Anchors: `runsc/cgroup/cgroup.go` `RunInCgroup`; `runsc/container/container.go`
  `nvProxyPreGoferHostSetup`, `setupCgroupForSubcontainer`; `runsc/donation/donation.go`
- Seen in: #9486, #16485, #17981, #18097, #18612, #17904

## Device grants match their consumers

Device cgroup rules, dev gofer creation, and gofer mounts must use the
predicate of the code that opens the node (`SetupDev`, proxy registration).
An unused grant widens host access; a missing one gives `EPERM`.
- Ask: who opens each newly granted node, under `--no-root-container`, hooks,
  passthrough, and privileged Docker? Is it matched by type, major and minor
  (OCI device type `u` means the same as `c`, so match both), not a name or minor range (Intel render nodes are `226:128`)?
- Ask: does runsc repeat a host probe the gofer also runs, so a driver rebind
  between them splits the decision? Does the gofer open existing destination
  nodes (`O_CREAT`) when it sets up mountpoints?
- Anchors: `runsc/container/devices.go` `sandboxDeviceRules`,
  `specDeviceFilter.needsHostAccess`; `runsc/container/container.go` `shouldCreateDeviceGofer`;
  `runsc/cmd/sandboxsetup/gofer_mount.go` `SetupDev`, `ShouldExposeDevice`,
  `safeSetupAndMoveMount`; `runsc/boot/vfs.go` `createDeviceFile`
- Seen in: #17903, #17981, #18088, #17261, #18685, #17314

## Mount configuration sources

Each mount takes its config from one source (hint, rootfs annotation, or
`--overlay2`). Only lisafs and EROFS mounts in `c.GoferMountConfs` have an FD.
- Ask: does a new `--overlay2` option leak into hinted mounts? Can the FD index
  drift from the conf index (`/proc` has no conf; rootfs is separate)?
- Ask: with an EROFS or read-only rootfs, can the Sentry still create
  mountpoints? Does `mountTmp` cover explicit OCI mounts below it?
- Anchors: `runsc/specutils/gofer_conf.go` `GoferMountConf`; `runsc/specutils/specutils.go`
  `HasMountConfig`; `runsc/boot/sentryapi/mount_hints.go` `PodMountHints.FindMount`;
  `runsc/container/container.go` `createGoferFilestores`; `runsc/boot/vfs.go` `mountTmp`
- Seen in: #9486, #11723, #12337, #16503, #17936

## Restore lifecycle states

(Adds to probes.md, "Save/restore".)
`StartSubcontainer` turns `restoringUnstarted` into a restore; the kernel starts
at the last one. Restore swaps `l.k` and readiness flags, so it holds `l.mu`.
- Ask: in each new state or failure, what do `containerRuntimeState`,
  `waitContainer`, checkpoint, signal forwarding, and `Destroy` return? Does
  `Container.startImpl` then save `Created` for a failed start?
- Ask: is a failure published (`WaitRestore` woken) before blocking teardown?
  Does only the first failure mark containers? Is the wait status packed
  (raw `1` is SIGHUP; use `linux.WaitStatusExit`)?
- Ask: can a waiter get the result of an operation that started after it?
  Does resume need `l.mu` while `destroySubcontainer` holds it across `WaitExited`?
- Anchors: `runsc/boot/controller.go` `containerManager.StartSubcontainer`;
  `runsc/boot/loader.go` `restoringUnstarted`, `restoreFailed`, `failedToStart`,
  `Loader.containerRuntimeState`, `Loader.waitContainer`; `runsc/boot/restore.go` `restorer.restore`
- Seen in: #15721, #16509, #17451, #17488, #18156, #18312

## Restore must not widen security state

A checkpoint restores Task state as saved (`Task.seccomp`, ptrace policy,
nvproxy caps, TPU VFIO groups). The destination's spec and grants must bound it.
- Ask: can a restore-spec annotation skip `Seccomp` or capability validation
  without an administrator opt-in?
- Ask: when the restore command omits a flag, does the checkpoint's stricter
  value survive? Are saved device assignments checked per container against
  the destination gofer, before image reads start?
- Anchors: `runsc/specutils/restore.go` `validateSpecForContainer`;
  `pkg/sentry/kernel/task.go` `Task.seccomp`; `runsc/boot/restore.go`
- Seen in: #17489, #18326, #18359, #18443

## Which process owns the logic

The gofer owns the filesystem; the Sentry owns restore. A subcontainer's gofer
starts at `runsc start`. One shim can serve several containers (task v3).
- Ask: does the diff assume a subcontainer's gofer exists at create (hooks)?
  Does sandbox-wide behavior land in the shim or CLI instead of the Sentry?
- Ask: is shim state (extension, OOM watch, log writer) kept per container and
  released on delete? Is a root container routed by task ID, and an annotated
  sandbox ID validated before socket derivation?
- Anchors: `runsc/container/container.go` `Container.createGoferProcess`;
  `pkg/shim/v1/manager.go` `resolveGrouping`; `pkg/shim/v1/extension/extension.go`
  `NewExtension`; `pkg/shim/v1/runsc/oom_v2.go` `watcherV2`
- Seen in: #13034, #13326, #17887, #17984, #17901

## Seccomp filters and host-FS levels

(Adds to probes.md, "Sentry-to-host boundary".)
The host-FS level (`HostFSNone` < `HostFSReadOnly` <
`HostFSReadWriteExistingFiles` < `HostFSReadWrite`) must follow the mounts that
use directfs at start or restore. A new `Options` field that changes the rule structure must be added to the
hand-written `ConfigKey`; values known only at run time (`ProcSelfFD`,
`ControllerFD`) must not be.
- Ask: can a layout get a wider level than needed (single-file bind,
  caller-run gofer, render-only dev gofer), or is one that started at base
  rejected (goferless EROFS, `directfs=off`, tmpfs hint)? Is the level checked
  before the gofer FD is handed off? Is a new level ever selected?
- Ask: is a rule argument as narrow as its one caller (`EqualTo(procSelfFD)`),
  and tied to its mode? Can an internal path skip the bound the rule assumes
  (xattr size on copy-up), so the filter kills the Sentry with `SIGSYS`?
- Ask: does `optionsToPrecompile` cover the field, or double the table for an opt-in?
- Anchors: `runsc/boot/filter/config/config.go` `HostFSAccess`, `Options.ConfigKey`;
  `runsc/boot/filter/config/config_precompiled.go` `optionsToPrecompile`;
  `runsc/boot/loader.go` `containerHostFSAccess`, `checkSubcontainerHostFSAccess`
- Seen in: #13038, #15597, #17936, #17344, #17883, #18444, #18309

## Authority and FDs handed to the sandbox

Treat the Sentry as compromised. A donated FD has least authority and one owner.
- Ask: is a donated FD writable when read-only works? Does runsc write into the
  image-controlled rootfs where a symlink resolves on the host?
- Ask: is `cleanup.Release` called where ownership moves? Does a dup made after
  `SetCloExeOnAllFDs` use `F_DUPFD_CLOEXEC`? Who closes the file a writable
  `container.Load` returns? Are RPC FD payloads consumed in documented order?
- Ask: does a retried `runsc start` donate another FD or fork another helper?
  Can a netns switch strand an OS thread, or exit a child's `Pdeathsig` thread?
- Anchors: `runsc/specutils/specutils.go` `SafeSetupAndMount`;
  `runsc/container/state_file.go` `Load`; `runsc/boot/fdparking.go`;
  `runsc/specutils/namespace.go` `StartInNS`
- Seen in: #17098, #15655, #17936, #18313, #18336, #18612, #17944

## Host paths from callers

Paths from flags, annotations, and specs go through one validated opener.
Annotations and spec contents can come from the workload (a pod author, an
image), so a defect there is a finding. For an operator flag, report only a
correctness defect (a FIFO that hangs, a truncated file), not hardening.
Decisions use the object opened or resolved, not the spelling.
- Ask: does an open bypass `specutils.OpenAndTruncateRegularFile` or
  `log.OpenFile`? Can a FIFO block it? Is `S_IFREG` checked on the opened FD
  (pidfds have zero type bits, or `S_IFREG` on 6.9)?
- Ask: does a check use a literal or cleaned path (`"/tmp"`, `"/proc"`,
  `filepath.Abs` collapsing `x/..`) while the kernel resolves another object,
  or an earlier volume redirects a later one? Stat-then-open instead of a pin?
- Anchors: `runsc/specutils/regular_file.go` `OpenAndTruncateRegularFile`;
  `runsc/specutils/specutils.go` `pidfdIdentity`; `pkg/log/file.go` `OpenFile`;
  `runsc/boot/vfs.go` `makeMountPoint`; `runsc/cmd/alias/bwrap/cli.go`
- Seen in: #17329, #18119, #18176, #18177, #18780, #18094

## Startup control flow and deps

- Ask: is code placed after `sandboxsetup.CallSelfAsNobody` (never returns)? Is
  `GOMAXPROCS` appended twice, or set in a block rootless skips?
- Ask: can a killed `runsc create` leave children with no state file? Does an
  import add a host package to the Sentry (via `runsc/cmd/sandboxsetup`)?
- Anchors: `runsc/cmd/sentry/sentrycmd/boot.go`; `runsc/cmd/sentry/BUILD`
  `gvisor_sentry_deps_test`; `runsc/BUILD` `runsc_deps_test`; `tools/deps.bzl`
- Seen in: #9312, #14824, #18150, #18221, #16421, #17702

## Test validity

- Root tests skip silently in CI; missing tools need `t.Skip`. (#9308, #13530)
- Reach the intended failure: an unstarted loader or a nonexistent path fails
  early; a manual `cpu.max` write hides the bug. Assert a sentinel. (#17429, #18313, #16368)
- Checkpoint tests: output from before the checkpoint can pass post-restore
  checks; gate on a marker written after `Restore`. (#17852, #18720)
- PID 1 exit kills its namespace and hides a fan-out bug; matching a child's
  SKIP line hides failures (check exit status first). (#18268, #18568)
- Don't change host state: use `CLONE_NEWNS` (`MaybeRunAsRoot` returns early
  as root); no `rmmod` or `signal.Reset`. (#18088, #17257, #18135)
- CI: the v2 job has a read-only `subtree_control` (set `IgnoreCgroups`); GPU
  Make targets need `load-basic_alpine` for `IsGVisorRuntime`. (#18313, #17261)
- Use `t.TempDir()` for missing devices; `all:memory` overlays the test's tmp
  mount; use k8s-style annotations for pods. (#16421, #17117, #12415)

## Environment matrix

- Cgroups: v1 (co-mounted, leaf-only) and v2; systemd (scope spelling
  `system.slice:cri-containerd:<id>`) versus cgroupfs; rootless engines that
  run `create` without `--rootless`; `--ignore-cgroups`; shared pod cgroups.
- Kernel: `BPF_F_REPLACE` needs 5.6; with and without pidfs, and 6.9 and 6.10, where pidfd file types differ; no `close_range`.
- Shape: `--no-root-container`, goferless EROFS root, `directfs=off`, privileged Docker.
- GPU and ecosystem: with and without `nvidia-uvm`; mixed vendors; MIG with CDI
  or legacy hook; CRI-O and containerd 1.x reject shim bootstrap v3; old passt.
- Build: clang-tidy, ASan, CFI, thin_lto, hermetic LLVM, internal builds.

## Design rules

- Match runc on CLI semantics and output; use upstream tools instead of copying them. (#12739, #9876, #12818)
- Validate the config once after all overrides (`Config.Validate`). A flag's zero value must be a valid default; use -1 for "unset" when zero means something. (#13421, #13780, #18683)
- No mutable package-level variables set by `main`; pass hooks as options. (#18226)
- Document the order of FD payloads in an RPC and consume them one at a time. FD 0 is valid. (#18612, #17936)
- Add a new option to the existing table (`optionsMap`); switch on enums so that new values break the build. (#17957, #17405)
