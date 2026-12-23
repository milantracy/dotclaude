# gVisor probes: device proxies

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").

| Section | Lenses |
|---|---|
| Driver ABI and the version tree | correctness, catch-all, design |
| Failing the way the driver fails | correctness, catch-all |
| Capability gates and seccomp | correctness, catch-all, security, hardening |
| Copy-in, copy-out, and pointer substitution | correctness, catch-all, security |
| Values that crash the Sentry or runsc | correctness, catch-all, security |
| RM handles and object bookkeeping | correctness, catch-all, security, concurrency |
| Open, release, and reference counts | correctness, catch-all, concurrency |
| Pins that outlive the driver's references | correctness, catch-all, security, concurrency |
| Device save/restore and host mappings | correctness, catch-all, security |
| Host device opens | correctness, catch-all, security, hardening |
| Containers, shared GPUs, and per-device cost | correctness, catch-all, security, performance, design |
| Test validity | catch-all, tests |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## Driver ABI and the version tree

`version.go` is a tree: each node inherits its parent's ABI and adds one
driver release's changes. A wrong node exposes or hides an ioctl.
- Ask: which driver version first defines each new ioctl, class, or control?
  Is it registered there? If no node exists, add an "intermediate
  unqualified version" node, not `addDriverABI`. Read `version.go` at the
  PR head, not the hunk context, before you report node placement.
- Ask: does a new node inherit from the right parent? A main-branch release
  inherits from a main-branch node, not from a release branch (570.148). A
  version with known driver security bugs is not a supported driver.
- Ask: does a later constructor rebuild a table from an old node? That
  drops the changes in between. Does a class stop at its architecture's last
  branch (Pascal after R580)? Is it allocatable at all?
- Ask: struct layout. Did the struct change in some version (`*_V545`
  types)? Do padding and alignment match? Does `simpleIoctlInfo` name the
  array entry struct too (the parity test does not recurse into arrays)?
- Ask: does a new handler or routing mode for a family of ioctls reach
  every supported node? An older branch (R535) can keep the old handler
  that it inherits, so a set and its unset disagree.
- Ask: does the `version.go` diff remove or reparent lines that the change
  does not describe? A merge from a stale base once reverted three earlier
  commits there; read the deletions, not only the additions.
- Ask: does a parameter carry an FD? Translate it as `ctrlHasFrontendFD` and
  `rmAllocEventOSEvent` do, with the field's kernel-level direction. Reject
  modes that map memory into the Sentry address space.
- Anchors: `pkg/sentry/devices/nvproxy/version.go` `addDriverABI`
  `addUnsupportedDriverABI` `simpleIoctlInfo`;
  `nvproxy_driver_parity_test.go` `flattenDriverStruct`;
  `pkg/abi/nvgpu/ctrl.go`, `pkg/abi/nvgpu/classes.go`

## Failing the way the driver fails

Reject exactly what the driver rejects, through the same channel (errno
or `Status`) and with the same status. Stricter checks break working apps;
another channel or status breaks NVML and CUDA fallbacks.
- Ask: does the driver read this field at all? It ignores the client's
  `ParamsSize` on allocation and derives the size from the class.
- Ask: does the driver fail this case through errno or through `Status`,
  and with which status? An unsupported class is `NV_ERR_INVALID_CLASS`,
  not `EINVAL`; a control or allocation on a non-control FD is `EINVAL`.
- Anchors: `pkg/sentry/devices/nvproxy/frontend.go` `rmAllocSimpleParams`
  `frontendFailWithStatus` `isCtlDevice`; `pkg/abi/nvgpu/status.go`

## Capability gates and seccomp

The cap mask on a handler and on its seccomp rule must agree. If the Sentry
forwards a command that the filter denies for that FD and cap set, seccomp
kills the Sentry, and any application can trigger it.
- Ask: can a utility-only or compute-only sandbox reach the new handler?
  CUDA-only work needs `nvconf.CapCompute`, not `compUtil`. Does a new mask
  drop an existing user (the IMEX daemon with `CapFabricIMEXManagement`)?
- Ask: for each forwarding path (simple handlers, fallbacks,
  nvidia-uvm-tools), does `Filters` allow the command for every cap set that
  reaches it? If not, reject it in the Sentry with the driver's errno.
  Trace each FD type that reaches the handler: the UVM FD is nil on
  nvidia-uvm-tools, and non-control `/dev/nvidiaN` shares the tables.
- Ask: (Adds to probes.md, "Untrusted values".) Is a length bounded with
  the driver's limit (`rmapiParamsSizeCheck`) and status? Can `count*count`
  or `now+delta` overflow past the bound (divide the limit instead)? Is a
  zero count rejected before `&buf[0]`? Size scratch buffers from bytes
  really copied.
- Anchors: `pkg/sentry/devices/nvproxy/nvconf/caps.go`; `seccomp_filters.go`
  `compUtil` `Filters`; `uvm.go` `uvmIoctlSimple`; `frontend.go`
  `rmapiParamsSizeCheck`; `frontend_unsafe.go`
  `ctrlClientSystemGetP2PCapsInitializeArray`;
  `pkg/sentry/devices/rdmaproxy/ioctl.go` `maxNumAttrs`

## Copy-in, copy-out, and pointer substitution

Handlers swap guest pointers for Sentry buffers, call the host, and copy the
outer struct back. The order decides what the guest sees and what is recorded.
- Ask: on each early return, is the guest pointer restored before
  `frontendFailWithStatus` copies the struct back? If not, a Sentry address
  leaks to the sandbox.
- Ask: make the outer `NVOS54_PARAMETERS` header read-only. The host call
  succeeds, then the copy-out fails with `EFAULT`. Is the object, pin, or
  export still recorded? Record after host success and before any copy-out,
  as `rmAllocInvoke` does. Is a rewritten status final before that copy-out?
- Ask: is an input-only field written back, or an output-only field read?
  Does a guest copy-out run while holding `objsMu` or `mmapMu`?
- Ask: if the driver consumes state (dequeues an event) before its own
  copy-out, does a failed preliminary copy-in skip that step?
- Anchors: `pkg/sentry/devices/nvproxy/frontend_unsafe.go` `rmControlInvoke`
  `rmAllocInvoke`; `frontend.go` `frontendFailWithStatus`

## Values that crash the Sentry or runsc

`ExtractErrno` panics on an error that is not an errno or a known error
type, and a switch over the capability set can panic on a new capability.
- Ask: can `Ioctl` return a platform or host helper error that is not an
  errno? Log it and return `EIO`.
- Ask: for a new `nvconf` capability or enum value, does every switch over
  the set handle it (`NVIDIAFlags`, seccomp filters, logging)?
- Anchors: `pkg/sentry/kernel/task_syscall.go` `ExtractErrno`;
  `pkg/sentry/devices/nvproxy/nvconf/caps.go` `NVIDIAFlags`

## RM handles and object bookkeeping

The driver reuses RM client and object handle numbers after a free (adds to
probes.md, "Lifetimes and references"). nvproxy's object tracking must
change exactly as the driver's object graph changes.
- Ask: does the host ioctl run under the same exclusion as free, the final
  close of the owning frontend file, and a concurrent root allocation? If
  `getClientWithLock` is released before dispatch, the driver can resolve
  the number to another client. A failed lookup must return
  `NV_ERR_INVALID_CLIENT`, not forward the request unchecked.
- Ask: is a `clients` entry deleted only if it is the object being released
  (check under `clientsMu`)? Are secondary handles (share targets) checked?
- Ask: can the driver free objects implicitly (MIG subscription teardown
  frees sibling OS descriptors) or pick another effective parent (an OS
  event with a zero parent client)? After a driver error with partial
  progress, which records are still true? Keep a record only for failures
  that come before any change (`NV_ERR_INVALID_CLIENT`). For every other
  status, drop what the driver may have removed; don't list statuses.
- Ask: does a call that nvproxy answers without the driver repeat the
  driver's check that the calling file may use the client?
  `getClientWithLock` finds `HRoot` in a sandbox-wide map and checks no
  ownership. See `mech/devices.md`, "Contracts".
- Ask: nvproxy has no checklocks annotations yet, so nothing catches a
  missed lock. Is each new lock in the "Lock ordering:" block of `nvproxy.go`?
- Anchors: `pkg/sentry/devices/nvproxy/object.go` `getClientWithLock`
  `rootClient` `objAdd` `objAddDep` `objFree` `objDup` `miscObject`;
  `nvproxy.go` "Lock ordering:"

## Open, release, and reference counts

(Adds to probes.md, "Publish when complete, unwind on failure".) Each
reference that an open or an install takes is released under the same
condition that took it.
- Ask: on each error return after `fdnotifier.AddFD` or `vfsfd.Init`, are
  the FileDescription and its host FD released, and never an unset FD 0?
  Register the host FD before Init, as rdmaproxy does.
- Ask: does `Release` decrement a counter only when `Open` incremented it
  (write-only accounting)? After the FD table takes its own reference, is
  the creation reference dropped? Do `memmap.File` `IncRef` and `DecRef`
  track their ranges?
- Anchors: `pkg/sentry/devices/tpuproxy/accel/accel.go` `openWriteFDs`;
  `accel_fd.go` `writable`; `tpuproxy/vfio/tpu_fd.go` `getPciDeviceFd`;
  `pkg/sentry/devices/rdmaproxy/rdmaproxy.go`

## Pins that outlive the driver's references

Pinned guest pages must stay pinned while any host-side holder can reach
them, or the Sentry reuses a page that the device still writes.
- Ask: list the holders: duplicates (a duplicate is a `miscObject` and owns
  no pin), exports, dma-buf FDs, UVM external mappings, VFIO DMA maps. Does
  each one keep the pin?
- Ask: are the host map or unmap and the ledger update (`devAddrSet`) under
  one lock? Does the unpin wait for host teardown to succeed?
- Anchors: `pkg/sentry/devices/nvproxy/frontend.go` `pinOSDescriptor`;
  `object.go` `osDescMem`; `pkg/sentry/devices/tpuproxy/vfio/tpu_fd.go`
  `devAddrSetFuncs`; `vfio_fd.go`

## Device save/restore and host mappings

Host devices can change across restore; most proxy state is `nosave` (adds
to probes.md, "Save/restore").
- Ask: is the ABI map (`nosave`) rebuilt in `afterLoad`?
- Ask: is each host minor, GPU ID, or IOMMU group translated in every
  handler, in both directions? Is the remap saved when no device FD is open?
- Ask: are runtime-only references (closers, registered-file references,
  pins whose ledger is `nosave`) balanced across save and load? If not,
  does `beforeSave` reject the checkpoint? Ask for a test that saves and
  loads in both traversal orders with a fake host FD (memfd), then closes
  the last guest FD and checks that `Release` runs.
- Ask: does `beforeSave`, or any repopulate or `MAP_FIXED` remap, unmap a
  host device mapping? That runs the driver's close handler: a managed UVM
  range loses its data, an RDMA mapping breaks. Cover every host device
  mapping (`GenericProxyDeviceConfigureMMap`), not only `NvidiaDeviceFD`.
- Ask: can the workload make `beforeSave` fail every time (send a device FD
  to another container, let the opener exit)? Save such an FD as dead.
- Ask: (Adds to probes.md, "Restore on a different host".) With different
  minors, does restore fail, not drop a grant at Info? Is a restore-only table derived from `version.go` or checked in
  `beforeSave`? Is an `isRestored()` branch correct and after validation?
- Anchors: `pkg/sentry/devices/nvproxy/save_restore.go` `beforeSave`
  `afterLoad` `DeviceRemappingFromContext` `openHostDevFileForRestore`;
  `pkg/sentry/devices/tpuproxy/vfio/save_restore.go`; `vfio/pci_device_fd.go`
  `isRestored`

## Host device opens

Authorize before the open (it runs the driver's open handler), and check
that the opened file is the device that was authorized.
- Ask: is the container's grant checked before the gofer or the Sentry
  opens the host node? Are configured roots absolute (runsc processes don't
  share a cwd), and is an empty flag value rejected in `Validate`?
- Ask: for a path under a root that another container owns (a driver
  container), is the opened FD checked with `Fstat` for `S_IFCHR` and the
  expected major and minor? `O_NOFOLLOW` covers only the last component.
- Anchors: `pkg/sentry/devices/nvproxy/nvproxy.go` `openHostDevFile`;
  `save_restore.go` `openHostDevFileForRestore`

## Containers, shared GPUs, and per-device cost

- Ask: on a shared GPU without MIG, does the forwarded control change
  per-GPU state that outlives the client (watchdog, clock locks)? Can it
  name objects of another client or nvproxy instance?
- Ask: does per-container state live with the container (its procfs mount,
  its device gofer)? Is it keyed by container instance, not name (a restart
  runs two instances with one name)? Is it released on teardown?
- Anchors: `pkg/sentry/devices/nvproxy/nvproxy.go` `Register`; `procfs.go`

## Test validity

- Per-ioctl unit tests: see `review.md`, "Not findings" (syscall tests
  don't run on GPU hosts). A GPU
  make target must load every image its test uses.
- The driver parity test skips each driver version whose source it can't
  get, so a green run can check nothing. Ask which versions it compared.
- Fakes must match requests the driver accepts. A build failure doesn't
  excuse a missing sample run. A copy of production rollback code hides
  regressions.
- Hold one lock per class (lockdep, checklocks). On arm64, hardcoded 4 KiB
  ranges can pass vacuously on 64 KiB pages.
- `arch.New(arch.AMD64)` panics on arm64; use `arch.Host`. Unit-test
  positives built on regular files break once the code checks for a
  character device.

## Environment matrix

- Platform: KVM cannot map device files into the Sentry
  (`MmapNoInternalFile`), so device mmaps that work on systrap fail on KVM.
  Fork: a driver mapping marked no-copy must not be inherited (`SetDontFork`).
- Driver: R535 vs 550+ handler sets; 580 vs 620. Cap sets: compute-only,
  utility-only, all, display, profiling, fabric-imex-mgmt. MIG vs shared GPU.
- Setup: nvidia-container-toolkit vs GKE, legacy hook, driver containers
  without `/dev/nvidiactl`, DirectFS vs lisafs device gofer.
- Host: PCI domains wider than 4 hex digits, GPUs outside `devices/pci*`
  (Hyper-V); RDMA needs host kernel 5.12+. A GPU CI host can mount `/tmp`
  `nodev`, so device nodes created there can't be opened.
- Arch: a seccomp rule that only arm64 needs must be gated on
  `runtime.GOARCH`, or amd64 sandboxes allow it too.

## Design rules

- Per-container device state lives with the container (its procfs mount), not in proxy globals.
- Reuse `simpleIoctlInfo`, `ctrlIoctlHasInfoList`, and `errUndefinedHandler` instead of new structs and handlers.
- Keep one table and derive the others (restore maps, procfs, test expectations) from it or from the ABI definitions.
- Removing a control or ioctl needs a real CUDA run: NVIDIA's user-mode
  driver calls the kernel ABI, so "undocumented" or "deprecated" is no
  evidence of non-use. Remove its constants too.
- Supported driver versions follow GKE. For a new driver with an equal
  ABI, point users to `--nvproxy-driver-version`, or add it with
  `addUnsupportedDriverABI` until it is tested.
- Don't expose extra host devices to the gofer unless they are needed. Don't keep compatibility code for driver branches that are being dropped.
