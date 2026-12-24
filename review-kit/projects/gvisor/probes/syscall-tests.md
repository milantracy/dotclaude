# gVisor probes: syscall tests and test infrastructure

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").
These probes check test validity; they add to `review.md`, "Tests".

| Section | Lenses |
|---|---|
| Native kernels and host configs | correctness, catch-all, tests |
| Native runs that harm the host or later cases | correctness, catch-all, tests |
| Tests that hang instead of failing | correctness, catch-all, tests |
| Failures that abort the binary or hide errors | correctness, catch-all, tests |
| Forked children and threads | correctness, catch-all, tests, concurrency |
| Save/restore variants | correctness, catch-all, tests |
| Skips that hide gVisor regressions | correctness, catch-all, tests |
| Cases that never run | correctness, catch-all, tests |
| Ordering and weak oracles | correctness, catch-all, tests, concurrency |
| Cost that scales with pages, tracing, or saves | catch-all, tests |
| Build, lint, and sanitizers | catch-all, tests |
| Test placement and runner changes | catch-all, tests, design |
| Environment matrix | correctness, catch-all, tests |
| Design rules | design, catch-all |

## Native kernels and host configs

A `_native` target runs on many CI hosts. It must pass on each one, or skip
after it probes the exact prerequisite (adds to probes.md, "Environment
matrix"). Keep the strict assertion on gVisor (`IsRunningOnGvisor`), and
accept the documented native variants.
- Ask: user namespaces. The native runner with `--container=true` maps only
  UID 0. Is every UID and GID the test switches to mapped (`IsIDMapped`)?
  Writing a `uid_map` that maps the parent's UID 0 needs `CAP_SETFCAP`.
- Ask: capabilities. An effective capability in a user namespace does not
  pass checks made in the initial namespace (raw sockets, `RLIMIT_MEMLOCK`,
  `mknod`). Probe the operation (`HaveRawIPSocketCapability`), not the bit.
  For an expected `EPERM` or `EACCES`, does a capability the runner holds
  allow the operation anyway (`CAP_SYS_ADMIN` for Landlock without
  no_new_privs)? ptrace checks the tracer's permitted set, captured at
  attach. Drop the capability in a child (`SetCapability`) first. A guard
  stricter than the operation needs (`HaveCapability` where
  `CanCreateUserNamespace` or `InInitialUserNamespace` fits) skips the
  regression test in unprivileged runs.
- Ask: limits and sysctls. Does the test assume default values for
  sched_deadline periods, `pipe-user-pages-soft` (a new pipe can have two
  slots), timer HZ (socket timeouts round up to a tick), or memlock (systrap
  already locks 20 KiB)? Is `/proc/sys` writable (Docker mounts it
  read-only, `EROFS`)? Does Yama scope 3 deny the attach?
- Ask: kernel version and config. Does the result differ on 4.14, 5.6, 5.15,
  6.1, 6.6, or 6.8? Don't accept either errno: expect the latest Linux
  result, and branch for `version < X` on native only, so a bump of gVisor's
  reported version shows a mismatch. Under hostinet, gate on
  `GetHostKernelVersion`, not `GetKernelVersion`. Does it need
  `CONFIG_TRANSPARENT_HUGEPAGE`, `SCHED_CLASS_EXT`, `ip6table_nat`, or
  UDP-Lite (removed in 7.1)? Ubuntu kernels with one major.minor can differ.
- Ask: file system. XFS returns `EEXIST` where ext4 returns `ENOTEMPTY`. A
  default ACL adds xattrs to new files. tmpfs `huge=` and swap change block
  counts and `SEEK_DATA`.
- Anchors: `test/util/linux_capability_util.h` `IsIDMapped`,
  `test/util/capability_util.h` `HaveRawIPSocketCapability`,
  `test/util/test_util.h` `IsRunningOnGvisor` `GetKernelVersion`
  `GetHostKernelVersion`, `test/util/linux_capability_util.h` `SetCapability`,
  `test/syscalls/linux/ptrace.cc` `YamaPtraceScope`

## Native runs that harm the host or later cases

Native tests change the real host, and one binary's cases share a process.
- Ask: does the test write a host-wide value (key quotas, sysctls)? Other
  root processes see it until cleanup. `exclusive-if-local` only serializes
  Bazel jobs. Keep restrictive values gVisor-only.
- Ask: did a case ever hang or soft-lock a native host? Make it gVisor-only.
- Ask: does the test change the calling thread's own state (sched policy,
  nice, credentials) and ignore a failed restore? Run it in a `ScopedThread`
  so the change ends with the thread.
- Ask: does the case assume clean global state that other cases in the
  shard share (ephemeral ports, IPC ids and counters, the mount count,
  cgroup membership)? Assert relative to a baseline read first, restore
  what it changes, and close every FD so `--gtest_repeat` can't exhaust them.

## Tests that hang instead of failing

A regression must fail in seconds, not at the Bazel timeout.
- Ask: does every blocking wait have a deadline? Pass an expired deadline
  when the expected result is an error, so a wrong success fails at once.
- Ask: after an `ASSERT` returns early, does a `ScopedThread` join a worker
  that is still blocked? Use `EXPECT` where recovery code must still run,
  and `ASSERT` where the next step would block.
- Ask: does the side that may exit own the pipe write end, so the reader
  sees EOF? Is the unused end closed after fork? To check, inject one
  failure (a failed `TIOCSPGRP`, `EPERM` from `capset`) and see whether the
  test fails in seconds or blocks.
- Ask: is kill-and-reap registered right after fork, as `ForkAndExec` does?
  Does a stopped child get `SIGCONT` in cleanup? Does a tracee exit when its
  parent dies (EOF on a pipe)?
- Anchors: `test/util/multiprocess_util.cc` `ForkAndExec`

## Failures that abort the binary or hide errors

A failure must fail its own case and say why. Aborting the binary hides
the cases after it, and a discarded error lets a broken setup or cleanup
pass silently.
- Ask: can a helper end the whole binary (`ValueOrDie`, `TEST_CHECK` in the
  parent, a throwing parse such as `std::stoi`, Go `log.Fatalf`)? Return
  `PosixErrorOr` or an error. Use `Errorf` where later checks are
  independent of this one.
- Ask: is any setup, cleanup, or readiness error discarded? Does a wait
  helper return nil on timeout, or the test continue after a failed create?
- Anchors: `test/util/posix_error.h` `PosixErrorOr`, `test/util/logging.h`
  `TEST_CHECK`

## Forked children and threads

After `fork` in a threaded process, only async-signal-safe calls are
allowed. Memory that another thread or a cloned child uses must outlive
that use.
- Ask: does the child use only `TEST_PCHECK` (not gtest or `ASSERT`),
  `SleepSafe` (not `usleep`), and `_exit` (not `exit` or a return)? Does it
  allocate (`std::string`, `JoinPath`)? A `CLONE_VM` child without
  `CLONE_SETTLS` shares `errno` with the parent thread.
- Ask: does a cloned thread's stack, or a registered rseq area, live in a
  frame that returns before the thread exits?
- Ask: do threads capture an RAII owner (`AutoSem`, a socket) by reference
  while another thread releases it? Pass the raw id by value.
- Anchors: `test/util/logging.h` `TEST_PCHECK`, `test/util/time_util.h`
  `SleepSafe`, `test/util/multiprocess_util.h` `InForkedProcess`

## Save/restore variants

In `_save` and `_save_resume` targets, every passing `SyscallSucceeds*` and
matching `SyscallFailsWithErrno`, and every `Open` and `FileDescriptor`
close, calls `MaybeSave()`. So do helpers such as `MmapAnon`, the
capability and signal helpers, and netlink helpers that open their own
socket.
- Ask: does an assertion depend on Sentry-local state across several
  operations (the lock order that lockdep saw, a cache)? `_save` restores
  each checkpoint into a new sandbox, so that state is lost; `_save_resume`
  keeps one sandbox. Keep the `DisableSave`, with a comment.
- Ask: does a polling loop (a `/proc` read until a state appears) checkpoint
  on each iteration? Wrap it in a scoped `DisableSave`.
- Ask: does a loop create hundreds of checkpoints? Use one round when
  `IsRunningWithSaveRestore()` is true.
- Ask: does the test assert state that restore rebuilds (per-device network
  settings)? Assert it inside `DisableSave`. A `NoSave` name suffix does not
  disable saves.
- Ask: is every blocking `read`, `write`, `waitpid`, `close`, or `fchdir`
  wrapped in `RetryEINTR`? Cooperative saves interrupt them.
- Ask: does a blocking call span a save? It restarts with its original
  arguments (a restored `FUTEX_WAIT` undoes a requeue). Restore re-notifies
  epoll interests (a spurious `EPOLLET` event), and netstack NICs other
  than TUN (veth) are gone. Use `DisableSave`, or save after workers join.
  An overlay dentry with no open FD can be dropped, so compare inode
  numbers across a save only while an FD holds the file.
- Anchors: `test/util/save_util.h` `MaybeSave` `DisableSave`
  `IsRunningWithSaveRestore`, `test/util/test_util.h` `RetryEINTR`

## Skips that hide gVisor regressions

A skip based on the result under test turns a regression into a green run.
- Ask: does the test skip because `open()`, a watch, or a version query
  failed? Probe the prerequisite separately (for example `faccessat` with
  `AT_EACCESS`), and never skip on gVisor.
- Ask: is a setup failure reported as "unsupported"? Only a confirmed
  missing facility on native Linux may skip.

## Cases that never run

- Ask: does a case end the process (a handler calls `exit(0)`)? Later cases
  in the same binary never run, and the target still reports PASS. Run it in
  a child.
- Ask: is the test's `syscall_test` rule commented out in
  `test/syscalls/BUILD` (for example `sigaltstack_test`)? Then the case
  never runs in CI.
- Ask: does the target run the changed code? A `CAP_SYS_ADMIN` test outside
  the root-run file (`mount.cc`) skips everywhere.
- Ask: does a runner filter match nothing and still report PASS (literal
  quotes in `go test -run`, `\|` as a separator, results cached without
  `-count=1`)? Does any CI host meet every precondition, or does the test
  skip everywhere (a module like `rdma_rxe` that CI lacks)?
- Ask: can the target reach the case at all? The native variant runs
  without overlay, so an `IsOverlayfs()` branch runs natively only if the
  test mounts one. runsc variants map one UID and GID with `setgroups`
  denied, so a case that needs supplementary groups in the gofer
  (`ConnectWithGroups`) skips on every runsc target. Don't set
  `allow_native = False` to avoid a native skip: extend the runner or
  build the fixture in the test.
- Anchors: `test/syscalls/BUILD`, `test/runner/defs.bzl`,
  `test/runner/main.go` `GidMappingsEnableSetgroups`

## Ordering and weak oracles

- Ask: does a `sleep` set the order? Wait for observable state instead (a
  published TID in sleeping state, `FIONREAD` at zero, a handshake, a
  control FD in the same `poll`). To show the race, delay one party
  natively (the observer, the child) and watch the case fail.
- Ask: does the oracle also accept the broken result? Examples: `EAGAIN`
  that would also hide discarded data, an empty signal handler that never
  records entry, a counter read after the packet already left, a
  page-aligned address that skips the new branch, the same value written
  twice, a helper that returns zero for a missing row.
- Ask: can a background helper (timer, reconnect loop) act during a
  passing case and change what it observes?
- Ask: name a plausible wrong implementation. Which assertion fails on it?
  Cases that pass anyway: a fresh socket created after `setns`, `ECHILD`
  with no other child, an output field that already holds the expected
  value (preset a sentinel), a `/proc` file that gVisor serves as a static
  empty file, and an error message that contains the expected string.

## Cost that scales with pages, tracing, or saves

A test must fit its CI budget on 64 KiB pages, under `--strace`, and in
save variants, not only on an amd64 workstation.
- Ask: does a loop or buffer scale with the page size (one-byte writes to
  fill a page, a KCOV buffer that must be page-rounded)? Does it allocate
  more than a worker has (over 2 GiB)?
- Ask: does a loop issue thousands of syscalls that `--strace` logs, or a
  `MaybeSave` per iteration? Use the smallest count that reproduces the bug.
  GoogleTest copies each parameter at registration, so large buffers in
  parameters cost memory before any case runs.

## Build, lint, and sanitizers

- Ask: does each new symbol have a direct include, and its target in the
  test's BUILD `deps`? CI runs clang-tidy `misc-include-cleaner`.
- Ask: does it build with `-Werror`? `kPageSize` is unsigned
  (`sign-compare`). GCC rejects a literal null buffer with a nonzero size;
  use `syscall(SYS_read, ...)`.
- Ask: does it build for arm64? No `cpuid.h` (use `GetCPUVendor`), `%x`
  operands for system registers.
- Ask: does it call into a code buffer? Call it through a
  `NO_SANITIZE_CFI` wrapper (as `CallFunc` in `mmap.cc` does), which
  disables `cfi` and `kcfi` checks.
- Ask: does one target set its own C++ dialect (`-std=c++20`)? That is an
  ODR violation against the C++17 Abseil build. Don't add it.
- Ask: Linux-only code in udp_socket.cc under `__linux__` (Fuchsia builds
  it)? Initialized buffers (MSan), valid enum values (UBSan)?
- Anchors: `test/util/test_util.h` `GetCPUVendor` `NO_SANITIZE_CFI`,
  `test/syscalls/linux/BUILD`

## Test placement and runner changes

- Ask: is the case in the file for its syscall surface, not in a new file
  by theme? Does it reuse helpers (`FileDescriptor`, `TempPath`,
  `ForkAndExec`) instead of a new copy?
- Ask: does it mount tmpfs itself? The rule can ask for the variant
  instead: `add_overlay = True` adds an overlay variant, and `use_tmpfs =
  True` runs the test on tmpfs (and drops the `_shared` variant). Without
  them, the runsc variants are gofer-backed. `TEST_TMPDIR` is `/tmp` only on
  tmpfs (`use_tmpfs` rules and `_fuse` variants); otherwise it is a
  directory of its own, so don't hard-code `/tmp`.
- Ask: does a change to `test/runner/main.go` serve one test? Move that
  fixture into the test. Does it keep per-case directories private?
- Ask: does a new runner flag apply only to the variants that need it (for
  example only host networking or native), and tolerate an unwritable
  sysctl the way the test's own fallback does?
- Ask: does the test state its machine needs in the `syscall_test` rule
  (`requirements = test_requirements(cpus = 2)`)? Only
  `tools/bazeldefs/exec.bzl` sets execution properties, and internal rules
  translate the macro arguments. Does the test guess a host feature from
  the kernel version? A fact that the runner knows goes to the test as a
  flag or env var.
- Ask: does a netlink helper add `RTA_LENGTH` instead of `RTA_SPACE` to
  `nlmsg_len`? gVisor then returns `EINVAL`, and Linux accepts it.
  `NetfilterBoundSocket` sets `NETLINK_CAP_ACK` on native only; check reply
  lengths on a `NetlinkBoundSocket`.
- Anchors: `test/runner/main.go`, `test/util/temp_path.h` `NewTempAbsPath`,
  `tools/bazeldefs/exec.bzl` `test_requirements`, `test/util/fuse_util.h`
  `RunFuseServer`, `test/syscalls/linux/socket_netlink_netfilter_util.cc`

## Environment matrix

- Native runner: root vs non-root, `--container=true` (single UID map),
  unprivileged Docker with read-only `/proc/sys`.
- Kernels from 4.14 to 7.1; Ubuntu builds of one version can differ.
- File systems: ext4, XFS, tmpfs (with `huge=`), overlay.
- Platforms: ptrace fault metadata differs.
- Hardware: 64 KiB pages on arm64, 5-level page tables (57-bit addresses).
- Builds: race-enabled runsc and `--strace` runs are slow; glibc 2.28 to
  2.30 and musl differ in which headers define kernel types.
- Network: netstack vs hostinet (`IsRunningWithHostinet`). Variants:
  `_save`, `_save_resume`, aarch64, Fuchsia, sanitizers, lockdep, checklocks.

## Design rules

- "Test placement and runner changes" has the placement rules; the design
  lens reads it too.
- A syscall test compares gVisor with Linux; don't add one that can't pass on Linux.
- Benchmarks scale with `b.N`; a run-once workload calls
  `harness.SetFixedBenchmarks()`. Keep an existing benchmark name (dashboards
  use it) and add a parameterized form as a new benchmark.
