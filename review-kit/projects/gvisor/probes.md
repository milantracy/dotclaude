# gVisor mechanism probes

Part of the gVisor review overlay (`review.md`). Read by the code-reviewer
agent: each reviewer reads only the probes for its lens.

For each probe that the diff touches and your lens covers, trace it
through the code. Report only what you can trigger (the "Finding standard"
in `review.md`). Under CHECKED, list the probes that you traced.

Read only the sections for your lens: Grep for the `## <probe>` heading,
then Read that range. The table lists every lens that reads a probe. A
lens that isn't in the table (style-description, docs) reads none, unless
its objective names some.

| Probe | Lenses |
|---|---|
| Lifetimes and references | correctness, catch-all, concurrency |
| Save/restore | correctness, catch-all, security |
| Locks, blocking, and wakeups | correctness, catch-all, concurrency, performance |
| Sentry-to-host boundary | correctness, catch-all, security, hardening |
| `runsc` lifecycle and persisted state | correctness, catch-all, security |
| Resource accounting and limits | correctness, catch-all, security, performance |
| Behavior that existing callers see | correctness, catch-all, design |
| Environment matrix | correctness, catch-all, tests |
| Hot-path side effects | performance |

## Lifetimes and references

- On every return, failure, and retry path: does each `IncRef` have its
  `DecRef`, and each registration its removal? Is `pkg/cleanup` used where
  there are several steps?
- `TryIncRef` and speculative counts: can a failed attempt take the count
  to zero without running the destructor? Only `DecRef` runs it.
- Reachability: does a closure, goroutine, or field keep a large object
  alive after its last use (a reader and its buffer, decoded specs, a whole
  `restorer`)? Can the wait that keeps it alive last for the sandbox's
  lifetime?
- Host FDs and mappings: is each one closed on error, and pinned across
  unlocked I/O?

## Save/restore

- Ordering in `afterLoad` and restore hooks: does the hook read the clock,
  arm a timer, or call into a subsystem that isn't ready yet? For example,
  `Kernel.LoadFrom` (`pkg/sentry/kernel/kernel.go`) calls `SetClocks` only
  after `state.Load` returns, so a hook that reads `NowMonotonic` blocks
  restore.
- In-flight work at save time: pending packets, queued I/O, async page
  loads (`pkg/sentry/pgalloc/save_restore.go`), partial reassembly. Is it
  saved, dropped, or does it stop the checkpoint?
- With lazy or async page loading: can the application change a page that
  is still unloaded (`MADV_DONTNEED`, unmap, decommit), so that a later load
  brings back stale data?
- Old saved state must still load; check whether the format version must
  change (`.gemini/styleguide.md`). `state:"nosave"` fields must be rebuilt.
- Readiness: can a restored sandbox reach the state that later operations
  (start a subcontainer, `runsc update`) need, while background loading
  continues?

## Locks, blocking, and wakeups

- Is a lock held across a host syscall, a gofer RPC, a checkpoint read, or
  a wait? Who else takes that lock, and on which path (a page fault takes
  `MemoryManager.activeMu`)?
- Lock order across callers and callbacks; compare with existing orders
  (for example `Inotify.mu` → `Watches.mu` → `Inotify.evMu`).
- `waiter.Queue`: can a registration miss a notify? Can a sender write to a
  closed channel? Can repeated releases be missed by a queued waiter?
- Does a blocking wait hold a host thread per caller?
- `checklocks` annotations, also in test code: does the test read a field
  without its lock?

## Sentry-to-host boundary

Treat the Sentry as compromised.
- Does `runsc` (on the host) read data that the sandbox can write (a file, an
  FD, an urpc reply)? Is its size bounded *while reading*, before it is
  decoded or allocated?
- New host syscalls, wider seccomp filters (`runsc/boot/filter`), new
  capabilities, or opens without `O_NOFOLLOW` / `O_CLOEXEC`: at least a RED
  FLAG until justified. This is a rule finding (`review.md`, "Finding
  standard") for any lens that reports it: no trigger is needed.
- Can a compromised Sentry do more after the change than before it?
- Label each security finding with the attacker prerequisite and the impact
  category (`REVIEW.md` Review 4, `SECURITY.md`).

## `runsc` lifecycle and persisted state

- Side effects before validation: does a step create a file, cgroup, or
  mount (especially with `O_EXCL`) before a check that can fail? Can the
  user then retry, or does the retry fail on the leftover?
- Persisted container state (`runsc/container/state_file.go`): does a
  second `runsc` command load the state, change one field, and write back a
  stale copy of another? Does `Container.reloadLocked` reload the new
  field?
- Status values: can one saved status mean two things (for example
  `Created` after a failed poststart hook)?
- Concurrent CLI commands on the same sandbox, and work done under the
  saver lock that `Destroy` also needs.
- Each runtime setup on its own: k8s with the systemd or cgroupfs driver,
  Docker, standalone `runsc`, cgroup v1 and v2, rootless. Bugs hide in the
  setup the author didn't test.
- Order of cgroup writes: does a new order make a valid update fail (for
  example lowering `cpu.max` while the old `cpu.max.burst` is larger)?

## Resource accounting and limits

- Memory and cgroup accounting after the change: are pages charged once,
  released, and visible to `memory.current`?
- Socket buffers: when is the send-buffer charge released? Linux releases
  it when the packet leaves the socket's ownership (TUN queue, peer IP
  input). Is a per-socket charge used to bound a queue that many sockets
  share?
- Can sandbox-controlled input make a queue or map grow without a bound, or
  cost more per operation (a scan under a lock on each enqueue)?

## Behavior that existing callers see

- Find every caller of the changed function, option, or code path
  (`git grep`). What did each one get before, and what does it get now?
  Look outside the PR's target: other socket types, other network stacks
  (netstack, hostinet, plugin), ordinary containers when the PR targets a
  special mode.
- A request that used to fail (`EOPNOTSUPP`, `EINVAL`) and now succeeds
  without effect is a regression: the caller can no longer detect that its
  setting didn't apply.
- Counters and `/proc` / `/sys` values: same row, same moment, and same
  conditions as Linux (`/proc/net/snmp` vs `/proc/net/snmp6`).

## Environment matrix

- Arch: on arm64, `hostarch.PageSize` is a `uintptr` variable, not an
  untyped constant, so mixed-type arithmetic that compiles on amd64 fails.
  With 64 KiB pages, `hostarch.HugePageSize` is 512 MiB.
- Platforms: systrap, KVM, ptrace.
- Native kernels in syscall tests: features that differ by version or
  config (UDP-Lite removed in 7.1, optional `ip6table_nat`), root in a user
  namespace, file systems (ext4 with ACLs allocates blocks to an empty
  file). Probe for the feature; don't assume it.

## Hot-path side effects

- Does the change add work for workloads that don't use the new feature
  (an extra clone, allocation, map lookup, or lock on every packet or
  syscall)? Name the path and the measurement that would show it.
