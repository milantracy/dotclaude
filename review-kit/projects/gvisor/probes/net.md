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
| Conntrack and NAT state | correctness, catch-all, security |
| Per-packet cost | performance, catch-all |
| Test validity | catch-all, tests |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## Send-buffer charges and shared queues

(Adds to probes.md, "Resource accounting and limits".) A charge ends at TUN/TAP
or veth peer IP input. Queues shared by many sockets need their own bound.
- Ask: after handoff, does a queued copy still hold the sender? Fill
  `SO_SNDBUF` and leave TAP frames unread: is the socket still writable?
- Ask: with a cold neighbor, how many bytes can one next hop hold (256 slots of
  up to 64 KiB)? Are clone-shared bytes counted once, with one rule for enqueue,
  eviction, and restore, kept incrementally rather than rescanned per enqueue?
- Anchors: `pkg/tcpip/stack/pending_packets.go` `maxPendingPacketsPerResolution`,
  `pkg/tcpip/stack/nic.go` `linkResQueue`, `PacketBuffer.MemSize`,
  `pkg/tcpip/link/veth/veth.go` `Endpoint.WritePackets`
- Seen in: #17924, #18551, #17256

## Every backend after a gate changes

(Adds to probes.md, "Behavior that existing callers see".) The plugin `Stack`
embeds a nil `inet.Stack`: any method it lacks panics the Sentry. Removing a
check (`NLM_F_CREATE`, a permission rule) sends old failures to every backend.
- Ask: what does each backend do with a request that used to fail? Is each
  accepted attribute used? A route MTU ignored by `calculateNetworkMTU` is not.
- Ask: after an error, is state left behind? A failed `bind` must not leave its
  address in `getsockname()`; a link is created in its target namespace.
- Anchors: `pkg/sentry/socket/plugin/stack/stack.go` `Stack`,
  `pkg/sentry/socket/hostinet/stack.go` `SetInterface`,
  `pkg/sentry/socket/netstack/stack.go` `NewRoute`,
  `pkg/tcpip/transport/tcp/endpoint.go` `bindLocked`
- Seen in: #18457, #18267, #18604, #17943

## Netstack save/restore order

(Adds to probes.md, "Save/restore".) `Kernel.LoadFrom` runs `SetClocks` after
`state.Load`, then `ConfigureNetwork`, then `Stack.Restore`. `Kernel.SaveTo`
pauses only the root stack, but serialization reaches child stacks too.
- Ask: does a load hook arm a timer or read the clock (IP reassembly)? Does the
  NIC receive before protocol jobs are rebound? Does `Restore` start a second
  qdisc worker? Is work started on a child stack undone, also on save errors?
- Ask: TCP retransmit, zero-window, and cork timers are not saved. After
  restore, what resends data, probes a zero window, or sends a delayed ACK?
  Loopback peers resume one at a time after restore, so a probe sent before
  the peer resumes is dropped.
- Ask: is each new `state:"nosave"` field reset at save and rebuilt at
  restore (probes.md, "Save/restore")? (#18289)
- Anchors: `pkg/sentry/kernel/kernel.go` `SaveTo`, `LoadFrom`,
  `pkg/tcpip/stack/save_restore.go`, `pkg/tcpip/transport/tcp/endpoint_state.go`
  `Restore`, `pkg/tcpip/transport/tcp/snd.go` `zeroWindowProbing`
- Seen in: #17256, #17264, #18361, #18084

## Stack and link locks during teardown

(Adds to probes.md, "Locks, blocking, and wakeups".) `Attach(nil)` on an FD or
XDP link joins the dispatch goroutine, which can wait for `Stack.mu`.
- Ask: does the diff detach a link or call `Wait()` under `s.mu`, or make
  `netstack.Stack.Destroy` wait synchronously? Does a link write hold
  `bridge.mu` across `FindRoute` while `SetNICCoordinator` holds `Stack.mu`?
- Anchors: `pkg/tcpip/stack/stack.go` `RemoveNIC`, `Wait`, `SetNICCoordinator`,
  `pkg/tcpip/stack/bridge.go` `BridgeEndpoint.WritePackets`,
  `pkg/sentry/socket/netstack/stack.go` `Destroy`
- Seen in: #15189, #18541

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
- Seen in: #18380, #18067, #18279, #18468

## Socket namespace, owner, and live options

A socket keeps its network namespace when its fd moves. Capability checks use
the user namespace that owns that network namespace, not the caller's.
- Ask: pass the fd to another namespace. Does the check follow the socket? Does
  an accepted socket get the right namespace? Does port sharing use the inode
  UID after `fchown()`?
- Ask: can another thread change the option mid-operation? Linux fixes
  `SO_SNDTIMEO` when a connect starts. A cached `connectedRoute` must see later
  rule or `SO_MARK` changes. Reuse admission reads live flags.
- Anchors: `pkg/sentry/kernel/auth/context.go` `CredentialsFromContext`,
  `pkg/tcpip/transport/internal/network/endpoint.go` `AcquireContextForWrite`,
  `connectedRoute`, `pkg/tcpip/ports/flags.go` `Flags`
- Seen in: #18763, #18605, #17083, #18744

## Route choice for local and reply packets

runsc enables `HandleLocal`. `findLocalRouteRLocked` returns a local route
before policy rules and the bound-device check run.
- Ask: does a new rule or device check also apply to addresses on another
  local NIC? Do `RTM_GETROUTE` answers agree with socket output?
- Ask: do replies keep the socket's device and TOS (listener RST, cookie and
  normal SYN-ACK)? Do ICMP echo replies follow the peer route?
- Anchors: `pkg/tcpip/stack/stack.go` `findLocalRouteRLocked`,
  `pkg/tcpip/network/ipv4/icmp.go` `sendICMPEchoReply`,
  `pkg/tcpip/transport/tcp/protocol.go` `replyWithReset`
- Seen in: #18510, #18584, #18539

## TCP sender and receiver accounting

- Ask: does new send bookkeeping hook `postXmit`, which SACK recovery also
  reaches? Does `Outstanding` survive an MSS change (`updateMaxPayloadSize`)?
- Ask: `initCongestionControl` resets `ssthresh`: what if `TCP_CONGESTION` is
  set during recovery? Can `getSendParams` advertise space the queue lacks, or
  leave a drained socket at zero?
- Anchors: `pkg/tcpip/transport/tcp/snd.go` `postXmit`, `updateMaxPayloadSize`,
  `initCongestionControl`, `pkg/tcpip/transport/tcp/rcv.go` `getSendParams`
- Seen in: #16661, #16419, #17828, #18437

## Conntrack and NAT state

- Ask: give the SYN/ACK/RST sequence and what Linux does on the next SYN. A
  first-reply reset retires the entry; a mid-connection reset does not.
  With iptables-legacy and nftables both active, does removing one keep
  existing bindings?
- Anchors: `pkg/tcpip/transport/tcpconntrack`, `pkg/tcpip/stack/conntrack.go`
- Seen in: #18431, #18603, #18547

## Per-packet cost

(Adds to probes.md, "Hot-path side effects".)
- Ask: does ordinary traffic (GSO off, one NIC) pay for `PacketBuffer` growth
  (charged via `MemSize`), an extra clone in loopback or bridge, a scan over
  all NICs, or a per-batch qdisc allocation? Does cost grow with NICs?
- Anchors: `pkg/tcpip/stack/packet_buffer.go`, `pkg/tcpip/link/qdisc/fifo`
- Seen in: #16886, #18584, #18494

## Test validity

- Warm caches: a test that resolves ARP/NDP first never exercises the
  pending queue. (#17256)
- Leaked workers: a test that calls `tcp.NewProtocol` before `state.Load`
  leaks its workers. (#18325)
- Counters bumped after send: use `testutil.Poll`; check the max packet. (#17960)
- Timers: disable delayed ACKs; don't wait on wall time. Edge-triggered epoll:
  consume one event between triggers. (#17867, #18084)
- Native netlink tests: check `CAP_SYS_ADMIN`, `NETLINK_CAP_ACK`, ip6tables,
  and UID mappings. (#18067, #18551)

## Environment matrix

- Stack: `--network` sandbox, host, plugin (hostinet CI is loopback-only).
  Firewall: netstack nftables, iptables-legacy, both at once.
- runsc: `HandleLocal`, `--host-uds`, `--allow-live-tcp-migration`.
- Offloads: GSO none, gVisor, host; GRO; RX checksum offload off.
- Links: fdbased readv and recvmmsg, AF_XDP, TAP/TUN, veth in child netns.
  TCP: RACK, SACK, SYN cookies. Neighbor cache: cold and warm.

## Design rules

- Reuse an existing distinction instead of a new saved flag and constructor argument. (#18750)
- Netstack stays usable as a standalone library (`netstack_deps_test` in `pkg/tcpip/BUILD`). (#18526)
