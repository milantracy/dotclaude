# gVisor probes: syscall tests and test infrastructure

`probes.md` routes diffs to this file. Read the sections that the table
gives your lens. Report only what you can trigger (`review.md`, "Finding standard").
These probes check test validity; they add to `review.md`, "Tests".

| Section | Lenses |
|---|---|
| Native kernels and host configs | correctness, catch-all, tests |
| Native runs that harm the host or later cases | correctness, catch-all, tests |
| Tests that hang instead of failing | correctness, catch-all, tests |
| Save/restore variants | correctness, catch-all, tests |
| Skips that hide gVisor regressions | correctness, catch-all, tests |
| Cases that never run | correctness, catch-all, tests |
| Ordering and weak oracles | correctness, catch-all, tests, concurrency |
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
- Ask: limits and sysctls. Does the test assume default values for
  sched_deadline periods, `pipe-user-pages-soft` (a new pipe can have two
  slots), timer HZ (socket timeouts round up to a tick), or memlock (systrap
  already locks 20 KiB)? Is `/proc/sys` writable (Docker mounts it
  read-only, `EROFS`)? Does Yama scope 3 deny the attach?
- Ask: kernel version and config. Does the result differ on 4.14, 5.6, 5.15,
  6.1, 6.6, or 6.8? Does it need `CONFIG_TRANSPARENT_HUGEPAGE`,
  `SCHED_CLASS_EXT`, `ip6table_nat`, or UDP-Lite (removed in 7.1)? Ubuntu
  kernels with the same major.minor can differ.
- Ask: file system. XFS returns `EEXIST` where ext4 returns `ENOTEMPTY`. A
  default ACL adds xattrs to new files. tmpfs `huge=` and swap change block
  counts and `SEEK_DATA`.
- Anchors: `test/util/linux_capability_util.h` `IsIDMapped`,
  `test/util/capability_util.h` `HaveRawIPSocketCapability`,
  `test/util/test_util.h` `IsRunningOnGvisor`,
  `test/syscalls/linux/ptrace.cc` `YamaPtraceScope`
- Seen in: #17251, #17250, #18470, #18637, #18765, #18104

## Native runs that harm the host or later cases

Native tests change the real host, and one binary's cases share a process.
- Ask: does the test write a host-wide value (key quotas, sysctls)? Other
  root processes see it until cleanup. `exclusive-if-local` only serializes
  Bazel jobs. Keep restrictive values gVisor-only.
- Ask: did a case ever hang or soft-lock a native host? Make it gVisor-only.
- Ask: does the test change the calling thread's own state (sched policy,
  nice, credentials) and ignore a failed restore? Run it in a `ScopedThread`
  so the change ends with the thread.
- Seen in: #18470, #18600, #17256, #18446, #18638

## Tests that hang instead of failing

A regression must fail in seconds, not at the Bazel timeout.
- Ask: does every blocking wait have a deadline? Pass an expired deadline
  when the expected result is an error, so a wrong success fails at once.
- Ask: after an `ASSERT` returns early, does a `ScopedThread` join a worker
  that is still blocked? Use `EXPECT` where recovery code must still run,
  and `ASSERT` where the next step would block.
- Ask: does the side that may exit own the pipe write end, so the reader
  sees EOF? Is the unused end closed after fork?
- Ask: is kill-and-reap registered right after fork, as `ForkAndExec` does?
  Does a stopped child get `SIGCONT` in cleanup? Does a tracee exit when its
  parent dies (EOF on a pipe)?
- Anchors: `test/util/multiprocess_util.cc` `ForkAndExec`
- Seen in: #17253, #17250, #18395, #18455, #18628, #17863, #9954

## Save/restore variants

In `_save` and `_save_resume` targets, every passing `SyscallSucceeds*` and
matching `SyscallFailsWithErrno`, and every `Open` and `FileDescriptor`
close, calls `MaybeSave()`.
- Ask: does a polling loop (a `/proc` read until a state appears) checkpoint
  on each iteration? Wrap it in a scoped `DisableSave`.
- Ask: does a loop create hundreds of checkpoints? Use one round when
  `IsRunningWithSaveRestore()` is true.
- Ask: does the test assert state that restore rebuilds (per-device network
  settings)? Assert it inside `DisableSave`. A `NoSave` name suffix does not
  disable saves.
- Anchors: `test/util/save_util.h` `MaybeSave` `DisableSave`
  `IsRunningWithSaveRestore`
- Seen in: #17083, #17924, #18276, #18581

## Skips that hide gVisor regressions

A skip based on the result under test turns a regression into a green run.
- Ask: does the test skip because `open()`, a watch, or a version query
  failed? Probe the prerequisite separately (for example `faccessat` with
  `AT_EACCESS`), and never skip on gVisor.
- Ask: is a setup failure reported as "unsupported"? Only a confirmed
  missing facility on native Linux may skip.
- Seen in: #18667, #18637, #18819, #18181, #18234

## Cases that never run

- Ask: does a case end the process (a handler calls `exit(0)`)? Later cases
  in the same binary never run, and the target still reports PASS. Run it in
  a child.
- Ask: is the test's `syscall_test` rule commented out in
  `test/syscalls/BUILD` (for example `sigaltstack_test`)? Then the case
  never runs in CI.
- Ask: does the target run the changed code? A `CAP_SYS_ADMIN` test outside
  the root-run file (`mount.cc`) skips everywhere.
- Anchors: `test/syscalls/BUILD`, `test/runner/defs.bzl`
- Seen in: #18038, #18582, #11358, #18026

## Ordering and weak oracles

- Ask: does a `sleep` set the order? Wait for observable state instead (a
  published TID in sleeping state, `FIONREAD` at zero, a handshake).
- Ask: does the oracle also accept the broken result? Examples: `EAGAIN`
  that would also hide discarded data, an empty signal handler that never
  records entry, a counter read after the packet already left, a
  page-aligned address that skips the new branch, the same value written
  twice, a helper that returns zero for a missing row.
- Ask: can a background helper (timer, reconnect loop) act during a
  passing case and change what it observes?
- Seen in: #18082, #18433, #18062, #17254, #18405, #18795, #18041, #18026

## Build, lint, and sanitizers

- Ask: does each new symbol have a direct include, and its target in the
  test's BUILD `deps`? CI runs clang-tidy `misc-include-cleaner`.
- Ask: does it build with `-Werror`? `kPageSize` is unsigned
  (`sign-compare`). GCC rejects a literal null buffer with a nonzero size;
  use `syscall(SYS_read, ...)`.
- Ask: does it build for arm64? No `cpuid.h` (use `GetCPUVendor`), `%x`
  operands for system registers, and in Go `hostarch.PageSize` is a
  `uintptr` variable.
- Ask: does it call into a code buffer? Use `CallFunc`, which disables
  `cfi` and `kcfi` checks.
- Ask: Linux-only code in udp_socket.cc under `__linux__` (Fuchsia builds
  it)? Initialized buffers (MSan), valid enum values (UBSan)?
- Anchors: `test/util/test_util.h` `GetCPUVendor` `CallFunc`,
  `test/syscalls/linux/BUILD`
- Seen in: #17083, #18470, #17975, #18038, #17866, #18084, #12426

## Test placement and runner changes

- Ask: is the case in the file for its syscall surface, not in a new file
  by theme? Does it reuse helpers (`FileDescriptor`, `TempPath`,
  `ForkAndExec`) instead of a new copy?
- Ask: does it mount tmpfs itself? The test variants already run on overlay,
  gofer, and tmpfs. `TEST_TMPDIR` is not `/tmp`.
- Ask: does a change to `test/runner/main.go` serve one test? Move that
  fixture into the test. Does it keep user env (`GLIBC_TUNABLES`), escape
  `:` and `,` in flag values, and keep per-case directories private?
- Anchors: `test/runner/main.go`, `test/util/temp_path.h` `NewTempAbsPath`
- Seen in: #12872, #12948, #6588, #11358, #17252, #18083, #17279, #18794

## Environment matrix

- Native runner: root vs non-root, `--container=true` (single UID map),
  unprivileged Docker with read-only `/proc/sys`.
- Kernels from 4.14 to 7.1; Ubuntu builds of one version can differ.
- File systems: ext4, XFS, tmpfs (with `huge=`), overlay.
- Platforms: systrap, ptrace (fault metadata differs), KVM.
- Network: netstack vs hostinet (`IsRunningWithHostinet`). Variants:
  `_save`, `_save_resume`, aarch64, Fuchsia, sanitizers, lockdep, checklocks.

## Design rules

- "Test placement and runner changes" has the placement rules; the design
  lens reads it too.
- A syscall test compares gVisor with Linux; don't add one that can't pass on Linux. (#12853)
