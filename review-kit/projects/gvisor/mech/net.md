# gVisor mechanism map: networking (netstack, sockets, inet)

Reference: read one `##` section, not the file (`review.md`, "Mechanism
probes"). Written against gVisor at `55fa800150`, rechecked at
`3b64c3b400`; some lines were corrected on 2026-12-23. The recheck missed
errors, so other lines can still be wrong or stale. Confirm a fact in the
code before a finding rests on it, and cite the code, not this file.

Paths that start with `pkg/`, `runsc/`, `test/`, or `tools/` are from the
repository root. A shorter path (`vfs/mount.go`) is somewhere under `pkg/`; find it with Glob (`**/vfs/mount.go`).

## Core objects and ownership

- `stack.Stack` (`pkg/tcpip/stack/stack.go`). One per network namespace,
  wrapped by `netstack.Stack` (`pkg/sentry/socket/netstack/stack.go`, field
  `Stack *stack.Stack`) and held in `inet.Namespace.stack`
  (`pkg/sentry/inet/namespace.go`). `Namespace` refs are the nsfs inode refs
  (`Namespace.IncRef/DecRef`). `Namespace.Destroy` calls `inet.Stack.Destroy`.
  `netstack.Stack.Destroy` calls `Close`, then runs `Wait` asynchronously
  under `refs.CleanupSync`.
- `nic` (`stack/nic.go`). Owned by `Stack.nics` (under `s.mu`). Created by
  `CreateNICWithOptions` and removed by `removeNICLocked`. Removal is two
  phases: `nic.remove` disables the NIC and closes its network endpoints under
  locks, then returns a closure that runs `qDisc.Close`, `ep.Attach(nil)` and
  `ep.Close` with no netstack lock held. Callers must run that closure after
  `s.mu.Unlock()`, as `RemoveNIC`, `Wait` and `beforeSave` do.
- `PacketBuffer` (`stack/packet_buffer.go`). `NewPacketBuffer` starts at
  ref 1, and the creator owns that ref. The final `DecRef` runs `onRelease`,
  `buf.Release` and `pkPool.Put`.
  - `Clone` and `CloneToInbound` share payload bytes but have a new refcount,
    **no `onRelease`**, and copy `tuple`. `DeepCopyForForwarding` copies the
    bytes.
  - A borrowed packet is one passed to `HandlePacket`, `DeliverNetworkPacket`,
    `QueueingDiscipline.WritePacket` or `DeliverRawPacket` ("does NOT take
    ownership", `registration.go`). To keep it, the callee must take its own
    ref: UDP `p.pkt.IncRef()`, fifo `qd.queue.PushBack(pkt.IncRef())`, TCP
    `newIncomingSegment` makes `s.pkt = pkt.Clone()`.
  - `LinkWriter.WritePackets` *takes ownership* of the list.
  - `NewPacketBuffer` merges `opts.Payload` out of its own copy of the
    options. The caller's `Buffer` still names the views, so a caller-side
    `defer Release()` releases them twice. Hand ownership to the callee.
  - A view that shares its chunk (`sharesChunk`, after `Clone`) makes
    `Buffer.PullUp` copy the chunk. A caller that keeps its own clone across
    a synchronous inject (`tun` `Device.Write`) pays one copy per packet.
- `Route` (`stack/route.go`). `FindRoute` returns a referenced route. The
  caller must call `Release`, and `Acquire` adds a ref. The route holds an
  `AssignableAddressEndpoint` ref (`TryIncRef` in `route.go`).
  `tcp.Endpoint.route` and `network.Endpoint.connectedRoute` are
  `state:"nosave"`.
  - `FindRoute` tries `findLocalRouteRLocked` only when `handleLocal` is
    set. Embedders and tests with `HandleLocal: false` skip a check placed
    there.
  - `AcquireAssignedAddress(..., readOnly=true)` returns no reference. A
    `DecRef` after it consumes the route's or NIC's reference, and the
    panic comes later, at route cleanup.
- `tcp.Endpoint` (`transport/tcp/endpoint.go`). Lifetime is owned by the
  sentry `sock` (`sock.Endpoint`), and by the protocol for accepted or
  closing endpoints. Close and cleanup: `Close`, then `closeNoShutdownLocked`,
  then `cleanupLocked`, which releases ports and unregisters. Accepted
  endpoints are created by `listenContext.createConnectingEndpoint`.
- `sock` (`pkg/sentry/socket/netstack/netstack.go`). A VFS FD impl.
  `New()` takes `namespace.IncRef()`, and `Release` calls `Endpoint.Close`,
  waits out `SO_LINGER`, then calls `namespace.DecRef`.
- Unix sockets: `connectionedEndpoint` and `connectionlessEndpoint`
  (`pkg/sentry/socket/unix/transport`). SCM_RIGHTS lives in
  `ControlMessages.Rights`. `queue.Enqueue` takes the rights on success
  (`c.Rights.TransferRights()`), but **does not release them on error
  returns** (closed, too big, would block): the caller still owns them.
  It does release them on `discardEmpty`.
- `IPTables` (`stack/iptables.go`, with conntrack in `stack/conntrack.go`)
  and `NFTablesInterface`. `Stack.tables` and `Stack.nftables` are both
  `state:"nosave"`.

## Locks

Documented orders:
- `Stack.mu > routeMu` (`stack.go`). `beforeSave` shows the order
  `s.mu > nic.linkResQueue.mu > neigh.mu > entry.mu`. The
  `neighbor_entry.go` comment says dequeue is async because
  `linkResQueue.mu > entry.mu` would invert.
- `AddressableEndpointState.mu > addressState.mu`
  (`addressable_endpoint_state.go`). IPv6 has `mu > dad.mu`
  (`ipv6.go`).
- TCP: `e.mu` comes before `acceptMu`, `rcvQueueMu`, `sndQueueMu` and
  `lastErrorMu` (`endpoint.go`). `e.mu` is a
  `sync.CrossGoroutineMutex`: the listen goroutine locks it and handshake
  completion unlocks it, so checklocks is blind to it (look for
  `+checklocksforce` and `+checklocksignore` in `accept.go`).
- raw and packet: `endpoint.mu > rcvMu (> packetMmapMu)`
  (`transport/raw/endpoint.go`, `transport/packet/endpoint.go`).
  `network.Endpoint`: `mu > infoMu` (`transport/internal/network/endpoint.go`).
- Conntrack: `ConnTrack.mu` (read) `> bucket.mu`. Two buckets are locked in
  ascending index only (`conntrack.go`).
- Sentry: "netstack => mm" (`netstack.go`). Endpoint locks may be held
  while copying user memory, so mm must never call into netstack.
  - Link changes: `netstack.Stack.linkMu`, and two stacks are ordered by
    `Stack.id` (`lockSrcAndDst`, using `NestedLock(netstackLinkLockDeststack)`).
  - Unix connect: ordered by endpoint `id` (`BidirectionalConnect`, using
    `NestedLock(endpointLockHigherid)`).
  - Unix `connectionlessEndpoint.UnidirectionalConnect` reads the
    receiver's `readQueue` after `e.Unlock()`. It is safe only because
    `readQueue` never changes and `TryIncRef` checks its lifetime. Final
    `Close` excludes receives, not pathname connects in flight.
  - Netlink: per-netns mcast table lock `> Socket.mu` (`netlink/socket.go`).
  - nftables: writers hold `Stack.LockNFTablesUpdate`, edit a `DeepCopy`,
    and publish with `SetNFTables` (atomic pointer). Readers take no lock
    (`netlink/netfilter/protocol.go`).

Must NOT happen:
- Under `Stack.mu`: `LinkEndpoint.Attach(nil)`, `Wait()`, `qDisc.Close()`.
  The `Attach` doc says it "is called… without holding netstack locks, so
  it may wait for goroutines". fdbased `Attach(nil)` calls `e.Wait()`.
  `PausableLinkEndpoint`: "Callers of Pause must not hold a lock that
  inbound packet delivery can acquire."
- Under TCP `e.mu`: `e.ops.SetX()` for options whose handler calls
  `LockUser` (`OnDelayOptionSet`, `OnCorkOptionSet`). This is why
  `propagateInheritableOptionsLocked` uses `SetDelayOptionNoNotify`. Also
  `e.Close()`: `beforeSave` unlocks around it.
- In `tcp.Endpoint.Readiness`: taking `e.mu` ("deadlock in epoll
  implementation").
- Unix `Receiver.NotifyWriteSpace`, `NotifyStateChange` and
  `Sender.NotifyDataReady`: "must not be called while holding any endpoint
  locks" (`pkg/sentry/socket/unix/transport/unix.go`).
- `PacketBuffer.DecRef` can run `onRelease`. For datagram sockets that takes
  `sendBufferSizeInUseMu` and calls `waiterQueue.Notify`
  (`internal/network/endpoint.go`). So a final DecRef under a link,
  qdisc or neighbor lock runs socket wakeups under that lock.

## Contracts

- `LinkWriter.WritePackets`: "takes ownership of the PacketBufferList…not
  safe to use…after". It "Must not be called with an empty list"
  (`registration.go`).
- `TransportDispatcher.DeliverRawPacket`: "does NOT take ownership of the
  packet buffer."
- `PacketEndpoint.HandlePacket`: "should treat packet as immutable and should
  copy it before modification."
- `NetworkDispatcher.DeliverNetworkPacket`: "link header must be populated."
  `DeliverTransportPacket`: "pkt.NetworkHeader must be set".
- `NetworkLinkEndpoint.Wait`: "will not block if the endpoint hasn't started
  any goroutines yet". `SetOnCloseAction`: used to destroy the device on
  close. `Stack.Restore` re-sets it to `RemoveNIC(id)` for preserved NICs.
- `PausableLinkEndpoint` (`registration.go`): Pause "blocks until the
  workers…have exited". Pause and Resume "are both idempotent" (veth pairs
  share workers). Implementers today: `link/veth` and `link/nested` only.
  **fdbased is not pausable**, so during a live checkpoint TCP drops input
  through `segmentQueue.freeze`.
- `tcpip.Endpoint.Write` (`tcpip.go`): "Only stream (TCP) Endpoints may
  return partial writes"; if n > 0, no error. `Read`: no block, return
  `ErrWouldBlock`.
- `RestoredEndpoint.Restore`: "must be called after all indirect
  dependencies…restored". `Stack.Restore`: "after the entire system has been
  restored".
- `socket.Socket.SetSockOpt(…, opt []byte)`: `opt` is `t.CopyScratchBuffer(optLen)`
  (`sys_socket.go`). It has len == optLen but **cap 144**
  (`copyScratchBufferLen`), so `opt[:N]` with N > len silently reads bytes
  from an earlier syscall. `GetSockOpt` returns a `Marshallable`, and the
  syscall writes `v.SizeBytes()` to optlen and copies `min(optLen, size)`
  (`sys_socket.go`).
- `transport.queue.Enqueue`: a `notify` return means the caller must notify
  `readerWaiters`.
- `Stack.Close`: "Endpoints created or modified during this call may not get
  closed."
- fdbased `Options.ClosedFunc`: the doc says "peer closes", but
  `dispatchLoop` calls it on every exit, detach included. Callers must read
  it as "endpoint done".
- `rawfile.BlockingReadvUntilStopped` reads the socket first and polls the
  stop eventfd only after `EWOULDBLOCK`. A packet already queued is
  delivered after a stop.
- `BridgeEndpoint.WritePackets` returns `len(pkts), nil` whatever the ports
  return, so "stop at the first write error" never triggers on a bridge.
- `NetworkEndpoint.MTU()` is the network MTU (link MTU minus the network
  header). `NetworkLinkEndpoint.MTU()` is the link MTU.
- `header.IPv4.FragmentOffset()` returns bytes (already shifted by 3), not
  8-byte units.
- ipv4 returns the don't-fragment `EMSGSIZE` only for
  `IsForwardedPacket`. Without that gate, every local UDP datagram above
  the MTU fails instead of being fragmented.
- `PacketBuffer.GROSegmentSize`: fdbased dispatchers set it from the
  virtio-net header (0 without one, as with `--gso=false`), and gVisor GRO
  sets it when it merges. GRO does not merge a packet that already has it.
  `SegmentCoalescedTCP` refuses sizes below `header.TCPMinimumMSS`.
  `measureRcvMSS` reads it: a receive path that drops it makes coalesced
  segments wait for the delayed ACK.
- `SocketOptionsHandler.OnSetReceiveBufferSize(v, set)`: the handler calls
  `set` once under its own lock. Storing the size elsewhere too publishes
  one resize twice.
- `VFSPipeFD.CopyOutFrom` can return n > 0 with `ErrWouldBlock` (splice into
  a nearly full pipe). A socket read must not read every `ErrWouldBlock` as
  "no data".
- `EventRegister` can fail (host epoll watch limit on a host-backed
  socket). In `unix/unix.go`, `blockingAccept` checks it; the blocking send
  and receive loops do not.

## Lifecycles and state machines

- TCP `EndpointState` (`endpoint.go`): the Linux states, plus internal
  `StateInitial`, `StateBound`, `StateConnecting` and `StateError`.
  - Set only through `setEndpointState`, which also updates
    `CurrentEstablished` and `CurrentConnected`. Restore code writes
    `e.state.Store` directly and skips those counters.
  - Readers that hold no lock see the atomic `state`, so `Readiness` and
    `sock.State` can see a mid-transition state.
  - Packets arrive through `dispatcher.queuePacket`, then
    `segmentQueue.enqueue`. If the user holds `e.mu` (`ownedByUser`), the
    segment stays queued and `UnlockUser` hands off to `processor.queueEndpoint`.
    A new path that drops `e.mu` without `UnlockUser` strands segments.
- Passive open has two paths that must stay in sync:
  - `startHandshake` (normal SYN).
  - The SYN-cookie branch of `handleListenSegment` (`accept.go`).
  Both run `createConnectingEndpoint`, `propagateInheritableOptionsLocked`,
  `reserveTupleLocked` and `RegisterTransportEndpoint`. `amss` from
  `createConnectingEndpoint` is computed before `userMSS` is inherited, and
  is recomputed only in `handshake.start`.
- NIC: `enable`, `disable` (under `enableDisableMu`), then `remove`.
  `Stack.Wait` removes every NIC, then calls each `NetworkLinkEndpoint.Wait`.
  - A NIC passes traffic only if it is admin-up (`adminDown`) and external
    networking is not paused (`externalNetworkingDisabled`). The two are
    separate states.
  - `ReplaceConfig` adds NICs to `s.nics` and sets `loopbackNIC`. Any other
    index kept beside `s.nics` goes stale there.
  - Netstack assigns the default loopback addresses when a loopback link
    goes up (`setUpLocked` → `addrconfInitAutoAddrs` → `addLoopbackAddrs` in
    `pkg/sentry/socket/netstack/stack.go`); any other link gets an IPv6
    link-local address. A new network namespace starts with its loopback
    down and without addresses (`CreateStack` in `runsc/boot/loader.go`).
    runsc configures only the loopback of the initial namespace at boot
    (`LoopbackLinks` in `runsc/boot/network.go`).
- TCP sender:
  - `walkSACK` marks a segment `acked` and takes a RACK sample when a SACK
    block covers its first byte, also when the block ends inside a GSO
    segment. An RTO calls `scoreboard.Reset` but does not clear
    `seg.acked`, and `walkSACK` has no window check of its own.
  - `detectTLPRecovery` runs in `handleRcvdSegment` before the check that
    drops ACKs above `SndNxt`. It also sets `FastRecovery.Last`, so
    "threshold already reduced" can't be read from it; check
    `state != tcpip.RTORecovery`.
  - `rackControl.update` trusts `TSEcr` when the option is present and
    non-zero, without checking `SendTSOk`.
  - `sendEmptyAck` sets `MaxSentAck` and disables `ackTimer`. A probe that
    the peer drops (`SND.UNA-1`) uses `sendAckProbe`, which does neither.
  - `sendSegment` increments `xmitCount` on every send, fast retransmits
    included. The RTO path closes the connection once `xmitCount >
    maxRetries`.
  - Nagle is Minshall's variant: a small segment waits only while an
    earlier small segment (`smallSegmentEnd`) is unacknowledged.
  - A nil `e.probe` is the cheap value: `probeSegmentLocked` then skips the
    state copy.
- A closed or TIME_WAIT endpoint that drains its queue
  (`tryDeliverSegmentFromClosedEndpoint`) looks only in the demuxer and
  resets what it doesn't find. A stack default handler
  (`SetTransportProtocolHandler`, a forwarder) never sees the segment.
- Neighbor entry: Incomplete, Reachable, Delay, Probe, and so on. Packets
  for an Incomplete entry wait in `linkResQueue`, up to
  `maxPendingPacketsPerResolution = 256` per next hop.
- conntrack `conn`: `finalizeOnce` and `finalizeResult`. The reaper is
  armed in `replaceTable` the first time a table is modified.
- `inet.Namespace`: `init(restore)`. Non-root namespaces get a new stack
  from `NetworkStackCreator.CreateStack`, or `CreateStackForRestore` after
  load.

## Save/restore

Save (`Kernel.SaveTo`, `kernel.go`):
- Only the root stack gets `SetRemoveConf(!resume)`, `Pause()`, and a
  deferred `Resume()`.
- `Stack.Pause` pauses pausable links first, then transport protocols.
  `tcp.protocol.Pause` stops restore probes and pauses the dispatcher.
- stateify hooks:
  - `Stack.beforeSave` copies routes for `preservedNICs`, moves the pending
    packets of Incomplete neighbors into `entry.mu.pendingPackets`, and,
    if `removeConf`, removes the non-preserved NICs.
  - `tcp.Endpoint.beforeSave` freezes `segmentQueue`. For a connected or
    handshaking endpoint, it acts only when `!GetAllowConnectedOnSave()` and
    the route lacks the S/R capability. Then, with `GetRemoveConf()` (resume
    false), it resets and closes the endpoint unless
    `AllowLiveTCPMigration()`; without it (resume true), it sets
    `terminateAtRestore`. It always calls `RegisterResumableEndpoint`.
  - UDP, ICMP, raw and packet `beforeSave` call `freeze()` and
    `RegisterResumableEndpoint`.
  - hostinet `Socket.beforeSave` records the listener's address, backlog,
    `SO_REUSEADDR`/`SO_REUSEPORT`, `IPV6_V6ONLY` and `SO_BINDTODEVICE` into
    `listenerState`. A new listener-relevant option must be added there.
- `Resume` (save, then continue): calls `Endpoint.Resume` (thaw),
  `protocol.Resume`, then pausable links' `Resume`.

Restore (`Kernel.LoadFrom`, `kernel.go`):
1. `state.Load` runs `afterLoad` hooks before `SetClocks`:
   - `Stack.afterLoad` calls `ensureRNG`.
   - `tcp.protocol.afterLoad` **regenerates `seqnumSecret` and
     `tsOffsetSecret`** (both nosave).
   - `ipv4.protocol.afterLoad` resets `eps`.
   - `tcp.Endpoint.afterLoad` stores `origEndpointState`, sets
     `StateInitial` and calls `RegisterRestoredEndpoint`.
   - `hostinet.Socket.afterLoad` sets `fd = -1`, so every non-listener
     hostinet socket is dead after restore.
   - `inet.Namespace.afterLoad`: a non-root namespace gets a fresh stack
     from `CreateStackForRestore` (`runsc/boot/loader.go`). That stack
     has only an UP loopback.
2. `SetClocks`.
3. `s.ResetConfig()` empties `nics` and sets `nicIDGen = 0`.
4. `Loader.ConfigureNetwork` builds NICs from the destination host. If
   `IPTables() == nil` it sets **`netfilter.DefaultLinuxTables`** and a new
   `nftables.NewNFTables` (`loader.go`): guest firewall rules and
   conntrack are not carried across restore.
5. `Stack.Restore`:
   - Re-adds `preservedNICs`, calls `RestorableNetworkEndpoint.Restore`, and
     rebinds neighbor `clock` and `rng`.
   - Re-queues pending packets with new `done` channels and re-adds
     preserved routes.
   - Calls each `RestoredEndpoint.Restore`. TCP re-inits its timers and
     rearms `resendTimer`, zero-window probing, `corkTimer` and `ackTimer`.
   - Waits on `tcpip.AsyncLoading`, then calls `TransportProtocol.Restore`
     (`dispatcher.start`, plus async `restoreProbes`).
- Only the root stack's `Restore` is called. A child-netns socket keeps
  `e.stack` pointing at its loaded stack object, whose `Restore` never runs.
- TCP restore order is enforced by the wait groups `connectedLoading`, then
  `listenLoading`, then `connectingLoading`, then bound.
  `closeEndpointAtRestore` must `Done()` the matching group.
- `closeEndpointAtRestore` calls `closeNoShutdownLocked`, which sets
  `e.closed`. The application's later `Close` returns early, so cleanup
  placed after that check never runs for these endpoints.
- `Endpoint.Restore` queues restore probes in `protocol.restoreProbes`.
  `protocol.Restore` sends them after every endpoint is restored.
- Hooks that arm timers in `afterLoad`: `IPTables.afterLoad` calls
  `startReaper`. `IPTables.beforeSave` takes `connections.mu` and never
  releases it, which is harmless only while `Stack.tables` is unreachable
  (nosave).

## Trust boundaries

- Frames from the host or a peer, validated in this order:
  1. Link `ParseHeader`.
  2. `nic.DeliverNetworkPacket`.
  3. `ipv4/ipv6 protocol.parseAndValidate` (`ipv4.go`).
  4. Martian and `HandleLocal` own-source checks in `endpoint.HandlePacket`.
  5. Transport `protocol.Parse` (`tcp/protocol.go`, `udp/protocol.go`).
  6. `newIncomingSegment`.
  ICMP errors carry embedded headers: `icmp.go handleControl`, then
  `PacketBuffer.GetEmbeddedNetAndTransHeaders`, then
  `transportDemuxer.deliverError`. `GetHeaders` trusts
  `TransportHeader().Slice()` lengths. Loopback skips prerouting and
  martian checks (`handleLocalPacket` uses `CloneToInbound`).
- Conntrack RELATED: an ICMP error is RELATED when the tuple of its quoted
  packet maps to a live entry (`getTupleIDForPacketInICMPError`,
  `conntrack_matcher.go`). The outer addresses are not compared with the
  quoted ones, and the lookup also runs at PREROUTING, where a peer picks
  both.
- Netfilter hooks: every IP hook calls **both** `IPTables().CheckX` and
  `nft.CheckX`. That is 6 pairs per family: in `ipv4.go`, Output in `writePacket`,
  Postrouting in `writePacketPostRouting`, Forward in
  `forwardPacketWithRoute` and `forwardUnicastPacket`, Prerouting in
  `HandlePacket`, Input in `deliverPacketLocally`; `ipv6.go` has the same. Header-included writes reach the Output hook
  through `writePacket`.
- Guest syscalls:
  - `SetSockOpt` and `GetSockOpt` in `sys_socket.go` (`maxOptLen`, scratch
    buffer).
  - sockaddrs: `socket.AddressAndFamily` and `UnmarshalSockAddr`, checked by
    `sock.minSockAddrLen`.
  - cmsgs: `control.Parse` (`control/control.go`). Output goes through
    `putCmsgStruct` and `PackControlMessages`.
- iptables blob: `netfilter.SetEntries` (`netfilter.go`). It runs
  `checkLoopsAndChains`, `parseTargets` and `checkTargetHooks` before
  `ReplaceTable`. Nothing may mutate the stack before the final line.
- nftables batch: edits go to `nftCopy`. Commit happens only after
  `CanCommitChains` and `CanCommitTables` (`netlink/netfilter/protocol.go`).
- rtnetlink: `route.Protocol.ProcessMessage`. Non-GET requires
  `CAP_NET_ADMIN` in `s.NetworkNamespace()`, which is captured at socket
  creation (`netlink/socket.go`). Attributes go through
  `nlmsg.Message.GetData` and `AttrsView.Parse`. Changes go through
  `netstack.Stack.SetInterface` and `setLinkLocked` (validate before
  change). `IFLA_NET_NS_FD` requires `CAP_NET_ADMIN` in the target's userns
  (`lockSrcAndDst`).
- Capability scope: `sock.HasCapability` (`netstack.go`) uses
  `s.namespace.UserNamespace()`, which is correct. The direct
  `t.HasCapabilityIn(…, t.NetworkNamespace()…)` calls use the caller's
  netns: the `SO_BINDTODEVICE`, `SO_ATTACH_FILTER`, and `SO_MARK` cases of
  `SetSockOptSocket`, and the `SIOCSIFFLAGS` case of `Ioctl`. So does `sock.Accept`, which calls
  `New(t, …)`, which uses `t.NetworkNamespace()`. A child fd accepted in
  another netns gets the acceptor's namespace.
- Host (hostinet): an allowlist `hostinet.SockOpts`, mirrored in seccomp by
  `runsc/boot/filter/config/extra_filters_hostinet.go`. hostinet
  `SetSockOpt` `SO_RCVTIMEO`/`SO_SNDTIMEO` runs
  `v.UnmarshalBytes(opt[:linux.SizeOfTimeval])` **with no length check**
  (`hostinet/sockopt.go`). With optlen < 16 it reads stale scratch
  bytes, while netstack's `SetSockOptSocket` checks `len < SizeOfTimeval`.
- Plugin: `plugin/stack.Stack` embeds a nil `inet.Stack` (`&Stack{}`), so
  any `inet.Stack` method it lacks panics.

## Trace recipes

**New socket option (netstack)**
1. Find the level dispatch in `sock.SetSockOpt` and `sock.GetSockOpt`
   (`pkg/sentry/socket/netstack/netstack.go`). Then the handler: `SetSockOptSocket`,
   `setSockOptTCP`, `setSockOptIP` or `setSockOptIPv6`. `SOL_SOCKET` is
   shared with unix (`pkg/sentry/socket/unix/unix.go` `SetSockOpt`), so check that `ep` supports
   it on unix too.
2. Check `len(optVal) < size` before every read. The scratch buffer has
   cap 144.
3. Follow it into `tcpip.SocketOptions` or `SetSockOptInt`/`SetSockOpt` on
   **each** endpoint: tcp, udp, icmp, raw, packet. If the handler calls
   `LockUser`, the caller must not hold `e.mu`.
4. Is it inherited on accept? If so it must be in
   `propagateInheritableOptionsLocked`, which both passive paths call.
5. Is it live state? Check that it is saved (stateify field) and reapplied
   in `Endpoint.Restore`. For hostinet, add it to `SockOpts` (Size,
   AllowGet/AllowSet/AllowTruncatedGet), to the seccomp filter, and, if it
   is listener state, to `listenerState`.
6. Cap check: use `s.HasCapability`, not `t.NetworkNamespace()`.

**New netfilter hook, target or matcher**
1. `IPTables.CheckX` and `nft.CheckX` must sit at every equivalent site in
   both `ipv4.go` and `ipv6.go` (forward appears twice).
2. Check `targetSupportsHook`, `matcherSupportsHook` and
   `checkChainTargets`: a jump must not reach a hook the target forbids.
3. Parse all input before `ReplaceTable` or `commitNftables`. Edit only
   `nftCopy`.
4. NAT/conntrack: does it work with `Clone`/`DeepCopyForForwarding`
   (which copy `tuple`)? Does it keep `ct.mu`, then lower bucket first?

**New link endpoint or NIC operation**
1. Does it follow the `Attach(nil)` contract: no netstack lock, and joins
   its goroutines? Does `Attach` call a method that takes the same lock
   (`IsAttached`)? The XDP endpoint does: `Attach(nil)` holds `ep.mu` and
   `IsAttached` takes `ep.mu.RLock()`, so its detach deadlocks.
2. `Wait` and `Close` must be idempotent. Does it need to implement
   `PausableLinkEndpoint`? If it does not, `Stack.Pause` won't stop it.
3. Queued packets: `IncRef` each one, release in `Close`, and charge
   `MemSize`. A new receive path sets `GROSegmentSize` (see "Contracts").
4. NIC removal must go through `removeNICLocked`, and its returned closure
   must run after unlock. Routes, `Primary` coordinator links and
   `loopbackNIC` are cleared there.

**New saved field or nosave field**
1. A nosave field: who rebuilds it? Look at `Stack.Restore`,
   `Endpoint.Restore`, the `afterLoad` hooks, and `ConfigureNetwork`, which
   rebuilds iptables, nftables and NICs from the destination host.
2. Does an `afterLoad` hook read the clock or arm a timer? It runs before
   `SetClocks`.
3. A TCP timer must be re-`init`ed and rearmed in `Endpoint.Restore`.
4. Does it also work in a child netns, which gets a fresh stack and no
   `Restore`, and in hostinet, where non-listener sockets come back with
   `fd = -1`?

**New rtnetlink or nfnetlink message**
1. Is it routed in `ProcessMessage`? Is `kindGet` versus `CAP_NET_ADMIN`
   handled?
2. Implement it in **netstack, hostinet and plugin**: the plugin's nil
   embed panics on a missing method.
3. Validate every attribute before the first mutation. Does a cross-netns
   change hold `lockSrcAndDst`?
4. The reply goes through `SendResponse`. A dump must emit `NLMSG_DONE`,
   and multicast events go through `InterfaceEventSubscriber`.

**New TCP state or send/receive bookkeeping**
1. Change state through `setEndpointState` only, except in restore. Check
   `connected()`, `handshake()` and `closed()` membership.
2. Packet path: `queuePacket`, then `handleSegmentsLocked`. Release with
   `UnlockUser`, never with a bare `mu.Unlock`, from syscall context.
3. Send accounting: `queueSegment` and `updateSndBufferUsage`. Datagram
   sockets: `sendBufferSizeInUse` is released only in `onRelease`, and
   clones don't carry it.
4. Restore: handle `beforeSave`, `Restore` by `origEndpointState`, and the
   wait-group `Done()` on every return path.

**New lock**
1. Place it against `Stack.mu > routeMu`, TCP `e.mu` first, and
   "netstack => mm".
2. Is it held across `Attach(nil)`, `Wait`, `DecRef` of a packet
   (`onRelease` notifies), or `waiter.Queue.Notify`?
3. Add a `+checklocks` annotation. For two instances, order by `id` and
   use `NestedLock`.
