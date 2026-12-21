# gVisor probes: device proxies

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").

| Section | Lenses |
|---|---|
| Driver ABI and the version tree | correctness, catch-all, design |
| Capability gates and seccomp | correctness, catch-all, security, hardening |
| Copy-in, copy-out, and pointer substitution | correctness, catch-all, security |
| RM handles and object bookkeeping | correctness, catch-all, security, concurrency |
| Pins that outlive the driver's references | correctness, catch-all, security, concurrency |
| Device save/restore and host mappings | correctness, catch-all, security |
| Containers, shared GPUs, and per-device cost | correctness, catch-all, security, performance, design |
| Test validity | catch-all, tests |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## Driver ABI and the version tree

`version.go` is a tree: each node inherits its parent's ABI and adds one
driver release's changes. A wrong node exposes or hides an ioctl.
- Ask: which driver version first defines each new ioctl, class, or control?
  Is it registered there? If no node exists, add an "intermediate
  unqualified version" node, not `addDriverABI`.
- Ask: does a new node inherit from the right parent? A main-branch release
  inherits from a main-branch node, not from a release branch (570.148). A
  version with known driver security bugs is not a supported driver.
- Ask: does a later constructor rebuild a table from an old node? That
  drops the changes in between. Does a class stop at its architecture's last
  branch (Pascal after R580)? Is it allocatable at all?
- Ask: struct layout. Did the struct change in some version (`*_V545`
  types)? Do padding and alignment match? Does `simpleIoctlInfo` name the
  array entry struct too (the parity test does not recurse into arrays)?
- Ask: does a parameter carry an FD? Translate it as `ctrlHasFrontendFD` and
  `rmAllocEventOSEvent` do, with the field's kernel-level direction. Reject
  modes that map memory into the Sentry address space.
- Anchors: `pkg/sentry/devices/nvproxy/version.go` `addDriverABI`
  `addUnsupportedDriverABI` `simpleIoctlInfo`;
  `nvproxy_driver_parity_test.go` `flattenDriverStruct`;
  `pkg/abi/nvgpu/ctrl.go`, `pkg/abi/nvgpu/classes.go`
- Seen in: #11799, #12817, #14751, #17018, #18087, #18630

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
- Ask: is a length from the parameters bounded before the Sentry allocates?
  It also sizes a host kernel allocation. Use the driver's limit
  (`RMAPI_PARAM_COPY_MAX_PARAMS_SIZE`) and its status
  (`NV_ERR_INVALID_ARGUMENT`). Size scratch buffers from bytes really copied.
- Anchors: `pkg/sentry/devices/nvproxy/nvconf/caps.go`; `seccomp_filters.go`
  `compUtil` `Filters`; `uvm.go` `uvmIoctlSimple`;
  `pkg/sentry/devices/rdmaproxy/ioctl.go` `maxNumAttrs`
- Seen in: #15736, #16643, #18630, #13644, #18087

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
- Seen in: #17259, #15761, #18589, #18657, #15741, #13101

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
  progress, which records are still true?
- Anchors: `pkg/sentry/devices/nvproxy/object.go` `getClientWithLock`
  `rootClient` `objAdd` `objAddDep` `objFree` `objDup` `miscObject`
- Seen in: #18387, #18656, #18684, #17314, #18359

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
- Seen in: #15741, #18387, #18589, #17804, #18388

## Device save/restore and host mappings

Host devices can change across restore; most proxy state is `nosave` (adds
to probes.md, "Save/restore").
- Ask: is each `nosave` field rebuilt in `afterLoad` (a nil ABI map)?
- Ask: is each host minor, GPU ID, or IOMMU group translated in every
  handler, in both directions? Is the remap saved when no device FD is open?
- Ask: are runtime-only references (closers, registered-file references,
  pins whose ledger is `nosave`) balanced across save and load? If not,
  does `beforeSave` reject the checkpoint?
- Ask: does `beforeSave`, or any repopulate or `MAP_FIXED` remap, unmap a
  host device mapping? That runs the driver's close handler: a managed UVM
  range loses its data, an RDMA mapping breaks. Cover every host device
  mapping (`GenericProxyDeviceConfigureMMap`), not only `NvidiaDeviceFD`.
- Anchors: `pkg/sentry/devices/nvproxy/save_restore.go` `beforeSave`
  `afterLoad` `DeviceRemappingFromContext`;
  `pkg/sentry/devices/tpuproxy/vfio/save_restore.go`
- Seen in: #9650, #14159, #18182, #18303, #18388, #15903

## Containers, shared GPUs, and per-device cost

- Ask: on a shared GPU without MIG, does the forwarded control change
  per-GPU state that outlives the client (watchdog, clock locks)? Can it
  name objects of another client or nvproxy instance?
- Ask: does per-container state live with the container (its procfs mount,
  its device gofer)? Is it keyed by container instance, not name (a restart
  runs two instances with one name)? Is it released on teardown?
- Ask: does a field or padding grow a per-channel struct? `Register` makes
  one `openOnlyDevice` per IMEX channel (2,048 by default), and checkpoints
  save each one. Does a small per-request scan allocate a map?
- Anchors: `pkg/sentry/devices/nvproxy/nvproxy.go` `Register`;
  `open_only.go` `openOnlyDevice`; `procfs.go`
- Seen in: #15736, #17746, #17745, #18684, #17314, #18169

## Test validity

- Per-ioctl unit tests: see `review.md`, "Not findings" (syscall tests
  don't run on GPU hosts). A GPU
  make target must load every image its test uses. (#14069, #17745, #18344)
- Fakes must match requests the driver accepts; a build failure is not a
  sample waiver; a copy of production rollback code hides regressions.
  (#18081, #18344, #18387)
- Hold one lock per class (lockdep, checklocks). On arm64, hardcoded 4 KiB
  ranges can pass vacuously on 64 KiB pages. (#18684, #18389)

## Environment matrix

- Platform: KVM cannot map device files into the Sentry
  (`MmapNoInternalFile`), so device mmaps that work on systrap fail on KVM.
  Fork: a driver mapping marked no-copy must not be inherited (`SetDontFork`).
- Driver: R535 vs 550+ handler sets; 580 vs 620. Cap sets: compute-only,
  utility-only, all, display, profiling, fabric-imex-mgmt. MIG vs shared GPU.
- Setup: nvidia-container-toolkit vs GKE, legacy hook, driver containers
  without `/dev/nvidiactl`, DirectFS vs lisafs device gofer.
- Host: PCI domains wider than 4 hex digits, GPUs outside `devices/pci*`
  (Hyper-V); RDMA needs host kernel 5.12+.

## Design rules

- Per-container device state lives with the container (its procfs mount), not in proxy globals. (#17745)
- One collector with an optional sub-struct, not a second mode; rename a package when its content changes. (#17766)
- Reuse `simpleIoctlInfo`, `ctrlIoctlHasInfoList`, and `errUndefinedHandler` instead of new structs and handlers. (#11321, #14711, #16418)
- Keep `_unsafe.go` minimal; keep each buffer's copy next to its pointer swap. (#16418)
- Don't expose extra host devices to the gofer unless they are needed. Don't keep compatibility code for driver branches that are being dropped. (#12945, #15741)
