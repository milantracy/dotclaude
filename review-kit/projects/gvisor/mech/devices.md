# gVisor mechanism map: device proxies (nvproxy, tpuproxy, rdmaproxy, tundev)

Reference: read one `##` section, not the file (`review.md`, "Mechanism
probes"). Written against gVisor at `55fa800150`, rechecked at
`3b64c3b400`; some lines were corrected on 2026-12-23. The recheck missed
errors, so other lines can still be wrong or stale. Confirm a fact in the
code before a finding rests on it, and cite the code, not this file.

Paths are under `pkg/sentry/devices/` unless they start at the repository
root.

## Core objects and ownership

- `nvproxy` (`nvproxy/nvproxy.go`): one per sandbox. `Register` builds it and
  registers it as the `vfs.Device` for every `/dev/nvidia#` minor, nvidiactl,
  nvidia-uvm(-tools), nvidia-caps and IMEX channels. It is found again via
  `nvproxyFromVFS` (the nvidiactl device). It holds `abi` (nosave),
  `frontendFDs`, `clients map[Handle]*rootClient`, and `capsEnabled`.
- `frontendFD` (`frontend.go`): opened by `frontendDevice.Open` →
  `openHostDevFile` (dev gofer `OpenAt`, or `openat(-1,"/dev/..",O_NOFOLLOW)`).
  It owns `hostFD` through `memmapFile` (`frontendFDMemmapFile`, an
  `fsutil.MmapFileRefs`). `Release` does not close hostFD. It hands
  `fd.clients` to `memmapFile.clients` and calls `MappableRelease`.
  `frontendFDMemmapFile.Close` runs when the last mapping goes: it munmaps
  `mmapInternal`, closes hostFD, then `objFree(client, client.handle)` for
  each owned client. This copies the driver's free-on-last-close behavior.
- `rootClient` (`object.go`): an objectImpl for NV01_ROOT_CLIENT. It is
  created only in `rmAllocRootClient`, which inserts it into `nvp.clients`
  and `fd.clients` under `clientsMu`, then calls `objAdd` under `objsMu`.
  `resources map[Handle]*object` is the per-client object table.
  `rootClient.Release` sets `released` and deletes from `fd.clients` and
  `nvp.clients[c.handle]`. That delete is unconditional: it does not check
  `nvp.clients[h]==c`.
- `object` + `objectImpl` (`object.go`): `objAdd` sets immutable fields.
  `deps`/`rdeps` mirror the driver's parent and `refAddDependant` edges.
  Impls:
  - `rmAllocObject`: savable; keeps `capturedRmAllocParams` for restore.
  - `rootClient`.
  - `miscObject`: not savable, owns nothing. Used by dup, CONTEXT_DMA2,
    ALLOC_MEMORY, VID_HEAP, event buffer, OS event, IMEX/MNCC.
  - `osDescMem`: owns the `appMirror` pin.
- `appMirror` (`frontend.go`): `mm.PinnedRange`s plus an optional Sentry
  mmap. It is made by `mirrorAppRange` and freed by `appMirror.release`
  (munmap + `mm.Unpin`). Owners: `osDescMem` (its Release returns a deferred
  func) and `uvmToolsFD.mirrors` (released after hostFD close in
  `uvmToolsFD.Release`).
- `dmaBufFDWrapper` (`frontend.go`): wraps the host dma-buf FD from
  NV_ESC_EXPORT_TO_DMABUF_FD. It owns the FD through
  `fsutil.MmapNoInternalFile` and implements `vfs.DMABufProvider` for
  rdmaproxy.
- `uvmFD` (`uvm.go`): its host FD is in `fsutil.MmapPreciseFile` with
  `RequireAddrEqualsFileOffset` (app VA == file offset).
- tpuproxy: `tpuproxy`/`tpuDevice` (`vfio/vfio.go`), plus `vfioFD`,
  `tpuFD` and `pciDeviceFD`. `vfioFD.devAddrSet` (nosave,
  `+checklocks:mu`) maps IOVA → `mm.PinnedRange`. `accelFD` uses
  `accelDevice.devAddrSet` under `device.mu`.
- rdmaproxy: `uverbsFD` (`rdmaproxy.go`, not stateify) holds
  `pinnedResources{mrs, dmaBufs}` keyed by the kernel uverbs handle (u32).
  `Release` closes the host FD first, then `releaseAll`.
- Borrowed refs: each FD arg is resolved with `t.FDTable().Get(n)` +
  `defer DecRef` + type assert (`*frontendFD`, `*openOnlyFD`, `*uvmFD`,
  `*dmaBufFDWrapper`). Only the host FD number is forwarded, and no
  reference is kept past the ioctl.

## Locks

- Documented order (`nvproxy.go` package doc): `rootClient.objsMu` →
  `nvproxy.clientsMu`. `nvproxy.fdsMu` is listed separately, with no order
  relative to `objsMu`. `rootClient.Release` takes
  `clientsMu` while `objFree` holds `objsMu`, which matches the order.
  `rmAllocRootClient` takes clientsMu, unlocks, then takes objsMu.
- `getClientWithLock`: RLock clientsMu → lookup → RUnlock → `objsMu.Lock` →
  re-check `released`. The caller must keep objsMu across the host ioctl
  and the bookkeeping.
- `getClientsWithLock` (dup): it takes two `objsMu` in numeric handle
  order. Both are the same lockdep class (`objs_mutex` in `nvproxy/BUILD`,
  with no nested-lock variant).
- `frontendFDMemmapFile.mmapMu` (`frontendMmapMutex`) guards `mmapLength`,
  `mmapInternal` and `memType`. `MapInternal` takes it, so it is also taken
  from MM fault paths. Today `rmMapMemory` and `rmAllocMemorySystem` hold it
  (via defer) across guest `CopyOut`. That is safe only because
  `mmapLength==0` was checked first, so no mapping of that FD exists yet.
- `objsMu` is held across guest copy-out in `ctrlDebugWriteMemory` (`defer
  unlock`). `rmControlInvoke` also copies the NVOS54 header out under the
  caller's lock.
- Not under nvproxy locks: `objectImpl.Release` returns a func that runs
  after unlock (`osDescMem` unpin takes MM locks). `objFree` panics on
  recursion (`objsFreeList` non-empty).
- tpuproxy: `tpuDevice.mu` → `tpuproxy.mu` (comments in
  `findTPUDeviceByHostNum`, `forEachTPUDevice`). `vfioFD.mu` guards
  `devAddrSet`. In `iommuMapDma`, VFIO_IOMMU_MAP_DMA runs before taking
  `fd.mu`. In `iommuUnmapDma`, the host unmap and `unpinRange` take the lock
  separately. The gasket map/unmap in `accel/gasket_ioctl.go` does the same.
- rdmaproxy: `pinnedResources.mu` covers only the map operations.
  `releaseAll` swaps the maps out under the lock and releases outside it.
- Beyond guest `ioctl(2)`, `capSetUsage.record` is `+checkescape`.

## Contracts

- `objectImpl.Release`: "Precondition: client.objsMu must be locked." It
  "may return a function that should be called after nvproxy locks are
  released."
- `objAdd`/`objAddDep`/`objFree`/`getObject`: "client.objsMu must be
  locked". `objDup`: both clients locked. `objAdd` with a NULL handle logs a
  traceback and records nothing. An unknown parent or dep is logged and
  skipped.
- `getClientWithLock`: "rootClient.objsMu is locked, if client is non-nil;
  call the returned unlock". On nil, the handler must return
  `frontendFailWithStatus(..., NV_ERR_INVALID_CLIENT)` (or
  `rmAllocFailWithStatus`) and must restore swapped fields first (see
  `rmAllocMemorySystem` and `rmAllocOSDescriptor`). The lookup is in the
  sandbox-wide `nvp.clients`. It does not check that the calling FD owns
  the client (`fd.clients`). The driver makes that check, so a call that
  nvproxy answers without the driver must repeat it.
- `NV_ESC_REGISTER_FD` (`frontendRegisterFD`) only swaps `CtlFD` for the
  host FD and forwards. nvproxy records no registration:
  `rmAllocRootClient` puts the client in the issuing file's `fd.clients`.
  Maintainers report that the driver keeps the control file alive while
  the registered file is open, and that a client allocated on the
  registered file belongs to the control file. So bookkeeping keyed on the
  issuing file can free a client that the driver still holds.
- UVM channels: `UVM_REGISTER_CHANNEL` translates the frontend FD
  (`uvmIoctlHasFrontendFD`). `UVM_UNREGISTER_CHANNEL` stays
  `uvmIoctlSimple` in both layouts. The driver finds the registration by
  the handle pair in the calling UVM file's VA space, also after the RM
  client is freed, so a live-client check on unregister leaves the channel
  registered. Check ownership on register only.
- `nvgpu.NVOS32_PARAMETERS.Data` is a `[144]byte` union. Only the largest
  member sets the struct size, so a driver change to a smaller member
  needs no nvproxy change.
- `fsutil.MmapFileRefs.Closer` runs after `MappableRelease` and after the
  last page reference drops. A range reference (a mapping, `mm.Pin`)
  outlives the munmap and the last VFS FD, so host cleanup belongs in
  `Close`, not in `MappableRelease`.
- `Register` rewrites `ModifyDeviceFiles: 1` to `0` in the sandbox's
  `/proc/driver/nvidia/params`.
- Handler error channels (`handlers.go`):
  - An `errHandler` (`errUndefinedHandler`, `errMissingCapability`) becomes
    EINVAL for frontend and UVM ioctls.
  - For a control it becomes status `NV_ERR_NOT_SUPPORTED` with only the
    header copied out (`rmControl`).
  - For an alloc it becomes `NV_ERR_INVALID_CLASS`, returning 0 and
    discarding copy-out errors (`rmAlloc`).
  - The driver's errors arrive as NvStatus in the params with ioctl rc 0.
    Sentry-side rejections should use the same channel
    (`frontendFailWithStatus`) when the driver would.
- `rmapiParamsSizeCheck`: numElems==0 → false; product ≤
  `RMAPI_PARAM_COPY_MAX_PARAMS_SIZE`, computed in u64. Failure →
  `NV_ERR_INVALID_ARGUMENT` via status (most callers). `ctrlDevFIFOGetChannelList`
  and `rmIdleChannels` return EINVAL instead.
- `rmControlSimple`: `ParamsSize==0` requires `Params==0`. It caps at
  `RMAPI_PARAM_COPY_MAX_PARAMS_SIZE`.
- `rmAllocSimpleParams`: "The driver derives the alloc param size from the
  class and ignores ... ParamsSize". Its copy-in uses a fixed struct size.
- `rmAllocInvoke`: it always forwards an NVOS64-sized request
  (`fi.ioctlParamsSize = SizeofNVOS64Parameters`). It calls `addObjLocked`
  only if `err==nil && Status==NV_OK`, before any copy-out.
- `frontendIoctlXfer`: the inner cmd may not be XFER. The inner size must be
  `< 1<<IOC_SIZEBITS`. The inner handler re-runs the cap check and its own
  size check.
- `DriverVersion.IsGreaterThan` returns true on equality
  (`nvconf/version.go`; see `dmaBufMmapDontFork`).
- `Register`: "the returned DeviceInfo must not be mutated."
- rdmaproxy registers only when the host uverbs ABI version equals
  `expectedUverbsABIVersion` (6).
- rdmaproxy: `lookupSchema(obj, method)==nil` → EPROTONOSUPPORT. Also
  `hdr.NumAttrs > maxNumAttrs (64)` → EINVAL, and `hdr.Length` must equal
  the int-computed size (`handleRDMAVerbsIoctl`).

## Lifecycles

- Driver version ABI: `Init` (`abisOnce`) fills `abis`.
  - Each node is `addDriverABI`/`addDriverABIWithChecksums` (supported) or
    `addUnsupportedDriverABI`, with a lazy `cons`. A child's `cons` calls the
    parent's `cons()` (fresh maps) and mutates them, and it chains `getInfo`
    via `prevGetInfo`. A pass-through node reuses the parent func
    (`v535_113_01 := addUnsupportedDriverABI(..., v535_104_05)`).
  - Branches are explicit. `v575_51_02` derives from `v570_133_20`, not
    `v570_195_03`. `v590_44_01` derives from `v580_105_08`. `v610_43_02`
    derives from `v595_71_05`.
  - Removals use `delete(abi.controlCmd/uvmIoctl, ...)` plus `delete` in
    getInfo.
  - `Register` rejects `!supported` unless `AllowUnsupportedDriver`.
- Client and object: `rmAllocRootClient` → objects via `objAdd` →
  `rmFree` → `objFree`. `objFree` frees dependents first
  (`prependFreedLockedRecursive`), runs `Release`, and drops map entries.
  Final close goes through `frontendFDMemmapFile.Close`. Freeing an unknown
  handle is an INFO-level no-op, which matches RS_COMPATABILITY_MODE.
- Frontend mmap context: NV_ESC_RM_MAP_MEMORY or ALLOC_MEMORY(SYSTEM) on an
  FD with `mmapLength==0` sets `mmapLength`/`memType`. Reuse →
  EINVAL. `MapInternal` lazily mmaps hostFD at offset 0 with full
  `mmapLength`, because the driver needs pgoff 0. `ConfigureMMap` uses
  `vfs.GenericProxyDeviceConfigureMMap`, which maps at app mmap time.
- UVM: `uvmInitialize` always ORs `UVM_INIT_FLAGS_MULTI_PROCESS_SHARING_MODE`
  and hides it on copy-out. `multiProcessSharingAdded` (nosave) makes
  `uvmMMInitialize` turn `NV_WARN_NOTHING_TO_DO` into `NV_OK`.
- dma-buf: FD == -1 creates and installs a wrapper. If copy-out then fails,
  the handler does `FDTable().Remove` + DecRef. FD >= 0 is translated through
  `*dmaBufFDWrapper` and the app FD is restored.
- TPU vfio FD: live → `beforeSave` calls `Release` and sets `hostFD=-1`
  ("restored" mode: ioctls return 0, Readiness 0) → `afterLoad` reopens.

## Save/restore

- `nvproxy.beforeSave`: if any object's impl is not
  `restorableObjectImpl`, it panics. `pkg/state` `safely` turns that into a
  save error, so the checkpoint fails. Only `rmAllocObject` and `rootClient`
  implement `Restore`. Any live `miscObject` or `osDescMem` (dup, OS
  descriptor, ALLOC_MEMORY, event, IMEX) blocks checkpoint.
  `uvmToolsFD.beforeSave` panics if `mirrors` is non-empty.
- `nvproxy.afterLoad`:
  1. `Init()` and rebuild `abi` from `nvp.version`.
  2. If `DeviceRemappingFromContext` is set, remap `fd.dev` by minor and
     rewrite `NV0080_ALLOC_PARAMETERS.DeviceID` inside saved
     `rmAllocObject.params`.
  3. `fd.load` reopens each frontend host FD via
     `openHostDevFileForRestore` (uses the saved `containerName`; panics on
     failure).
  4. Topo-sort over `deps` and `Restore()` each object, replaying the saved
     NVOS64. Root clients pass the handle in `HRoot`.
- nosave state that is not rebuilt:
  - `frontendFDMemmapFile.mmapLength/mmapInternal/memType`: restored FDs
    have no mmap context.
  - `uvmFD.multiProcessSharingAdded`, and the UVM host FD is reopened
    without UVM_INITIALIZE.
  - `capSetsUsed`.
  - Locks.
- Remap metadata: `runsc/boot/nvproxy.go` `setNvproxyDeviceRemapMetadata`
  saves IDs only if `AnyFrontendDevicesOpen` (fdsMu). `CheckDevicesRemappable`
  needs identical PCI IDs and `SubDeviceInstance==0`. `MakeDeviceRemapping`
  pairs old and new IDs by sorted minor. Restore context:
  `prepareNvproxyRestoreContextLocked` → `CtxDeviceRemapping`.
- tpuproxy (`vfio/save_restore.go`): `vfioFD`/`tpuFD`/`pciDeviceFD.beforeSave`
  call `Release`, which is destructive. It unpins `devAddrSet`, closes the
  host FD, and untracks. If save later fails, or with leave-running, the TPU
  FDs stay dead. The save order of container, group, and device FDs is not
  fixed, so a reference that one hook drops may already be encoded in
  another object's saved refcount. `tpuDevice.afterLoad` maps `hostNum` via
  `TPUDeviceRemapping`, or sets `unmappedHostNum`. `tpuFD.afterLoad` panics
  without a remapping.
- rdmaproxy types have no `+stateify`, so RDMA FDs are not checkpointable.
- GPU checkpoint expects `cuda-checkpoint` (`controlapi` `CudaCheckpointPath`,
  parallel unless `CudaCheckpointSequential`) to free driver objects first.
  So `beforeSave` normally finds no live object that can't be restored,
  and nvproxy save order does not matter for that case.

## Trust boundaries

- Guest ioctl args: the cmd number is guest-chosen.
  - Frontend handlers must check `fi.ioctlParamsSize`. XFER lets the guest
    pick the (nr, size) pair, and the forwarded cmd is
    `frontendIoctlCmd(fi.nr, fi.ioctlParamsSize)`.
  - The seccomp rule (`frontendIoctlFilters`) matches the exact size, or
    `MaskedEqual(notIocSizeMask)` for variable-size commands.
  - UVM cmds have no size; `uvmIoctlSimple` relies on the fixed `Params`
    type.
- Guest pointers and FDs in params: every P64 the driver dereferences must be
  swapped for Sentry memory (`p64FromPtr` + `runtime.KeepAlive`), forced to
  0 (`ctrlGpuGetIDInfo` SzName), or rejected
  (`ctrlSubdevFIFODisableChannels`). Guest memory is copied once into Sentry
  buffers, so the driver never double-fetches guest memory. Every FD is
  translated via a typed FDTable lookup. The cgroup FD is validated with
  `GetCgroup2NodeFromFD` and replaced by CURRENT_PROCESS.
- Sizes that drive Sentry allocation: `rmapiParamsSizeCheck`,
  `debugMemoryMaxLength` (1 GiB), the NVENC `MAX_BUFFER_ENTRIES` cap,
  `NV0000_..._V2_MAX_STRING_SIZE` clamp, and P2P `gpuCount²` bound. rdmaproxy
  uses `maxNumAttrs`. accel checks `PageTableIndex < NumberOfTPUV4*PageTables`
  and `CheckIORange`.
- Pinning: `pinOSDescriptor` validates page alignment, `limit+1` overflow,
  `PageRoundUp` and `ToRange` before `MemoryManager().Pin`. Write access
  comes from the flags (`NVOS02_FLAGS_ALLOC_USER_READ_ONLY`, `NVOS32_ATTR2_PROTECTION_USER`).
  `ctrlDebugWriteMemory` allows writes only to an `osDescMem` with
  `pinnedWritable` or a whitelisted memory class.
- Host driver output: driver status is copied back verbatim. Handles the
  driver returns (`HObjectNew`, `HMemory` when driver-generated) are
  recorded. `rmAllocOSDescriptor` rejects NULL `HObjectNew` up front,
  because a driver-generated handle could not be tracked.
- Capability gate: `*.handle()` checks `capSet & nvp.capsEnabled`. Both
  `capsEnabled` and `Filters(opt.NVProxyCaps)` use
  `specutils.NVProxyDriverCapsAllowed` (sandbox-wide, `runsc/boot/loader.go`,
  `runsc/boot/vfs.go` `nvproxyRegisterDevices`), not the per-container env.
- Host device opens: through the dev gofer (`runsc/cmd/gofer.go`,
  `devGoferConf.CharDevicePolicy = CharDevPassthrough`) or `openat` with
  `O_NOFOLLOW`. Only `O_ACCMODE` bits are forwarded.
- **tundev**: `TUNSETIFF` checks `CAP_NET_ADMIN` in the task netns.
  `TUNSETPERSIST` has no cap check. `Write` bounds by
  `device.MaxWriteSize()`.

## Trace recipes

**New/changed driver version node (`version.go`)**
1. Find the parent: the real upstream commit ancestor. A release-branch
   version gets an `addUnsupportedDriverABI` branch-point node. Check the
   `abi := vX()` parent call and that no later node calls an older
   constructor and skips the deltas in between.
2. For each struct change, the `_V<ver>` type in `pkg/abi/nvgpu` goes in
   at the version that introduced it. The handler swap
   (`rmAllocChannelV610`-style) and the getInfo entry change together.
3. Every `abi.X[...] =` / `delete` needs a matching `info.XInfos` line in
   the chained `getInfo` (`TestABIStructNamesInSync` checks only counts and
   keys). With `simpleIoctlInfo` (Type nil), the parity test runs only
   `checkSimpleRecord`. The array-entry struct must be listed explicitly
   (see the NVENC entry).
4. Checksums: `addDriverABI` with x86/arm64 hashes or `ChecksumNoDriver`.
   Run `TestDriverChecksums` and `TestAllSupportedHashesPresent`.

**New frontend ioctl (NV_ESC_*)**
1. Handler in `frontend.go` checks `fi.ioctlParamsSize == SizeofX`
   (reachable via XFER with any size).
2. Add the `feHandler(..., caps)` entry in the right version node. Add a
   seccomp rule in `frontendIoctlFilters` with the same caps, or a superset.
   `TestFilterCapabilities` compares only the number of rules for each
   capability set, not the rules per NR, so check the pair by hand. Add to
   `nonForwardedFrontendIoctls` if it is not forwarded.
3. Swap pointers and FDs; restore them before every copy-out, including
   error paths.

**New control command (NV_ESC_RM_CONTROL)**
1. Seccomp is not involved: every control rides NV_ESC_RM_CONTROL (filter
   and feHandler: `compUtil`). The control's cap mask can only narrow it.
   So a CapGraphics- or CapProfiling-only control is unreachable unless
   compute or utility is enabled.
2. "Simple" needs no P64 field, no FD, and no handle nvproxy tracks.
   Otherwise write a typed handler. Check `SizeBytes() == ParamsSize`,
   bound every count with `rmapiParamsSizeCheck`, and copy the outer header
   via `rmControlInvoke`.
3. If the driver adds or frees object edges (`refAddDependant`), take
   `getClientWithLock(HClient)` across the invoke. Note that
   `rmControlInvoke` copies the NVOS54 header out before returning, so
   recording on `err==nil` skips the record when that copy-out faults
   (`ctrlRegisterVASpace` → `objAddDep`).

**New allocation class (NV_ESC_RM_ALLOC)**
1. Read the driver constructor for `refAddDependant`/`sessionAddDependant`.
   Every dependency handle goes into the `objAdd(..., parent, deps...)`
   variadic (`rmAllocChannel`, `rmAllocEventBuffer`).
2. Embedded FDs or pointers need a custom handler (`rmAllocEventOSEvent`,
   `rmAllocIMEXSession`, `rmAllocMulticastFabric`). Restore them before
   `allocParams.CopyOut`.
3. Impl choice: `newRmAllocObject` (restorable; params replayed on
   restore, so the captured params must be valid on a fresh host) vs
   `miscObject` (blocks checkpoint while live).
4. Cap mask: feHandler for RM_ALLOC is `compUtil`, same as for controls.

**New pin or host DMA mapping**
1. List the host-side holders (dup = `miscObject` with no pin, export,
   dma-buf, UVM external mapping, VFIO map, uvm-tools tracker). The pin owner
   must outlive all of them.
2. Unpin only after host teardown succeeds. Models: `uvmToolsFD.Release`
   and `uverbsFD.Release` close the host FD first. Counter-examples:
   `vfioFD.iommuUnmapDma` returns `(0, nil)` on host error;
   `gasketUnmapBufferIoctl` removes the unrounded `DeviceAddress` range
   while map inserted a `PageRoundDown` one.
3. The ledger insert and remove must be under the same lock as the host
   call, or a concurrent map and unmap can desync (`iommuMapDma`).
4. Deferred unpin goes outside `objsMu` (an `objectImpl.Release` return
   func).

**New saved field / save path**
1. Is the field `nosave`? Then name where it is rebuilt (`nvproxy.afterLoad`,
   `fd.load`, `uvmFD.afterLoad`). A host FD is always rebuilt via
   `openHostDevFileForRestore(containerName)`.
2. A new objectImpl must implement `Restore`, or `beforeSave` fails the
   checkpoint. That is a guest-triggerable checkpoint DoS.
3. Device identifiers (minor, DeviceID, IOMMU group) go through
   `DeviceRemapping` / `TPUDeviceRemapping` in every place they are used.
4. Any `beforeSave` that tears down host state (tpuproxy) breaks
   leave-running and save failure.

**New lock or object-table access**
1. Check placement against objsMu → clientsMu (fdsMu has no documented order against them). No clientsMu → objsMu.
2. Any `delete(nvp.clients, h)` or `delete(resources, h)` needs an
   identity check, because the driver reuses handles. `rootClient.Release`
   currently lacks this: the close-path `objFree` in
   `frontendFDMemmapFile.Close` runs after `unix.Close(hostFD)`. A new client
   with the same handle can be inserted by `rmAllocRootClient` in between,
   and the old client's `Release` then deletes it.
3. No guest copy-in or copy-out under `mmapMu` when the target could be
   mapped from the same FD (`MapInternal` takes `mmapMu`).

**rdmaproxy new method**
1. Add a `schema.go` entry (HandleAttr, Dma kind, attribute directions).
   The schema, not guest data, decides how each attribute is interpreted.
2. Post-call bookkeeping only on `errno==0`. `addMR`/`addDMABufs` overwrite
   an existing handle without releasing it, so check for leaks.
3. A new host syscall needs `rdmaproxy/seccomp_filter.go`.
