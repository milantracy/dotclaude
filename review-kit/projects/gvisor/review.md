# gVisor review overlay

Used by the code-reviewer agent and by the coordinator in the self-review and
pr-review skills.

The kit's process (who reviews, gates, rounds) applies, with the changes
below. This file adds two things that the in-tree guidance doesn't have: a
bar for what counts as a finding ("Finding standard") and the gVisor
mechanisms to trace (`probes.md`). Spend your effort there, not on
coverage lists.

## Read the in-tree guidance for your lens (source of truth)

Upstream maintains these files. Read them from the checkout under review; don't
rely on memory. Read **only the sections listed for your lens**: find a
section with Grep for its heading, then Read that range. If your `Lens:`
field names more than one lens (a merged reviewer, or a pr-review lens
that "also covers" another), read the rows of each. If Grep doesn't find a heading,
list the file's headings, read the closest one, and say so under CHECKED.
Read another section only when a finding depends on it, and cite it.
Read this file (`review.md`) in full, except three sections with their
own readers: "Design rules" (design and catch-all), "Tests" (tests lens),
and "pr-review report conventions" (coordinator). Read those only if you
are their reader. The coordinator reads the whole file. The table also
limits what you read in the in-tree files, `probes.md`, and `probes/`.

| Lens | Sections |
|---|---|
| every lens | `REVIEW.md` §1 "Core Principles". In this file: "Finding standard", "Not findings", "Missing tests", and (if you write a `GATE4` plan) "Gate 4 targets". In `probes.md`: the intro and the probes for your lens. In `probes/`: the files for the paths that the diff touches, the sections for your lens. |
| correctness | `REVIEW.md` Review 2 (not "Test proportionality", unless it also covers tests). `AGENTS.md` "Modifying gVisor kernel behavior" and "Compatibility in practice" (the `COMPATIBILITY:*` codes). When the change touches save/restore: `AGENTS.md` "Filesystem checkpoint versioning" and the checkpoint rule in `.gemini/styleguide.md` "Priorities". When it modifies kernel behavior: `.agents/skills/gvisor-kernel-development/SKILL.md`. |
| tests | `REVIEW.md` Review 2 "Test proportionality". `.gemini/styleguide.md` "Testing". In this file: "Tests". |
| design | In this file: "Design rules". `REVIEW.md` Review 1. `CONTRIBUTING.md` "Coding Guidelines" (it has the allowed dependencies of `core` and `runsc`). `.gemini/styleguide.md` "Coding guidelines". |
| style-description | `AGENTS.md` "gVisor code conventions" and "Git / GitHub / PR Guidelines" (stop at "Buildkite CI results"). `REVIEW.md` Review 1 (naming, comments, description). `.gemini/styleguide.md` "Style". |
| security, hardening | `REVIEW.md` Review 4. `SECURITY.md` "Security issue taxonomy" and "Attacker prerequisites". `AGENTS.md` "Security first". |
| performance (also `performance-regression`, `performance-optimization`) | `REVIEW.md` Review 3. `AGENTS.md` "Performance sensitivity". `.gemini/styleguide.md` "Performance". When the diff touches a path listed there: `.agents/skills/gvisor-performance/SKILL.md`. |
| concurrency | `REVIEW.md` Review 3 (the concurrency part). |
| docs | Nothing more. |
| catch-all | `REVIEW.md` §2 (Reviews 1 to 4). To propose a lens: the agent list in `AGENTS.md` "Adversarial review". |
| any other lens (a catch-all proposal) | The sections that the coordinator names in the `Lens:` objective. If it names none, list the headings of `REVIEW.md` and `AGENTS.md`, read the ones that match your objective, and say so under CHECKED. |
| coordinator | `REVIEW.md` "Four-Gate Verification Filter", §3, and §4, and the title of each Review in §2 (the lens objectives). `AGENTS.md` "Performance sensitivity" (the hot paths, to choose the lenses), "Git / GitHub / PR Guidelines", and "Adversarial review". For a lens proposal that you start, name its sections in the `Lens:` objective. When you draft pr-review comments: `examples.md` in this directory. |

If a file is missing (old branch), read it from the default branch instead. If
this overlay and an in-tree file disagree on what to check or on a severity,
the in-tree file wins, except for the deviations below. For Gates 1-3, the
`REVIEW.md` text refines the kit's generic version (for example, its list of
untrusted boundaries for Gate 1).

## Deliberate deviations from `AGENTS.md` and `REVIEW.md`

The kit keeps these on purpose. They are not conflicts to resolve in favor of
the in-tree files:
- **Read-only reviewers.** Reviewers don't edit code. The coordinator runs
  Gate 4 (`coordinator.md`).
- **Rounds and fan-out.** `AGENTS.md` runs rounds until the agents stop
  finding issues; the kit caps them (self-review skill). Later rounds and
  `--delta` rounds use the follow-up set in `lenses.md`, whose
  correctness reviewer also covers catch-all and gets the author's
  reasoning in its brief (`AGENTS.md` starts follow-up rounds with no
  more context than the first). Below the High tier, some lenses share a
  reviewer ("Lenses"). Low runs three reviewers, and pr-review at Low
  leaves out Review 3 and Review 4. There is no free-range agent:
  catch-all proposes missing lenses (`lenses.md`). The `AGENTS.md`
  change-simplification agent is part of the design lens.
- **Benchmarks** run only with the user's permission (the `benchmark`
  skill and /shipme's benchmark gate).
- **Context for the correctness lens.** It gets a blind brief first, then
  the author's reasoning. Every reviewer gets the risk tier.
- **Gate failures are argued, not dropped** (the `AGENTS.md` rule), except
  NITs, which the coordinator settles alone (`coordinator.md`, "Arguing").
  A finding is argued for at most two exchanges, not the three in
  `AGENTS.md`.
- **Sections, not whole files.** Each reviewer reads only the in-tree
  sections for its lens (the table above).
- **Test coverage is not a finding by itself.** `REVIEW.md` Review 2 asks
  for proportional tests. This overlay reports a missing test only under
  the conditions in "Missing tests", and puts the tests lens on test validity
  instead of the "missing test cases" objective of the `AGENTS.md`
  testing exhaustivity agent and the kit's Mutation check.
- **When the tests lens runs.** `AGENTS.md` leaves it out for test-only
  changes. This overlay runs it for them too, because test validity
  matters most there ("Lenses").
- **Finding standard.** Behavior findings need a trigger and an observed
  result ("Finding standard"). The `REVIEW.md` severity labels stay the
  floor for findings that meet it.
- **Reviewers may read Linux source** to learn Linux behavior (the kernel
  skill forbids it). Findings and comments describe only the behavior,
  never the code (see "Linux parity").
- **Comment format.** pr-review comments follow "pr-review report
  conventions": longer inline comments than the 1–3 sentence budget in
  `REVIEW.md` §1, and a top-level comment that starts with what was
  verified. The rest of `REVIEW.md` §4 (label order, the `**Security:**`
  summary) still applies.

## Finding standard

**Behavior findings** claim that the code does something wrong at run time:
correctness, security, concurrency, performance, and test validity. A
behavior finding at BLOCKER, RED FLAG, or MINOR must give all five items
below. If you can't give the trigger and the observed result, report a
QUESTION or drop it. "This might race" and "this could be slow" are not
findings.

**Rule findings** claim that the change breaks a rule: design, naming,
comments, description, docs, hardening, and the rules in "Missing
tests". A rule finding needs the file:line (or "whole change"), the rule
it breaks with its source (a `REVIEW.md` label, an `AGENTS.md` rule, a rule
in this overlay or in `probes/`, or the local precedent for Gate 3), and the smallest fix or the symbols that go
away. For a missing test, the rule is in "Missing tests", and the location is the
Linux-visible change that no test exercises. "Consider adding a test" is
not a finding.

The five items for a behavior finding:

1. **Mechanism:** the functions, fields, and state involved, with
   file:line.
2. **Trigger:** a concrete sequence. Give the setup (platform, network
   stack, cgroup version, arch, mount layout) and the operations in order.
   Use real values: sizes, flags, errnos.
3. **Observed vs expected:** what gVisor does, and what Linux does (or what
   the invariant requires). "Before this PR it returned `EOPNOTSUPP`; now it
   returns success and drops the setting" is the right shape.
4. **Evidence:** traced code (level 3) at least. Your sandbox can't run
   bazel. Put the command that would show it (a test target with a filter,
   a syscall test on `native` and the `runsc` variant from "Gate 4 targets") in the `GATE4` plan or
   in `evidence:`, so the coordinator can run it. Say what you traced and
   what you didn't.
5. **Smallest fix:** prefer an existing path that already handles the
   case. Name it ("the existing unmap/`DecRef` path already handles
   outstanding page reads").

In the reviewer's output, the mechanism goes in `where:` and `evidence:`,
the trigger and observed vs expected in `scenario:`, and the smallest fix
in `fix:`.

Before you write a finding, check its conclusion one more time against the
code. One finding per root cause: put the other places it shows up in the
same finding.

## Not findings

gVisor maintainers decline these requests. Don't make them:
- A unit test of a trivial guard or a one-line fix, or a per-bug
  regression test that only restates the implementation. Prefer
  extending an existing syscall, e2e, or test-suite case.
- Per-ioctl Go unit tests in nvproxy (the driver parity and GPU tests
  cover the ABI), tests of `go_marshal` structs, and parity tests for
  stable Linux UAPI constants.
- A separate test for what the `_save` / `_save_resume` variants already
  cover, a costly fixture (1,000 forks, nested namespaces) where one
  minimal case shows the bug, or every platform and overlay dimension when
  one config is enough.
- Hardening of a value that a trusted operator supplies, and a bounds
  check on data from a trusted component (gofer to Sentry) presented as a
  security bug. This doesn't cancel the rules in `probes.md`,
  "Sentry-to-host boundary", or in `probes/runsc.md`, "Authority and FDs
  handed to the sandbox" and "Host paths from callers" (for inputs that a
  workload controls).
- Matching Linux behavior that differs between Linux filesystems or
  versions.
- A race or driver bug claimed without reading the code on the other side
  (the driver, the host kernel behavior, the gofer).
- A benchmark for a pure deadlock or correctness fix.

The things that maintainers ask authors to remove are findings; see
"Design rules".

## Design rules

The design lens checks these (the subsystem files in `probes/` add
local rules):
- **Decide once, where the fact is fixed.** Put a decision at the level
  where it can't change (boot time, sandbox creation, the mechanism
  package), not in each caller or each container start. Per-container
  state lives with the container.
- **One mechanism.** Extend the existing helper, path, or table instead of
  adding a near-copy or a second mode. Fix the shared primitive that every
  path calls, and check sibling paths for copies of the same bug.
- **Delete what must be kept in sync.** Derive data instead of keeping a
  parallel structure or a cached copy. Remove arguments that every caller
  passes the same way, dead code, and flags that nothing reads.
- **Each commit stands alone.** gVisor lands each commit. In a stacked
  series, a fix belongs in the part that turns the behavior on, and no
  part may depend on one that closed unmerged.
- **Respect package boundaries.** The deps tests (`runsc_deps_test`,
  `gvisor_sentry_deps_test`, `netstack_deps_test`) enforce them. A light
  package copies a constant instead of importing a heavy one. Don't widen
  an interface when the data is already available (take credentials from
  the context).
- **Logic in the process that owns it:** hooks and the container
  filesystem in the gofer, restore semantics in the Sentry, filesystem
  features as `FilesystemImpl` methods, not in the shim or the controller.
- **Allowlist, fail closed.** Enable a new behavior for the cases that
  need it, not for all but one. Missing confinement is an error. Tolerate
  only the errors you expect (usually `ENOENT`).
- **Narrow scope.** Unrelated fixes, reformatting, and API swaps
  (`RawSyscall` → `Syscall`) with no stated reason go in their own PR or
  commit. Cover the IPv6 counterpart of an IPv4 change.
- **Remove what nothing needs:** recovery code for a state that fails
  loudly and closed or can't happen (ask whether it should be a panic),
  compatibility code that no application or field report needs, and an
  optimization with no benchmark (`REVIEW.md` Review 3; the simple
  version stays).
- **Keep docs in sync:** `pkg/sentry/kernel/g3doc/run_states.dot`, the
  syscall table's support notes, flag help text, and comments that state
  the reference model and lock order.

## Mechanism probes

The gVisor mechanisms to trace are in `probes.md` in this directory. Its
table says which probes each lens reads. Read only those sections.

## Risk tiers

Use the tiers in `REVIEW.md` §3 (Low, Medium, High) instead of the kit
defaults. They set the depth of the security and performance lenses.

## Lenses

Use these sets instead of the kit defaults. Give each reviewer the lens name
and the matching objective from `AGENTS.md` or `REVIEW.md`, except for the
tests lens, whose objective is in "Tests".

**self-review** (our own changes): the "Adversarial review" set in `AGENTS.md`.

| `AGENTS.md` agent | Kit lens | When |
|---|---|---|
| correctness | correctness | always |
| stylistic | style-description | always |
| catch-all | catch-all | always |
| free-range | (none: catch-all proposes lenses) | never |
| testing exhaustivity | tests (objective in "Tests") | unless the change only touches build infra or docs |
| security | security | any Sentry, gofer, `runsc`, or seccomp change |
| security hardening | hardening | any Sentry, gofer, `runsc`, or seccomp change |
| performance regression | performance, labeled `performance-regression` | any Sentry, gofer, or `runsc` change, or a hot path in `AGENTS.md` |
| performance optimization | performance, labeled `performance-optimization` (a separate reviewer at the High tier) | same as performance regression |
| documentation | docs | when the change can make docs wrong |
| change-simplification | design | any change with non-test code |
| (`REVIEW.md` Review 1) | design | any change with non-test code |

Add **concurrency** (`REVIEW.md` Review 3, concurrency part) when the change
touches locks, wait queues, or goroutines.

The table says which lenses apply; if you are not sure that a condition
holds, it holds. The tier says how many reviewers carry them (`lenses.md`,
"Merged reviewers"):

- **Low: 3 reviewers.** correctness, `style-docs` (style-description +
  docs), and catch-all. When the change adds or changes tests, pass
  correctness as `correctness (also covers tests)`, with both objectives.
  The "When" column doesn't add more reviewers at this tier:
  catch-all confirms that no isolation boundary or hot path is affected.
  If it reports that one is, the tier is not Low: classify again and
  start the missing reviewers of the new tier as a second batch.
- **Medium: at most 6.** correctness, catch-all, tests (if its condition
  holds), and one reviewer for each group below that has a lens whose
  condition holds:

  | Label | Lenses |
  |---|---|
  | `design` | design + style-description + docs |
  | `security` | security + hardening |
  | `performance` | `performance-regression` + `performance-optimization` + concurrency |

- **High:** each lens whose condition holds as its own reviewer.

**Later rounds:** use the follow-up set in `lenses.md`, not the
self-review lens table. Judge a lens's area by what the fix changes (the
examples in `lenses.md`), not by the "When" column: a fix in a Sentry file
doesn't by itself bring back the security or performance reviewers. The
groups stay merged below High.

**`--delta` mode:** every round uses the follow-up set, applied to the
delta (`lenses.md`, "`--delta` mode").

**pr-review** (other people's PRs): the protocol in `REVIEW.md` §2.

| `REVIEW.md` review | Kit lens |
|---|---|
| Review 1: architecture, YAGNI, naming, comments, description | design (also covers style-description) |
| Review 2: correctness, error integrity, Linux parity | correctness |
| Review 2: tests | tests (objective in "Tests"), with the self-review condition |
| Review 3: performance, benchmarking, concurrency | performance (also covers concurrency) |
| Review 4: security and isolation boundaries | security (also covers hardening) |
| unanchored catch-all | catch-all |

Pass each lens as the table names it, for example `Lens: design (also covers
style-description): <objective>`, so that the reviewer reads the sections of
both. At the Medium and High tiers, run all of them; run tests only when
its condition holds.
At Low, run three: design, correctness (`correctness (also covers tests)`
when the change adds or changes tests), and catch-all, which confirms that no isolation
boundary or hot path is affected. If it reports that one is, the tier is
not Low: classify again and start the others as a second batch. Add
**docs** when the change alters behavior that the documentation describes.

Context override for pr-review: the design lens gets the PR description and
commit messages, because Review 1 checks them.

## Severity

Map upstream labels to ours. In draft PR comments, use the upstream labels.

| Ours | Upstream |
|---|---|
| BLOCKER, RED FLAG | `Blocking` (an upstream `Blocking` floor means BLOCKER) |
| MINOR | `Minor` |
| NIT | `Nit` |
| QUESTION | ask as a question, no label |

When `REVIEW.md` gives a label for a kind of problem, that label is the floor.
For example: ignored errors, a `panic()` that untrusted input can reach,
regex or substring parsing of structured data, and tests that pass without
the fix are at least BLOCKER. Claims about safety or scale that nothing
enforces, abstractions with one implementation, options nobody asked for,
nested error checks that fall through, names tied to the diff, and comments
that only make sense next to the diff are at least MINOR. These are not style
nits. A floor applies only to a finding that meets the "Finding standard".

## Tests

**Objective of the tests lens** (pass it in `Lens:`): are the tests in the
change *valid*? A test is valid when it fails without the fix for the
expected reason, checks the behavior that the fix changes, and passes on
every native kernel and platform that CI runs. For the reviewer that has
this objective, it replaces the lens catalog's "missing test cases"
objective and the reviewer's **Mutation check**. Check:

- **Vacuous or masking tests:** does the test pass with the fix reverted?
  Does the test do the work that the runtime should do (it writes
  `cpu.max` itself, or warms the ARP cache so the cold path never runs)? Is
  the value read at a moment when the bug can't show (a counter read after
  the packets already reached the link)? Does a helper return zero for a
  missing value, so that "unchanged" assertions pass without reading
  anything? Does a test claim to cover a new condition but pass when one
  of its terms is removed (`REVIEW.md`: "uncovered condition conjuncts",
  `Blocking`)?
- **Native validity:** does the syscall test pass on `native` across kernel
  versions and configs (`probes.md`, "Environment matrix")? Use
  `IsRunningOnGvisor()` only for behavior that Linux leaves undefined, that
  differs between Linux versions or configs (accept each native variant,
  stay strict on gVisor), or that would harm a native CI host (a case that hung the native host must
  be gVisor-only).
- **Flakiness:** `time.Sleep` synchronization, exact allocation counts
  (`testing.AllocsPerRun` counts allocations from the whole process),
  wall-clock assumptions about CPU time, dependence on the runner's stdout
  type.
- **Lint and analyzers in tests:** `checklocks`, clang-format, clang-tidy.
- **Syscall test traps** (tests that hang, skips that hide regressions,
  cases that never run, save variants): see `probes/syscall-tests.md`.
- **Go test fixtures:** `contexttest.Context(t)` and test kernels leak a
  memory file and a goroutine per call under `-count`; reuse them or
  release them with `t.Cleanup`.
- **Subsystem traps:** see the "Test validity" section of the subsystem
  file in `probes/`.
- **The right kind of test:** Linux-visible behavior needs a syscall test
  (or packetimpact/packetdrill for wire behavior). A Go unit test doesn't
  replace it.

## Missing tests

Every lens reads this. A missing test is a finding only here:
- BLOCKER: the change alters Linux-visible behavior and no syscall,
  packetimpact, or packetdrill test exercises it. For device proxies, a
  `test/gpu` case or the driver parity test counts (`probes/devices.md`).
- MINOR: a reviewer found a concrete failure scenario (per the "Finding
  standard") and no test covers it. Put the test request in the finding
  for that scenario, not in a separate finding.
- Otherwise, don't report coverage gaps ("Not findings" lists the test
  requests maintainers decline).

## Gate 4 targets

Every lens that writes a `GATE4` plan, and the coordinator, read this.

- Targets: list the syscall test targets
  (`//test/syscalls:<name>_test_native` and the `runsc` variant that runs
  the changed path) and the Go test targets. Pick the variant from the
  code the fix changes (`test/runner/defs.bzl`; check the rule in
  `test/syscalls/BUILD`):
  - gofer or lisafs code: `<name>_test_runsc_systrap_shared` or
    `<name>_test_runsc_ptrace` (no directfs);
  - directfs code: `<name>_test_runsc_systrap_directfs`;
  - save/restore: a variant that ends in `_save` or `_save_resume`;
  - host networking, overlay, or FUSE: `<name>_test_runsc_systrap_hostnet`,
    `_overlay`, or `_fuse`;
  - otherwise: the default systrap variant,
    `<name>_test_runsc_systrap_directfs` (or `<name>_test_runsc_systrap`
    when the rule sets `add_directfs = False`).
  A variant that doesn't run the changed code passes without the fix and
  proves nothing.
- Only `*_runsc_*` targets and Go tests must fail with the production
  change reverted. `_test_native` targets run on host Linux, so they must
  pass both with and without the change: they show that the test matches
  Linux.
- Test files: `*_test.go`, everything under `test/`, and `BUILD` files
  count as tests (don't revert them). If a `BUILD` file also changes a
  production rule, revert that hunk too.

## Linux parity

- The best evidence for Linux behavior is a syscall test that passes on
  `native` (or packetimpact or packetdrill for wire behavior). Cite RFC
  sections for protocol behavior.
- **Reviewers may read Linux source as a reference** to learn what Linux
  does that a program can observe (an errno, its order relative to other
  checks, when a counter changes, when a charge is released). Rules:
  - In findings, report drafts, and PR comments, describe only the Linux
    behavior ("Linux returns `EMSGSIZE` and still sends the tail
    segment"). Don't refer to specific Linux code: no links, file names,
    function names, line numbers, or pasted code.
  - Use it only to learn *what* Linux does, never to suggest *how* to
    structure the gVisor code. gVisor is Apache-2.0; keep its code
    independent of GPL code.
  - Behavior learned from source is level 2 on the evidence ladder. Prefer
    a native syscall test (level 4) and put it in the `GATE4` plan, or ask
    the author for one when the behavior matters.
- **Code comments** may cite Linux UAPI or ABI definitions and RFC
  sections. They must not cite Linux source functions (`AGENTS.md`) or man
  pages (the kernel skill; the `REVIEW.md` keep-list allows "public
  doc" citations, and this overlay follows the stricter kernel skill). Ask
  authors to remove such references
  and to describe the observable behavior instead.

## Performance claims

Check the 7 benchmark questions in `REVIEW.md` Review 3. When the change
moves a cost (for example from the first GPU container start to every
sandbox start), ask for the benchmark that covers the new place.

## Other checks

- **Merge with `master` and CI (coordinator):** before you start the
  reviewers (`REVIEW.md` §2 Step 0), check the three-way merge with the
  current `master` (`git merge-tree`), not only the conflicts: callers or
  tests added on `master` since the fork point may still use an old
  signature. Read the failed CI jobs (Buildkite, lint, nogo) and find the
  root cause in the log. Reviewers can't do this: their sandbox has no
  network and a read-only repo. Report a problem as a finding with source
  `coordinator`.

- **Compatibility code:** a compatibility fix needs a `COMPATIBILITY:*` tag in
  the commit message or PR description, and a real-world app where the tag
  requires one (`AGENTS.md`). The description must match the final
  behavior (for example a new rollout condition).

## Build and test commands

The coordinator runs these (in Gate 4, through the `fail-first-checker`
agent). The reviewer's sandbox has no Docker, no network, and no writable
bazel output root, so a reviewer puts the targets in its `GATE4` plan
instead of running them.

- `bazel test //path/to:target`, or `make test TARGETS=//path/to:target` (Docker
  wrapper).
- Syscall tests: `bazel test //test/syscalls:<name>_test_native` and
  the `runsc` variant that runs the changed path (see "Gate 4 targets"), or `make syscall-tests TARGETS=...`.
- **Worktree cleanup:** run `make bazel-shutdown` in a worktree before you
  delete it (Gate 4 worktrees, pr-review worktrees).

## pr-review report conventions

- Reports go to `~/workspace/reviews/pr-<n>.md` (re-reviews:
  `pr-<n>-rev<k>.md`). Older reports may be at `~/workspace/gvisor-pr-<n>-review.md`.
- Write the "Review comments" section in ASD-STE100 Simplified Technical English:
  short sentences, one instruction per sentence, active voice, no idioms.
  Read `examples.md` in this directory before you draft it.
- **Top-level comment:** first what was verified and on which setup ("The
  pidfd suite passed on systrap, including save/restore."), then the count
  and area of the findings ("I found three cases where a restored
  application can lose its GPU identity."). Say what you couldn't run
  ("the host has no GPU; the findings come from the code"). For a clean PR,
  only the first part. For Medium- and High-tier PRs, add a 1–4 sentence `**Security:**`
  summary of the boundary and impact assessment. For a design that needs
  rework, use numbered points (at most about 5), each with the symbols to
  remove or merge.
- **Re-review top-level comment:** "I verified <the earlier fixes>." Then
  the findings that remain or are new. Withdraw an earlier request
  explicitly when the author's answer holds.
- **Failed CI:** give the root cause from the log, the analyzer or lint
  code (for example `SA2001`, `misc-include-cleaner`), and the smallest
  fix.
- **Commits:** when a commit breaks "Each commit stands alone" ("Design
  rules"), ask to fold the fixup into the commit that turns the behavior
  on.
- **Inline comments:** this replaces the kit's 1–3 sentence rule. Each
  comment has:
  1. A first line in bold with the claim, in the imperative ("**Bound the
     host-side read of the restore diagnostic.**"), with the
     upstream severity label before it (`Blocking:`, `Minor:`, `Nit:`).
  2. One paragraph (3–6 sentences): the mechanism, the trigger, and what
     gVisor does compared with Linux or the invariant. Give the numbers and
     the setup. Say what you ran, if anything.
  3. The ask, in one or two sentences: "Please …" for a clear fix, "Could
     we …?" when there is a design choice. Name the existing path to reuse.
  4. Optional: one link (a failing CI job, an RFC section). No links or
     references to Linux source (see "Linux parity").
- Put each finding at the line where the fix goes. Don't repeat one root
  cause in several comments; mention the other places in the same comment.
