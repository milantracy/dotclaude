# gVisor mechanism map: runsc, shim, seccomp, and build

Reference: read one `##` section, not the file (`review.md`, "Mechanism
probes"). Written against gVisor at `55fa800150`, rechecked at
`3b64c3b400`; some lines were corrected on 2026-12-23. The recheck missed
errors, so other lines can still be wrong or stale. Confirm a fact in the
code before a finding rests on it, and cite the code, not this file.

Paths that start with `pkg/`, `runsc/`, `test/`, or `tools/` are from the
repository root. A shorter path (`vfs/mount.go`) is somewhere under `pkg/`; find it with Glob (`**/vfs/mount.go`).

## Core objects and ownership

- `container.Container` (runsc/container/container.go): one per OCI container. Each CLI process rebuilds it from JSON (`state_file.go` `Load`). Saved fields are the only state shared between commands. `nojson:"true"` fields (`goferRPCDone`, `allowWrite`) exist only in the current process. `Load(..., ReadOnly: true)` takes no flock and panics on save (`requireAllowWrite`). The caller owns the `*os.File` that a writable `Load` leaves in `Saver.loaded` and must call `Saver.close()` (see `finishSubcontainerStart`).
- `sandbox.Sandbox` (runsc/sandbox/sandbox.go): embedded in every Container's JSON. Each subcontainer saves its own copy, so `Update` changes only the root's copy. That is why `startLocked` re-reads `root.Sandbox.CPULimits`. Saved: `Pid`/`PidIdentity`, `CgroupJSON`, `CPULimits`, `DeviceCgroup`, `Creating`, `MountHints`, `RegisteredMetrics`, `Restored`, `NoRootContainer`. Not saved: `child`, `status`, `netgofer*`.
- `cgroup.Cgroup` (runsc/cgroup/cgroup.go): `cgroupV1.Own[ctrl]`, `cgroupV2`, `cgroupSystemd`. They are serialized through `CgroupJSON`. `Install` on a path that already exists ignores `res` and leaves `Own` false. `Update` and `Uninstall` touch only owned controllers.
- `boot.Loader` (runsc/boot/loader.go): the Sentry-side singleton. It owns `l.k` (*kernel.Kernel), `l.ctrl` (controller + `containerManager`), `l.root containerInfo`, `l.processes map[execID]*execProcess`, and `containerIDs`/`containerSpecs` (name to cid/spec).
- `execProcess`: `tg`, `tty`, `pidns`, `pidnsPath`, `hostTTY`. `ep.pidns` holds a ref: it gets `IncRef` in `startSubcontainer`/`run` and `DecRef` in `execProcess.releasePIDNamespace`, called from `destroySubcontainer` and `Loader.Destroy`. Overwriting `ep.pidns` without releasing it leaks the ref.
- `containerInfo`: carries FDs (`stdioFDs`, `goferFDs`, `devGoferFD`, `goferFilestoreFDs`, `rootfsUpperTarFD`). `startSubcontainer` promises: "Used FDs are either closed or released." The urpc server closes every received payload file after the handler returns (`pkg/urpc/urpc.go` `handleOne`, `defer closeAll(newFs)`). A handler must `fd.NewFromFile` (dup) or `ReleaseFD` anything it keeps.
- `restorer` (runsc/boot/restore.go): created by `containerManager.Restore` and set to nil by `onRestoreDone`/`onRestoreFailed`. `restorer.mu` guards only `containers`. `cm.restorer` itself is unguarded: it is read in `RestoreSubcontainer` and set to nil in `onRestoreFailed` from a different RPC goroutine.
- Gofer (runsc/gofer/fs/lisafs.go): one `lisafs.Server` serves all connections of a gofer. It owns the rename lock and the node tree, so per-mount behavior goes in the connection config, not in a second server. The gofer applies the Sentry-supplied UID and GID per thread: `ConnectWithCreds` locks the OS thread, sets the effective GID and then the effective UID, and restores both afterwards (it panics if the restore fails). Only the effective IDs change, so only the effective capability set is cleared, and switching back restores it. Keep-caps and securebits are not needed. Supplementary groups (`ConnectWithGroups`) are set on a thread of their own, which is never reused and is not the thread-group leader (`connectOnItsOwnThread`, `isThreadGroupLeader`).
- Shim: `runscService.containers` (+checklocks:mu) and shim `Container` (`processes` +checklocks:mu, `releaseLogOnce`) in pkg/shim/v1/runsc. One shim serves a whole pod when grouping is on (`manager.go` `resolveGrouping`).
- Seccomp: `seccomp.Program{RuleSets, Options}` (pkg/seccomp/seccomp.go): "The first matching RuleSet is used." `SyscallRules.Add` ORs into an existing rule, and `Set` panics on overlap (seccomp_rules.go). `kernel.SyscallFilter` (pkg/sentry/kernel/seccomp.go) holds a compiled `bpf.Program` plus optional fixed per-sysno actions.

## Locks

- Sentry: `Loader.saveMu` before `Loader.mu`. This is the only documented order in runsc (loader.go). `saveWithOpts` holds `saveMu` and takes `mu` in `waitRestoreIfInProgress`, `hostFSAccessForSave` and `containerCount`.
- Every field below `mu` in `Loader` is `+checklocks:mu`. The exceptions are `fsRestore`, `hostinet*` (phase-owned; see the comment at loader.go), `saveCheckpointGofer`, `fsSaveCheckpointGofer`, and `parkedFDs` (own mu). `l.k` and `l.root` are declared above `mu` and have no annotation.
- `l.k` is reassigned in `restorer.restore` (`l.k = &kernel.Kernel{...}`) before `l.mu` is taken. Concurrent RPCs that read `cm.l.k` (`Processes`, `Signal`, `control.*` handlers registered with the old kernel) race with that reassignment until `l.ctrl.refreshHandlers()`. `Loader.run` also reads `l.k.RootNetworkNamespace()` before it takes `l.mu`, so teardown or `run` code in that window can see the bare kernel.
- Long work under `l.mu`: `destroySubcontainer` holds `l.mu` across `ThreadGroup.WaitExited()`. Any handler that needs `l.mu` (resume, `containerRuntimeState`, `Wait`) blocks behind it. `createContainerProcess` (+checklocks:l.mu) builds mounts and the FD table under `l.mu`, so it must not call back into anything that takes `l.mu`.
- `waitContainer` and `waitRestoreLocked` sleep on `l.restoreDone` (a `sync.Cond` on `l.mu`). Every transition out of `restoringUnstarted`/`restoringStarted` must `Broadcast` after unlocking (`onRestoreFailed`, `onRestoreDone`).
- `signalAllProcesses` does not pause the kernel: a task in an uninterruptible FUSE flush would wedge `Pause`. Only SIGKILL is fork-safe (`TaskSet.mu` orders `SendContainerSignal` against `newTask`); other signals are best effort. A cloned task is visible before `Task.Start`, so exit waits rely on the `liveGoroutines` count that `task_clone.go` holds across publication.
- `controller.go` `ProcfsDump`: "Callers must not hold any thread-group leader's Task.mu."
- urpc handlers run concurrently: one goroutine per client connection (`pkg/urpc/urpc.go` `StartHandling`), and runsc opens a new connection per call (`Sandbox.call`). Reading `l.state` under `mu`, unlocking, then acting (`StartSubcontainer`, `RestoreSubcontainer`, `StartRoot`) is check-then-act.
- Host CLI: the per-container flock `StateFile.lock` (`<root>/<cid>_sandbox:<sid>.lock`). Nesting goes only from subcontainer to root: `startImpl` holds the sub's lock, then `finishSubcontainerStart` takes the root's writable `Load` and `modify`. Other cross-container reads use `ReadOnly` (`adjustSandboxOOMScoreAdj`, `LoadSandbox`). A new writable `Load` of a sibling under a held lock risks ABBA.
- `modify(fn)`: lock, `reloadLocked`, `fn`, `saveLocked`. On `fn` error it calls `Saver.setLoaded(nil)` so that the next modify reloads. `reloadLocked` copies only `Status` (unless already `Stopped`), `Spec`, gofer PID/confs, and `Sandbox.{Creating,CPULimits,RegisteredMetrics,Restored}`. Any new field that a later command mutates must be added there, or a second command writes back a stale copy.
- `Sandbox.statusMu`, `netgoferMu`, `savingsMu`: process-local. `ExportMetrics` deliberately does not hold `savingsMu` across the RPC.

## Contracts

- `config.Config.Override` (flags.go): "does not validate… Callers must call Validate once they are done overriding." The same holds for `ApplyBundles`. `specutils.FixConfig` is the one place that applies bundles, then `dev.gvisor.flag.*`, then `conf.Validate()`.
- `overrideAllowlist` (flags.go): "Flags in this list can be set by container authors and should not make the sandbox less secure." `check` functions may only allow narrowing (`checkOciSeccomp`, `checkQDiscTBFRate`). Entries without a check accept any value: `host-uds`, `in-sandbox-cgroup`, `allow-connected-on-save`, `net-disconnect-ok`, `debug*`, `strace*`.
- `ApplyBundles` calls `Override(..., force=true)`: bundle flags skip `isOverrideAllowed`, yet a pod annotation `dev.gvisor.bundle.<name>=true` turns them on. Every flag in `config_bundles.go` `Bundles` is therefore container-author settable.
- `Config` header (config.go): adding a flag requires a field tag, `RegisterFlags`, `Validate`, and a decision on `overrideAllowlist`. Retired flags go to `flags_graveyard.go`.
- `ToFlags`/`keyVals`: a value equal to `DefValue` is dropped unless it is in `explicitlySet`. `Override` does not update `explicitlySet`.
- `specutils.ReadSpecFromFile` runs `ValidateSpec(spec, opts.Conf)` before `cli.go` runs `FixConfig`. In CLI commands, `ValidateSpec` therefore sees the pre-annotation conf. Internal commands (boot, gofer) get the fixed conf through `ToFlags` (cmd/util/util.go `InternalCommand`).
- `ValidateSpec` gates spec-driven host paths behind operator flags, for example `RootfsTarUpperPath` requires `--allow-rootfs-tar-annotation`.
- `cgroup.Cgroup.Install`: "If cgroup path already exists… 'res' is ignored." `Uninstall`: "If cgroup path already existed… noop." `AllowDevices`: "besides those allowed by earlier calls from any process."
- `seccomp.SyscallRule.Render`/`ValueMatcher.Render`: "must end up jumping to either Matched() or Mismatched(); they may not fall through." `Repr` "must not contain the character ';'" and is a cache key (`OptimizedRuleCache`).
- `config.Options.ConfigKey`: "should encompass all fields that change the structure… should not encompass fields only known at runtime." Runtime values go in `Options.Vars()`.
- `precompiledseccomp.Program.RenderInstructions`: "must be called with the exact same set of variable names." `ErrSyscallVarsNotRenderable` makes it fall back to a runtime build; any other error is fatal (`filter.Install`).
- `bpf.Optimize`: "losslessly optimizes… instructions are assumed to have been checked for validity." Callers must call `bpf.Compile` first. Guest `seccomp(2)` filters reach it (`sys_seccomp.go` `bpf.Compile(..., true)`), as do OCI profiles (`specutils/seccomp` `buildProgram`).
- `specutils/seccomp.withErrnoRet`: callers must not use it for actions other than errno or trace. `errnoRet` is ignored on other actions, matching runc.
- `Config.DisableSeccomp` has no flag tag; only tests set it. `savedHostFSAccess` returns an error for missing or unknown checkpoint metadata; there is no fallback to a level.
- Gofer filter (cmd/gofer.go `goferFilterAccess`, `hostFSAccess`): the level comes from the connections the gofer serves through lisafs. Under `--directfs` only connections with `SuppressDirectFS` count, so a per-mount opt-out must widen the gofer filter again, or its lisafs RPCs die with SIGSYS. `SuppressDirectFS` can only turn directfs off. `--directfs` also gates sandbox capabilities, namespace and chroot setup, seccomp filters, and gofer FD donation.
- Device cgroup (cgroup/devices.go): v2 state is the union of all rules, kept in the `trusted.gvisor.devices` xattr under a directory flock. `cgroupV2.AllowDevices` rewrites the current record, attaches the new program (`replaceDeviceFilter`), then writes the new record, so each interruption denies and never allows. In the v2 program, one rule must cover the whole access of an open (`O_RDWR` needs one `rw` rule). In v1, the parent must already allow each written rule, and `devices.deny a` fails once a child cgroup exists. The filter is hand-encoded BPF loaded with raw `bpf(2)` (devices_unsafe.go).
- A bind mount ignores `MS_RDONLY`. The read-only bit needs a second `MS_REMOUNT|MS_BIND` call that also carries the inherited `nosuid,nodev,noexec` (sentrycmd/chroot.go `bindMountSysfsInChrootReadonly`). Rootfs propagation must be private or slave (`validateRootfsPropagation`).
- urpc bounds Sentry text once: `maxErrorBytes` (16 KiB) for errors and `MaxMessageBytes` (64 MiB) for a message. A producer that can exceed the cap (`log.Stacks`) must be bounded on the Sentry side (`log.StacksUpTo`), or the caller gets an RPC error and loses the whole reply. Only the `runsc` CLI sets `sandbox.OnLargeMessage` (maincli.go) to raise its own OOM score; `metric-server` and in-process users must not.
- Shim: the shim is a child subreaper and already gets the Sentry's exit. `runsccmd.Runsc.Wait` returns `0, err` on failure, so `status == 0` alone is not success.
- `Container.changeStatus` allows only these transitions: Creating to Created; Created or Paused to Running; Running to Paused; any state to Stopped. Any other transition panics.
- `StateFile.Destroy` "may be called with the lock file held." `Container.Destroy` must be idempotent: `sb` is captured before `stop()` sets `c.Sandbox=nil`.
- `startSubcontainer` FD payload order (sandbox.go `StartSubcontainer` comment, consumed in controller.go `StartSubcontainer`): stdios (if not a TTY), filestores, dev gofer, rootfs tar, gofer FDs. `RestoreOpts` order: FD-parking socket, state, pages metadata, pages, device.

## Lifecycles

- Host `Status` (status.go): Creating, Created, Running, Paused, Stopped. `New` saves Created after `createRoot` or `createSubcontainer`, then runs the Prestart and CreateRuntime hooks, waits on `goferRPCDone`, and writes the PID file last ("containerd considers create complete"). `startLocked` sets Running only after the Poststart hooks. If start fails, `Created` stays saved unless a `urpc.RemoteError` arrives and `ContainerRuntimeState` reports Stopped. `Load` with `!SkipCheck` calls `CheckStopped`, which can flip Created or Running to Stopped in memory ("inherently racy").
- Sentry `loaderState` (loader.go): created, then started (`run`). Restore goes created, restoringUnstarted (`containerManager.Restore`), then either restoringStarted (`run`, after the kernel starts) and restored (`onRestoreDone`), or restoreFailed (`onRestoreFailed`, which can happen from any restore state). `StartSubcontainer` in `restoringUnstarted` turns into `RestoreSubcontainer`. The last container triggers `restorer.restore`, which calls `cm.onStart()` and blocks until `Loader.run` handles `startChan`.
- What observers see mid-transition: `Restore` sets `restoringUnstarted` and releases `l.mu` before it pops the device FD, pauses the kernel, and validates the container count, version and no-root flag. A failure in that window goes through `onRestoreFailed`. `containerRuntimeState` returns Creating for a cid with `tg==nil`, unless it is in `failedToStart` or the state is `restoreFailed`. `startSubcontainer` publishes `ep.pidns`, `registerContainerLocked` (into `containerIDs`/`containerSpecs`, which end up in checkpoint metadata) and `l.k.RegisterContainerName` before steps that can fail. Its cleanup only adds `failedToStart` and calls `RemoveDevGofer`.
- Re-exec: runsc re-executes through `/proc/self/exe` (`specutils.ExePath`), not a resolved path that can be swapped in between. The gofer pivots into a directory that holds the root and the host `/proc`, because the re-exec needs `/proc/self/exe` and `pivot_root` needs `CAP_SYS_ADMIN` before the re-exec drops it (`goferCaps`). cgo builds cannot drop capabilities in-process (`AllThreadsSyscall6` fails), so they must re-exec, and `sandboxsetup.UmountProcInProcess` stays.
- `--no-root-container`: no init's exit kills the rest. `noRootContainer.stop` (SIGTERM/SIGINT handler, `Destroy`) only releases `waitExit`; tasks can still run. `Loader.WaitExit` then kills the kernel and waits before `Destroy` releases it.
- After `onRestoreFailed` the sandbox only exits: `cm.restorer` is nil, and `RestoreSubcontainer` rejects any state other than `restoringUnstarted`. There is no retry in the same sandbox.
- `waitContainer` returns a raw `*waitStatus = 1` for restore failure (`runsc/boot/loader.go` `Loader.waitContainer`). As a `unix.WaitStatus` that decodes as killed by SIGHUP, not exit 1.
- Shim: per-container `proc.Init` state machine (pkg/shim/v1/proc/init_state.go). `runscService.Delete` drops the container, calls `oomPoller.remove(id)`, and closes the platform when it was the last one.

## Save/restore (runsc side)

- Save (`Loader.saveWithOpts`, under `saveMu`): waits for restore and the previous resume, then records metadata: `ContainerCountKey`, `VersionKey`, `networkKey`, `noRootContainerKey`, `hostFSKey`, `CPUFeaturesKey`, `ContainerSpecsKey`, plus nvproxy and TPU remaps. `startAsyncResume` runs only on success with `Resume`.
- Restore checks, in `containerManager.Restore`: version equal; `noRootContainer` equal; `count >= 1`. Then in `restorer.restore`: `specutils.RestoreValidateSpec` (policy `--restore-spec-validation`; `Ignore` skips everything); network kind equal; `restoreHostFSAccess`, which takes max(saved `hostFSKey`, destination needs); nvidia driver version equal; `stateFile.Verify()`.
- `compressio.NewReader` fixes its worker count from `GOMAXPROCS` when it is created. A reader built before `lifecycleCPUs.holdForRestore` decompresses the whole image with too few workers. `gomaxprocs.Add` does nothing before `gomaxprocs.SetBase`.
- Lifecycle CPU limits (sandbox/cpulimits.go) apply only when runsc owns the CPU limit (`cgroup.OwnsCPULimit`): never for a pod parent or a pre-existing cgroup. Docker's `--cpus` lands in the container's own cgroup, which runsc owns. Creation is uncapped by default; checkpoint, restore and teardown default to the larger of 4x the limit and one CPU, because their cost scales with guest memory.
- The statefile can be a pipe or FIFO, so a fixed-size read must use `io.ReadFull`: a plain `Read` can return fewer bytes. In `metadata` (pkg/state/statefile), the metadata length, the metadata, and the HMAC use `io.ReadFull`, but the magic header is still a plain `Read`, and a short read there reports `ErrBadMagic`.
- The statefile reader is created with key `nil` (`state.NewStatefileReader(stateFile, nil)`). Without a key there is no HMAC on the metadata or on the data, and `Verify` does nothing (pkg/state/statefile, pkg/compressio). So the image is not integrity-checked and not authenticated: the image source is trusted at operator level.
- Rebuilt from the destination: platform (`createPlatform`, TSC offset), the kernel object, the watchdog, seccomp filters (installed under `l.mu` before `LoadFrom`), hostinet port range and `/proc/net/*` FDs (opened before seccomp), container IDs remapped by name (`task.RestoreContainerID`), UTS hostname, `processes[*].tg` via `IsContainerInit`, `SetContainerEnv`, nvproxy device files, and `refreshHandlers`. Exec'd processes get SIGKILL.
- `validateSpecForContainer` (specutils/restore.go) may change: `Root.Path`, Hostname, Domainname, Env, OOMScoreAdj, CgroupsPath, Hooks, `Resources` (only logs a warning), `.source` mount annotations, `allowedRestoreFlagAnnotations` (debug and strace), and mount `.options` size (warns; the checkpointed size is kept). Everything else is compared with `reflect.DeepEqual` after zeroing. `validateMounts` matches mounts by destination, so reordered mounts pass; host artifacts keyed by mount index, or by a path runsc derives again, can be swapped silently. `validateSpecs` iterates over new specs only. A checkpointed container missing from the restore is caught by the count/`restoreContainerInfo`, not here.

## Trust boundaries

- Operator (fully trusted): CLI flags, `--root` dir, image paths, PID file, log paths. Report only correctness defects here (FIFO hangs, truncation; `OpenAndTruncateRegularFile`, `log.OpenFile`).
- OCI spec and annotations (workload-controlled in k8s via pod annotations and image config). Entry points: `ReadSpecFromFile`, then `ValidateSpec` and `fixSpec`; `FixConfig` (allowlist and bundles); `specutils.restore.shouldValidateAnnotation`; the shim's `resolveGrouping` (uses the annotation value for the shim socket); `specutils/seccomp.BuildFilter` (errnoRet bounded to 16 bits; unknown names dropped as in runc; arg index `< RuleIP`). Mount sources and device paths in the spec reach privileged runsc and gofer opens: `SafeSetupAndMount`, `sandboxDeviceRules`, `ShouldExposeDevice`. Seccomp `RuntimeDefault` annotations remove `Linux.Seccomp` (`fixSpec`).
- Sentry (assume compromised after `installSeccompFilters`; nothing in it may carry over to another tenant's run). Its replies over urpc must be validated: `MetricsExportOpts.Verify`; `NewMemoryUsageRecord` checks `F_SEAL_SHRINK` and size before mmap; `RegisteredMetrics` are fetched before untrusted code runs (`fetchRegisteredMetrics`); `metricserver` iterates sandboxes in random order against stalling. Wait statuses, `ContainerRuntimeState`, `Event` stats and `Processes` come from the Sentry and can only steer the caller's own container state. Sentry privileges are bounded by the root's `filter.Options` (`installSeccompFilters`: root spec and conf only). Subcontainer conf/spec can only be checked against `l.hostFS` (`checkSubcontainerHostFSAccess`) and cannot widen it.
- Gofer: trusted during setup, before it serves lisafs. `goferToHostRPC.OpenMount` (container/gofer_to_host_rpc.go) lets the gofer ask privileged runsc to `open_tree` an arbitrary `Mount.Source` with arbitrary ID maps inside the gofer's mntns. No check is made against the spec. It is bounded only by timing: `New` waits on `goferRPCDone`, but `startLocked` (subcontainers) does not. The gofer's mounts file replaces `c.Spec.Mounts` wholesale (`ReadMounts`, `ApplyResolvedMounts`).
- Checkpoint image: metadata (`hostFSKey`, specs, version) raises the restore seccomp level, so it is operator-trusted.

## Trace recipes

**New runsc flag / config field**
1. Check `config.go` `Config`, the tag, `flags.go` `RegisterFlags`, and `Validate`. Zero must be a valid default, and an "unset" sentinel must differ from explicit 0.
2. Is it in `overrideAllowlist`? If so, write its `check` so it only narrows relative to `c` (the operator value). If it is in a bundle, treat it as allowlisted.
3. Plumbing: does the child (boot, gofer) get it through `ToFlags`? A default-valued annotation override is dropped (`explicitlySet`). Does any check run on the pre-`FixConfig` conf (`ValidateSpec`)?
4. Which conf applies: root conf (`l.root.conf`, sandbox-wide: seccomp, network, platform) versus per-container `args.Conf` in `StartSubcontainer`. If a later command reads its own flag, it can conflict with create-time state (`Sandbox.DeviceCgroup`).
5. Restore: does the restore command's conf need to match the checkpoint (like `Network` and `noRootContainer`)? If yes, add a metadata key in `saveWithOpts` and a comparison in `restorer.restore`.

**New urpc handler or `containerManager` change**
1. List every `l.state` value it can run in. Read the state under `l.mu`, and act under the same hold or recheck.
2. FDs: does the payload order match the sender's documented comment? Is everything kept dup'd? Are the remaining files closed on every error (compare `StartSubcontainer` defers with `RestoreSubcontainer`, which has none)?
3. On error, what has already been published (`processes`, `containerIDs`, `ep.pidns`, `failedToStart`, devgofer)? What do `containerRuntimeState`, `waitContainer`, `Destroy` and the checkpoint metadata return afterwards?
4. Does it touch `cm.l.k` or handlers that could run during `restorer.restore`'s kernel swap? Does it hold `l.mu` across blocking (`WaitExited`, `restoreDone.Wait`, `onStart`)? For a suspected deadlock, write the cycle as "A holds X, waits Y" for each goroutine, and check that the PR base does not have it (a test-only delay at the handoff and a stack dump show it).
5. Register the host-side caller in `sandbox.go` (`s.call(sentryapi.X, ...)`) and treat the reply as untrusted.

**New saved Container/Sandbox field**
1. JSON tag, `omitempty`, and the zero value for state files written by older runsc.
2. Is it changed by a command other than create? If so, add it to `reloadLocked`, and mutate it only inside `modify`.
3. Root versus sub copy of `Sandbox`: which copy is authoritative (`Update` changes only the root)?
4. `nojson` fields must not be needed by a later process.

**Container lifecycle / CLI command change**
1. `requireStatus` set; legality under `changeStatus`; is the saved status after each failure path honest (Created after a failed start, Stopped only from `CheckStopped`/`Wait`)?
2. Lock: writable `Load` versus `ReadOnly`; the sub-to-root nesting only; no work under the flock that waits on another runsc command.
3. Cleanup in `New`: `cu` runs `Destroy` plus `rootCgroup.Uninstall`. Is a new resource created after `LockForNew` covered? Do retries collide with leftovers (`O_EXCL` files, cgroups)?
4. OCI hooks: order and whether a failure stops the container (comments cite the spec).

**Restore / restore-spec validation change**
1. In `validateSpecForContainer`, a field newly allowed to differ must not widen security state: Seccomp, Capabilities, Devices, Namespaces, UID/GID maps, annotations that feed `FixConfig`.
2. In `shouldValidateAnnotation`, does a skipped prefix let an allowlisted flag change between checkpoint and restore?
3. In `restorer.restore`, is the new host-derived value read before `installSeccompFilters` and closed on failure (pattern: the `hostinet*` defer)?
4. Failure ordering: `onRestoreFailed` must run, setting state, `restoreErr` and `Broadcast`, before anything blocks. The partial kernel must be released.

**New Sentry seccomp rule or `filter.Options` field**
1. If a field changes rule structure, put it in `Options.ConfigKey` and `optionsToPrecompile`. A run-time value goes in `Vars()`/`precompiledseccomp` variables and never in `ConfigKey`.
2. Narrowness: argument matchers tied to the one caller (`EqualTo(procSelfFD)` only when `HostFS != HostFSNone`). Does the merge widen an existing rule, since `Add` ORs?
3. Is the level chosen from the right inputs (`hostFSAccess`, `containerHostFSAccess`, `restoreHostFSAccess`)? Is it enforced for subcontainers (`checkSubcontainerHostFSAccess`) and for directfs mounts (`checkDirectFSMount`)?
4. Every Sentry path that issues the syscall, including copy-up, restore and the gofer-less EROFS root, must stay within the arguments, or the filter kills the Sentry with SIGSYS.

**`pkg/seccomp` / `pkg/bpf` / OCI conversion change**
1. Rule renderers jump to Matched or Mismatched and never fall through. Compare `MustHaveJumpedToOrReturned` in `Program.Build`.
2. An optimizer pass (`bpf.Optimize` list, `seccomp_optimizer.go`) must preserve every input-to-result mapping. Guest filters reach it, so test with `bpf.Exec` against the unoptimized program (fuzz: `filter_fuzz_test.go`).
3. OCI: in `syscallActions`, `fixed`/`final` must equal what the program returns for every argument. A sysno above `sentry.MaxSyscallNum` must stay in the program. `convertAction` must never map to a more permissive action. Multi-arg OR semantics follow runc in `convertArgs`.
4. `bpf.Compile` validation must still reject out-of-range jumps and division by constant zero before `Optimize`.

**cgroup change**
1. v1, v2, and systemd variants of `Install`/`Update`/`Uninstall`. Does a pre-existing (not owned) path get modified? `Own` must decide.
2. After an `Update` failure, `Container.Update` rolls back to `c.Spec.Linux.Resources`. Does a controller that was skipped (optional, missing) still get saved as applied?
3. Does a spawn go through `RunInCgroup` (clone3 `CLONE_INTO_CGROUP` or `Join`)? After `Join`, runsc's own device opens are filtered.
4. `AllowDevices` is additive across processes (devices xattr). Check concurrent sandboxes sharing a parent.

**Shim change**
1. Is the per-container state (`Container.processes`, log, cgroup entry) released in `Delete`, without breaking deduplication for pod-shared sandbox watches (`oom_v2.go` watches `c.SandboxPid()` across subcontainers)? Is a root container routed by ID when one shim serves a pod (`resolveGrouping`)?
2. `runscService.mu` (+checklocks) is not held across runsc CLI calls (`runsccmd`).

**Sentry log that ends with no error**
1. It usually means a seccomp kill; the last line names the host call.
   Rebuild with `debugFilter = true` (`runsc/boot/filter/filter.go`) to get
   a trap and a stack.
