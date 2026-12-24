# Sources for the subsystem probes

No reviewer reads this file. It lists the gVisor PRs (`#n`) and commits that
each section in `probes/` came from, by file and section heading. Use it to
check why a probe exists, or to prune one. When you add or rename a section,
update its entry here. Asks and bullets added later without a source PR
are not listed.

## `devices.md`

- **Driver ABI and the version tree:** #11799, #12817, #14751, #17018, #18087,
  #18630, 346de8ca11
- **Failing the way the driver fails:** #18657, #16643, c8e0b42ff1, ba53672288
- **Capability gates and seccomp:** #15736, #16643, #18630, #13644, #18087,
  #11321, b8ac9e3437, c0d2dea90a
- **Copy-in, copy-out, and pointer substitution:** #17259, #15761, #18589,
  #18657, #15741, #13101
- **Values that crash the Sentry or runsc:** #16643, 9d6be7c51d, 2629912d15
- **RM handles and object bookkeeping:** #18387, #18656, #18684, #17314,
  #18359, #18685, #16643
- **Open, release, and reference counts:** #13779, #15556, 5d14b1558d,
  ffa9a3f8e7, 3a9ba17351, a12250c829
- **Pins that outlive the driver's references:** #15741, #18387, #18589,
  #17804, #18388
- **Device save/restore and host mappings:** #9650, #14159, #18182, #18303,
  #18388, #15903, #18685, #18359, 523c82ffd0, 2629912d15
- **Host device opens:** #18359, #16421
- **Containers, shared GPUs, and per-device cost:** #15736, #17746, #17745,
  #18684, #17314, #18169
- **Test validity** (by the first words of each bullet):
  - "Per-ioctl unit tests": #14069, #17745, #18344
  - "Fakes must match requests the driver": #18081, #18344, #18387
  - "Hold one lock per class (lockdep": #18684, #18389
  - "`arch.New(arch.AMD64)` panics on arm64; use `arch.Host`": #17260, #16421
- **Environment matrix** (by the first words of each bullet):
  - "Arch: a seccomp rule that only": #16643
- **Design rules** (by the first words of each bullet):
  - "Per-container device state lives with the": #17745
  - "Reuse `simpleIoctlInfo`, `ctrlIoctlHasInfoList`, and
    `errUndefinedHandler` instead": #11321, #14711, #16418
  - "Keep one table and derive the": #18359, #2931, #17257
  - "Don't expose extra host devices to": #12945, #15741

## `fs.md`

- **lisafs wire compatibility:** #7896, #11291, #12977, #18519
- **FUSE replies and lisafs requests are untrusted:** #17783, #18224, #17326,
  #15789, 9ecb627726
- **Seccomp rules that depend on the mount mode:** #13684, #13099, #14035,
  #18234
- **Dentry caches, revalidation, and the rename lock:** #13199, #17406,
  #18595, #18036, #17989
- **Inode identity and state shared by aliases:** #16024, #17117, #18025,
  #16131, #18337
- **Filesystem save/restore:** #16425, #17975, #18151, #18289, #17117,
  b2a16eb5b4
- **Filesystem checkpoint format and version:** no source PR; from
  `AGENTS.md`, "Filesystem checkpoint versioning", and the comments in
  `fscheckpoint.proto` and `pgalloc.proto`
- **Linux-visible results: errno order and metadata:** #15305, #14073, #17896,
  #17988, #13072
- **Overlay markers and multi-step upper changes:** #14073, #12797, #16478,
  #15571, 6d278f8fc3
- **Credentials and authority at the point of use:** #18466, #18636, #16245,
  #17863, 7a397e306a
- **Sysctl and control-file I/O:** #18470, #18506, #16279, #17148, #14625
- **Per-namespace proc files:** #17051, #18479, #18555, #18506
- **splice holds `pipe.mu` across the source read:** #18433, #18476, #18598,
  #18566
- **Open, close, and inotify events:** #16024, #18126, 47654520ec, 83ecfd353c,
  c057198fd5
- **Host mappings and per-open handles:** #18491, #18381, #17839, #18449,
  #16044
- **Mount authority and mount targets:** #18046, #18474, #17789, #16872,
  e7120607f2
- **Unwinding a failed mount or filesystem construction:** #17326, #16872,
  #17988, 6a24f67cce, b8d03ce775
- **Gofer rootfs setup:** #13034, #13530, #18088, #17261
- **Page accounting and per-mount state:** #14222, #9308, #18472, #17863,
  #18479
- **Zero-length and partial transfers:** #17892, #18041, 6b4e208e47,
  392210bd0d, f1a2881c94
- **Directory offsets that getdents resumes from:** 971b6ab624, c96439ecd0,
  72c8b81586
- **cgroup counters aggregated over the tree:** #13683, 9f515f7051,
  727c8c389c, 16f043af44, 173505fa3e
- **Test validity** (by the first words of each bullet):
  - "Backing fs already fails: tmpfs returns": #13262
  - "Overlay on native: renaming a lower": #15751, #18180
  - "Save variants (`probes/syscall-tests.md`, "Save/restore variants"): a":
    #18272, #18126
  - "Identity across checkpoints: path-based stats lose": #17117
  - "Cache paths: enumerate through the FD": #16700, #18151
  - "Still passes with the fix reverted": #17783, #15789, #13683, #12855,
    #18463
  - "Mount namespaces: keep the thread locked": #18088
- **Design rules** (by the first words of each bullet):
  - "One gofer server serves all connections": #12950, #12977
  - "Fix a bug in the layer": #18444, #15773
  - "Don't gate a change on directfs": #18757, #17974
  - "Simplify locking instead of threading new": #17406
  - "`/proc/sys/net` files read and write through": #13500, #14625, #14972
  - "Document the reference model, lock order": #9308, #13199
- **Environment matrix** (by the first words of each bullet):
  - "Network stack for `/proc/sys/net`": #14972

## `kernel-mm.md`

- **Stops and fatal signals:** #13683, #18823, #15938, #16094
- **Async page loading:** #15721, #17473, #17990, #17991, #17992, #18561
- **Lock scope and bounded work:** #17253, #17842, #17949, #18486, #18489,
  #18455, #18579
- **Kernel lock order:** #17501, #17239, aba998b90a, c57f2c3786, a2ad5774b4
- **PMA extents are not pages:** #17932, #18082, #18368, #18403, #18608,
  #18610, 5032ac926d
- **Segment edits and iterators:** #17172, #16643, 91fcce4813, ae1d4ccf02,
  b6dff9b7e8
- **VMA limits and commitment:** #16105, #18481, #18493, #18535, #18536
- **Check and change under one lock:** #14401, #17127, #18086, #18331, #18646,
  #16565, a83813c497
- **Task identity across exec, exit, and PID namespaces:** #18537, #18326,
  #18455, #18489, #18466, #17013
- **Other tasks' fields and new tasks:** #13683, #17731, ca90691b28,
  d2de4e5fe1, 79075c2793
- **Errno order and capability namespace:** #16947, #17251, #18484, #18599,
  #18405, bf8486ad11, c27e40bf42
- **Guest integers and the allocations they size:** #16104, fc94225c33,
  0cd7d0778d, 52692c3647, 3382105914
- **Checkpoint lifecycle and inspection:** #16509, #17916, #18500, #18653,
  #18660, #18429, #18571
- **Checkpoint codec callbacks:** #16584, #16681, #16620, #16580, cabf43bcb2
- **vDSO clock continuity:** #14002, #18502, #18521, #18522
- **Fault state in signal frames:** #17254, #18038, #18401, #18608, #18609
- **Platform stubs and Switch:** #17938, #18411, #18585, #18775, #18401,
  #18608, #17681
- **Test validity** (by the first words of each bullet):
  - "Unit test for syscall surface, or": #13982, #17261, #18082
  - "One-page tests miss PMA batching; `ThreadGroups()`": #18082, #18331,
    #18758
  - "Platform tests leak traced stubs; stop": #17952
- **Environment matrix** (by the first words of each bullet):
  - "Host: `shmem_enabled=always` changes memfd usage; a": #17086, 2b39184b64,
    419be09f20, 15fabb96d8
- **Design rules** (by the first words of each bullet):
  - "Record a decision's state once, on": #18401, #18609
  - "Per-thread arch state goes in `arch.State`": #18038
  - "Keep a permission or ownership check": #14401
  - "When a function takes over a": #12055
  - "Pass restore-only data as arguments (`postRestore`)": #14817
  - "Use the existing accessors instead of": #18638, #18413
  - "Don't alias calls whose semantics differ": #15014, #18351
  - "Use one decision function or helper": #18326, #17945
  - "Don't put side effects in getters": #17451, #14570

## `net.md`

- **Send-buffer charges and shared queues:** #17924, #18551, #17256, #17118,
  38d67a0f71
- **Every backend after a gate changes:** #18457, #18267, #18604, #17943
- **Netstack save/restore order:** #17256, #17264, #18361, #18614, #17026,
  25a1144119, b027f39193
- **Stack and link locks during teardown:** #15189, #18541, #17929, #17930,
  #17931
- **Short buffers and netlink replies:** #18380, #18067, #18279, #18468
- **Socket namespace, owner, and live options:** #18763, #18605, #17083,
  #18744
- **Route choice for local and reply packets:** #18510, #18584, #18539
- **TCP sender and receiver accounting:** #16661, #16419, #17828, #17872,
  #17082
- **Netfilter rules and NAT state:** #18431, #18603, #18464, #18747,
  ab048a0db0
- **Packet bytes that reach a panic:** 41ccfb37af, 752de092a1, c5606b4744,
  e880b11c68, 240b114d59
- **Netlink changes: check every attribute first:** #18376, #18279,
  b83a00037a, 3ac2f8cee5, 35b79b3508
- **Option level and family match the socket:** #15064, #17101, #16279,
  f1cf95c555
- **Accepted sockets inherit listener state:** #14999, 2ffd2cdfec, 8d7493b5fe,
  7eda82e34c
- **Packets and datagrams shared across goroutines:** #17750, afa323bd30,
  bd58900fba, 96112bd75f, c2fb5b1297
- **SCM_RIGHTS and unix queue ownership:** #14785, #13816, #14999, 26e0c2990c,
  2044c34491
- **Per-packet cost:** #16886, #18584, #18494
- **Test validity** (by the first words of each bullet):
  - "Warm caches: a test that resolves": #17256
  - "Leaked workers: a test that calls": #18325
  - "Counters bumped after send: use `testutil.Poll`": #17960
  - "Timers: disable delayed ACKs; don't wait": #17867, #18084
  - "Native netlink tests: check `CAP_SYS_ADMIN`, `NETLINK_CAP_ACK`": #18067,
    #18551
  - "Fix removed: does the test still": #17929, #17930, #17931
  - "Lost wakeups: register the waiter before": 3030bcb895
- **Design rules** (by the first words of each bullet):
  - "Netstack stays usable as a standalone": #18526

## `runsc.md`

- **Saved state and which config applies:** #13741, #16744, #18059, #18124,
  #17505, #18683
- **Cgroups that runsc does not own:** #16485, #16798, #18059, #18611, #18273,
  #18768, #16238
- **What runs inside the sandbox cgroup:** #9486, #16485, #17981, #18097,
  #18612, #17904
- **Device grants match their consumers:** #17903, #17981, #18088, #17261,
  #18685, #17314
- **Mount configuration sources:** #9486, #11723, #12337, #16503, #17936
- **Restore lifecycle states:** #15721, #16509, #17451, #17488, #18156, #18312
- **Partial setup seen by sandbox handlers:** #17488, #14279, 1f9cec32e3,
  ccc363493c, 61d3a87e5a
- **Restore must not widen security state:** #17489, #18326, #18359, #18443,
  #18061, #15551, 188a756ff3, 5703c1a5a2
- **Which process owns the logic:** #13034, #13326, #17887, #17984, #17901,
  #18439, #14905, 8e113d4511
- **Seccomp filters and host-FS levels:** #13038, #15597, #17936, #17344,
  #17883, #18444, #18309, #17615, 7be4160a70, 109892937d
- **Authority and FDs handed to the sandbox:** #17098, #15654, #15655, #15597,
  #17936, #18313, #18336, #18612, #17944, #18366, 0512915a05, d81768d4c8
- **Host paths from callers:** #17329, #18119, #18176, #18177, #18780, #18094
- **Startup control flow and deps:** #9312, #14824, #18150, #18221, #16421,
  #17702
- **Checks and CI steps that cannot fail:** #18648, #16868, #16803, #18314,
  #18306
- **Internal build compatibility:** #15370, #16522, #17169, #18124, 7e57d20df2
- **Test validity** (by the first words of each bullet):
  - "Root tests skip silently in CI": #9308, #13530
  - "Reach the intended failure: an unstarted": #17429, #18313, #16368
  - "Checkpoint tests: output from before the": #17852, #18720
  - "PID 1 exit kills its namespace": #18268, #18568
  - "Don't change host state: use `CLONE_NEWNS`": #18088, #17257, #18135
  - "CI: the v2 job has a": #18313, #17261
- **Design rules** (by the first words of each bullet):
  - "Match runc on CLI semantics and": #12739, #9876, #12818
  - "Validate the config once after all": #13421, #13780, #18683
  - "A new flag must survive `Config.ToFlags`": #16368, #18326, bb42934d1b,
    7b046faafb, 5cceba93e3
  - "No mutable package-level variables set by": #18226
  - "Document the order of FD payloads": #18612, #17936
  - "Add a new option to the": #17957, #17405

## `syscall-tests.md`

- **Native kernels and host configs:** #17251, #17250, #18470, #18637, #18765,
  #18104, #14883, #13655, d14afa764b, f986152df1
- **Native runs that harm the host or later cases:** #18470, #18600, #17256,
  #18446, #18638, #6108, #13323, be8d2258a4, 177c633af9
- **Tests that hang instead of failing:** #17253, #17250, #18395, #18455,
  #18628, #17863, #9954
- **Failures that abort the binary or hide errors:** #18128, #18446, #18270,
  be8d2258a4, e27d27a826
- **Forked children and threads:** #13683, #4060, a5b10b7dd0, bd985598c2,
  f18a44a6fa
- **Save/restore variants:** #17083, #17924, #18276, #18581, #17305, #16818,
  #16957, a8ce0282b2, 1ea4a9f75e
- **Skips that hide gVisor regressions:** #18667, #18637, #18819, #18181,
  #18234
- **Cases that never run:** #18038, #18582, #11358, #18026, #17490, #16722,
  #13850, fc10d7598f
- **Ordering and weak oracles:** #18082, #18433, #18062, #17254, #18405,
  #18795, #18041, #18026, #18455, #17170, #16279, #18008, #16722
- **Cost that scales with pages, tracing, or saves:** #16478, #15554,
  2c12d34638, 126f2b7478, 3e45c1519a
- **Build, lint, and sanitizers:** #17083, #18470, #17975, #18038, #17866,
  #18084, #12426
- **Test placement and runner changes:** #12872, #12948, #6588, #11358,
  #17252, #18083, #17279, #18794, #15931, #17049
- **Design rules** (by the first words of each bullet):
  - "A syscall test compares gVisor with": #12853
