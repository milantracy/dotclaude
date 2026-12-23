# gVisor probes: networking

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").

| Section | Lenses |
|---|---|
| Send-buffer charges and shared queues | correctness, catch-all, security, performance |
| Every backend after a gate changes | correctness, catch-all, security |
| Netstack save/restore order | correctness, catch-all, concurrency |
| Stack and link locks during teardown | correctness, catch-all, concurrency |
| Short buffers and netlink replies | correctness, catch-all, security |
| Socket namespace, owner, and live options | correctness, catch-all, security, concurrency |
| Route choice for local and reply packets | correctness, catch-all, security |
| TCP sender and receiver accounting | correctness, catch-all |
| Netfilter rules and NAT state | correctness, catch-all, security |
| Packet bytes that reach a panic | correctness, catch-all, security |
| Netlink changes: check every attribute first | correctness, catch-all, security |
| Option level and family match the socket | correctness, catch-all, security |
| Accepted sockets inherit listener state | correctness, catch-all |
| Packets and datagrams shared across goroutines | correctness, catch-all, concurrency |
| SCM_RIGHTS and unix queue ownership | correctness, catch-all, security |
| Per-packet cost | performance, catch-all |
| Test validity | catch-all, tests |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## Send-buffer charges and shared queues

(Adds to probes.md, "Resource accounting and limits".) A charge ends at TUN/TAP
or veth peer IP input.
- Ask: after handoff, does a queued copy still hold the sender? Fill
  `SO_SNDBUF` and leave TAP frames unread: is the socket still writable?
- Ask: with a cold neighbor, how many bytes can one next hop hold (256 slots of
  up to 64 KiB)? Are clone-shared bytes counted once, with one rule for enqueue,
  eviction, and restore?
- Ask: does a receive charge move with a re-queued segment (`setOwner`)? Do
  zero-payload segments count only the backlog, not unread data?
- Anchors: `pkg/tcpip/stack/pending_packets.go` `maxPendingPacketsPerResolution`,
  `pkg/tcpip/stack/nic.go` `linkResQueue`, `PacketBuffer.MemSize`,
  `pkg/tcpip/link/veth/veth.go` `Endpoint.WritePackets`,
  `pkg/tcpip/transport/tcp/segment.go` `setOwner`

## Every backend after a gate changes

(Adds to probes.md, "Behavior that existing callers see".) The plugin `Stack`
embeds a nil `inet.Stack`: any method it lacks panics the Sentry. Removing a
check (`NLM_F_CREATE`, a permission rule) sends old failures to every backend.
- Ask: is each accepted attribute used by each backend? A route MTU ignored by `calculateNetworkMTU` is not.
- Ask: a failed `bind` must not leave its address in `getsockname()`; a link
  is created in its target namespace.
- Anchors: `pkg/sentry/socket/plugin/stack/stack.go` `Stack`,
  `pkg/sentry/socket/hostinet/stack.go` `SetInterface`,
  `pkg/sentry/socket/netstack/stack.go` `NewRoute`,
  `pkg/tcpip/transport/tcp/endpoint.go` `bindLocked`

## Netstack save/restore order

(Adds to probes.md, "Save/restore" and "Restore on a different host".)
`Kernel.LoadFrom` runs `SetClocks` after `state.Load`, then `ResetConfig`, then
`ConfigureNetwork`, which replaces the firewall tables (`Stack.tables` is not
saved), then `Stack.Restore`. `Kernel.SaveTo` pauses only the root stack, but
serialization reaches child stacks too.
- Ask: does a load hook arm a timer or read the clock (IP reassembly)? Does the
  NIC receive before protocol jobs are rebound? Does `Restore` start a second
  qdisc worker? Is work started on a child stack undone, also on save errors?
- Ask: sender timers are not saved; `Endpoint.Restore` rearms the cork,
  delayed-ACK, retransmit, and zero-window timers. Is a new timer rearmed there
  too?
- Ask: does `externalNetworkingDisabled` survive restore and block
  `EnableNIC`?
- Ask: does the test save in each state that restore checks (timer fired,
  backoff, retries used up), then give the peer's next move?
- Ask: is a secret-looking value marked `nosave` when it fixes a layout?
  The conntrack `seed` sets every bucket index, so a new seed on restore
  needs a rehash of every entry.
- Anchors: `pkg/sentry/kernel/kernel.go` `SaveTo`, `LoadFrom`,
  `pkg/tcpip/stack/save_restore.go`, `pkg/tcpip/transport/tcp/endpoint_state.go`
  `Restore`, `closeEndpointAtRestore`, `snd.go` `enableZeroWindowProbing`,
  `protocol.go` `seqnumSecret`, `pkg/tcpip/stack/stack.go` `EnableNIC`

## Stack and link locks during teardown

(Adds to probes.md, "Locks, blocking, and wakeups".) `Attach(nil)` on an FD or
XDP link joins the dispatch goroutine, which can wait for `Stack.mu`.
- Ask: does the diff detach a link or call `Wait()` under `s.mu`, or make
  `netstack.Stack.Destroy` wait synchronously? Does a link write hold
  `bridge.mu` across `FindRoute` while `SetNICCoordinator` holds `Stack.mu`?
- Don't ask for a lock around `Attach` in a link endpoint: the stack is the
  only caller and serializes the calls. Don't ask to detach all NICs and
  then wait for all: `Attach(nil)` and `qDisc.Close` each join in one call.
- Ask: is Attach/Detach serialized through worker exit by a lock the receive
  path doesn't take? After detach, can a processor, timer, or GRO bucket still
  use the old dispatcher or NIC?
- Anchors: `pkg/tcpip/stack/stack.go` `RemoveNIC`, `Wait`, `SetNICCoordinator`,
  `pkg/tcpip/stack/bridge.go` `BridgeEndpoint.WritePackets`,
  `pkg/sentry/socket/netstack/stack.go` `Destroy`, `fdbased/endpoint.go` `Attach`

## Short buffers and netlink replies

`setsockopt` gets a slice backed by the task's scratch buffer. Unmarshalling
before the length check reads bytes from an earlier call.
- Ask: try `optlen` 0 to 3 and one byte short. Does `setsockopt` return
  `EINVAL`? Does `getsockopt` report the bytes it copied? Is a short cmsg
  copied in part, with `MSG_CTRUNC` set?
- Ask: does `RTM_NEWLINK` carry the changed `ifi_change` bits, also when a
  later step fails? With a nearly full queue, does a dump still end with
  `NLMSG_DONE`? How much state does an unread dump keep?
- Anchors: `pkg/sentry/socket/control/control.go` `putCmsgStruct`,
  `pkg/sentry/socket/hostinet/sockopt.go` `SetSockOpt`,
  `pkg/sentry/socket/netlink/socket.go` `SendResponse`,
  `pkg/sentry/socket/netlink/route/protocol.go` `writeLinkInfo`

## Socket namespace, owner, and live options

A socket keeps its network namespace when its fd moves. Capability checks use
the user namespace that owns that network namespace, not the caller's.
- Ask: pass the fd to another namespace. Does the check follow the socket? Does
  an accepted socket get the right namespace? Does port sharing use the inode
  UID after `fchown()`?
- Ask: can another thread change the option mid-operation? Linux fixes
  `SO_SNDTIMEO` when a connect starts. A cached `connectedRoute` must see later
  rule or `SO_MARK` changes. Reuse admission reads live flags.
- Anchors: `pkg/sentry/socket/netstack/netstack.go` `sock.HasCapability`,
  `pkg/sentry/inet/namespace.go` `Namespace.HasCapability`,
  `pkg/tcpip/transport/internal/network/endpoint.go` `AcquireContextForWrite`,
  `connectedRoute`, `pkg/tcpip/ports/flags.go` `Flags`

## Route choice for local and reply packets

runsc enables `HandleLocal`. `findLocalRouteRLocked` returns a local route
before policy rules and the bound-device check run.
- Ask: does a new rule or device check also apply to addresses on another
  local NIC? Do `RTM_GETROUTE` answers agree with socket output?
- Ask: do replies keep the socket's device and TOS (listener RST, cookie and
  normal SYN-ACK)? Do ICMP echo replies follow the peer route?
- Ask: a change to "is this address ours" must reach each consumer: route
  lookup, bind, receive source check, ARP reply, NDP advertisement. Probe each
  one. `hasAddress` also matches a `Temporary` address that a spoofing or
  transparent route created.
- Anchors: `pkg/tcpip/stack/stack.go` `findLocalRouteRLocked`,
  `pkg/tcpip/stack/nic.go` `hasAddress`,
  `pkg/tcpip/network/ipv4/icmp.go` `sendICMPEchoReply`,
  `pkg/tcpip/transport/tcp/protocol.go` `replyWithReset`

## TCP sender and receiver accounting

- Ask: does new send bookkeeping hook `postXmit`, which SACK recovery also
  reaches? Does `Outstanding` survive an MSS change (`updateMaxPayloadSize`)?
- Ask: `initCongestionControl` resets `ssthresh`: what if `TCP_CONGESTION` is
  set during recovery? Can `getSendParams` advertise space the queue lacks, or
  leave a drained socket at zero?
- Ask: does a new rule cover every retransmission path (RTO, RACK, TLP, SACK)?
  Is ACK or timer bookkeeping committed only after the link accepts the send?
  Are RTT samples taken from `rcvdTime`, not processing time?
- Ask: does a new reader of `TSEcr` check `SendTSOk`, the option, and
  `TSEcr != 0`? Bits recovered from a SYN-cookie `TSEcr` are peer-chosen:
  bound them, and never let them override a stack setting.
- Ask: does new sender code run in `handleRcvdSegment` before the check that
  drops ACKs above `SND.NXT` (TLP, probe episodes)? It needs its own upper
  bound. Is per-segment SACK state cleared when an RTO resets the scoreboard
  (`mech/net.md`, "Lifecycles and state machines")?
- Ask: after an RTO, Linux keeps `ssthresh` when more loss is found; after a
  TLP loss it cuts again. Does a fix for one case change the other? Ask for a
  packetimpact case that reads `tcpi_snd_ssthresh` and `cwnd` after each step
  and passes on native.
- Anchors: `pkg/tcpip/transport/tcp/snd.go` `postXmit`, `updateMaxPayloadSize`,
  `initCongestionControl`, `sendSegment`, `handleRcvdSegment`, `walkSACK`,
  `pkg/tcpip/transport/tcp/rack.go` `detectTLPRecovery`,
  `pkg/tcpip/transport/tcp/accept.go` `handleListenSegment`,
  `pkg/tcpip/transport/tcp/rcv.go` `getSendParams`,
  `pkg/tcpip/transport/tcp/segment.go` `rcvdTime`

## Netfilter rules and NAT state

A rule is valid only if every hook that reaches it through jumps, in either
insertion order, supports it. A batch commits all or nothing.
- Ask: give the SYN/ACK/RST sequence and what Linux does on the next SYN. A
  first-reply reset retires the entry; a mid-connection reset does not.
  With iptables-legacy and nftables both active, does removing one keep
  existing bindings?
- Ask: jump from an unsupported hook to a pre-filled user chain: is it refused?
  Does a failed batch change state? Does an empty drop-policy base chain drop?
- Ask: does new code read "NAT was performed" as "NAT changed the packet"?
  No-op NAT is recorded too (`manipPerformedNoop`), on almost every
  connection. Use `IsNATApplied`.
- Anchors: `pkg/tcpip/transport/tcpconntrack`, `pkg/tcpip/stack/conntrack.go`,
  `pkg/sentry/socket/netfilter/netfilter.go` `checkTargetHooks`,
  `pkg/tcpip/nftables/nftables.go` `CanCommitTables`, `checkJumpCompatibility`,
  `pkg/sentry/socket/netlink/netfilter/protocol.go` `commitNftables`,
  `pkg/tcpip/stack/nat.go` `IsNATApplied`

## Packet bytes that reach a panic

(Adds to probes.md, "Untrusted values".)
- Ask: try a forwarded or ICMP-embedded packet with IPv4 options, an unknown
  transport protocol, or another family. Does a reassembled length plus options wrap 16 bits?
- Anchors: `pkg/tcpip/stack/packet_buffer.go` `GetHeaders`,
  `pkg/tcpip/nftables/nft_nat.go` `natOp.evaluate`,
  `pkg/tcpip/link/tun/device.go` `Device.Write`

## Netlink changes: check every attribute first

(Adds to probes.md, "Publish when complete, unwind on failure".) A request
checks every attribute (length, family, `rtm_type`, capability in the target
namespace) before its first change, and announces whatever did change.
- Ask: make the last attribute invalid. Has the link moved or the address been
  added? Is a half-created veth end closed?
- Ask: is an attribute accepted and then ignored (`rtm_type`, an empty
  `IFLA_IFNAME`)? Are attributes applied in map order? Is a namespace used
  after its `DecRef`?
- Anchors: `pkg/sentry/socket/netstack/stack.go` `setLinkLocked`, `newVeth`,
  `newBridge`, `localRoute`, `pkg/sentry/socket/netlink/route/protocol.go`
  `newAddr`, `parseForDestination`

## Option level and family match the socket

One `sock` backs TCP, UDP, ICMP, raw, and packet sockets. A branch on option
level or sockaddr family must also check `s.family`, type, and protocol.
- Ask: on each other socket type, does the option with `optlen` 0 to 4 fail with
  `ENOPROTOOPT`? Can a foreign-family address skip a permission check?
- Anchors: `pkg/sentry/socket/netstack/netstack.go` `setSockOptPacket`,
  `getSockOptPacket`, `pkg/sentry/socket/hostinet/sockopt.go` `SetSockOpt`

## Accepted sockets inherit listener state

(Adds to probes.md, "Every entry point and sibling".) Listener settings
(`SO_RCVBUF` lock, `TCP_CONGESTION`, counters, peer credentials) reach the
child before window scale and sender init.
- Ask: set the option on a listener and accept, also through SYN cookies. Does
  the child have it before `initialReceiveWindow`? Does SEQPACKET match STREAM?
- Anchors: `pkg/tcpip/transport/tcp/accept.go` `createConnectingEndpoint`,
  `propagateInheritableOptionsLocked`, `endpoint.go` `childReceiveBufferSettings`

## Packets and datagrams shared across goroutines

(Adds to probes.md, "Fields owned by another task or object".) `IncRef` shares
one `PacketBuffer` whose headers are written in place. Another goroutine needs
`Clone`, or a deep copy if it changes headers.
- Ask: does a packet reach veth, bridge, loopback, or a processor after only
  `IncRef`? Can a peek copy after unlocking while another reader dequeues? Is a
  header slice read after a `DecRef` freed its chunk?
- Anchors: `pkg/tcpip/stack/packet_buffer.go` `IncRef`, `Clone`,
  `DeepCopyForForwarding`, `pkg/tcpip/transport/udp/endpoint.go` `Read`,
  `pkg/tcpip/network/internal/ip/segment.go` `SegmentCoalescedTCP`

## SCM_RIGHTS and unix queue ownership

Rights move to the queue only when the message is enqueued. Close drains
unread messages. Host fds beyond the requested count are closed, not imported.
- Ask: on each early return from `Enqueue` or send, who releases the rights?
  After close with unread `SCM_RIGHTS`, are the files released? Is `Release`
  called under a queue lock? Does a failed connect change peer credentials?
- Anchors: `pkg/sentry/socket/unix/transport/queue.go` `queue.Enqueue`,
  `queue.Reset`, `host.go` `SCMRights.TransferRights`, `ExtractFDs`

## Per-packet cost

(Adds to probes.md, "Hot-path side effects".)
- Ask: does ordinary traffic (GSO off, one NIC) pay for `PacketBuffer` growth
  (charged via `MemSize`), an extra clone in loopback or bridge, a scan over
  all NICs, or a per-batch qdisc allocation? Does cost grow with NICs?
- Ask: is each `TransportProtocolOption` call on a per-packet path needed? Each
  costs a map lookup, a heap escape, and `protocol.mu`. Read several options
  in one helper under one `RLock`.
- Anchors: `pkg/tcpip/stack/packet_buffer.go`, `pkg/tcpip/link/qdisc/fifo`

## Test validity

- Warm caches: a test that resolves ARP/NDP first never exercises the
  pending queue.
- Leaked workers: a test that calls `tcp.NewProtocol` before `state.Load`
  leaks its workers.
- Counters bumped after send: use `testutil.Poll`; check the max packet.
- Timers: disable delayed ACKs; don't wait on wall time. Edge-triggered epoll:
  consume one event between triggers.
- Native netlink tests: check `CAP_SYS_ADMIN`, `NETLINK_CAP_ACK`, ip6tables,
  and UID mappings.
- Fix removed: does the test still pass? Several netstack tests did.
- Lost wakeups: register the waiter before the step that triggers it.
- TCP e2e tests: the processor goroutine handles `Context.SendAck`, so the
  next `Write` can run first. Use a manual clock and a TCP probe to
  synchronize. For a sender timer, list every path that rearms it, and
  assert that the wire stays silent until 1 ns before the deadline.
- Don't ask for `synctest` in link-endpoint tests (the dispatcher blocks on a
  real FD) or for shorter 20-30 s poll timeouts in stack tests.
- A native test must check only the links it created: some hosts add `sit0`
  and `tunl0` to every new network namespace.

## Environment matrix

- Stack: `--network` sandbox, host, plugin (hostinet CI is loopback-only).
  Firewall: netstack nftables, iptables-legacy, both at once.
- runsc: `HandleLocal`, `--host-uds`, `--allow-live-tcp-migration`.
- Offloads: GSO none, gVisor, host; GRO; RX checksum offload off.
- Links: fdbased readv and recvmmsg, AF_XDP, TAP/TUN, veth in child netns.
  TCP: RACK, SACK, SYN cookies. Neighbor cache: cold and warm.
- Docker and containerd set `ip_unprivileged_port_start` to 0. A
  privileged-port check reads the value per stack, not the constant 1024.

## Design rules

- Netstack stays usable as a standalone library (`netstack_deps_test` in `pkg/tcpip/BUILD`).
- Count drops with a `tcpip.Stats` counter, not a per-case callback.
- A behavior change on the TCP default path lands behind a stack option and a
  runsc flag, with a counter and a TODO to remove both. The flag also applies
  at restore.
- Work that needs every endpoint restored goes in `protocol.Restore`, not
  `Endpoint.Restore`. Restore rearms a timer only if it was armed at save. A
  change to what a restored connection sends goes in its own PR.
- A default that scales memory use (the TCP receive buffer ceiling) comes
  from the sandbox memory size (`usage.MaximumTotalMemoryBytes`).
- hostinet mirrors only the state that the host can't report, per socket
  type. The host reports TCP EOF after `SHUT_RD`; a UDP read shutdown stays
  after `ENOTCONN`.
