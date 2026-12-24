# gVisor review process (coordinator)

Read by the coordinator of the self-review and pr-review skills, together
with all of `review.md` (its read limits are for reviewers). Don't pass this file to reviewers: `review.md`, `probes.md`,
and `probes/` are theirs.

The kit's process (who reviews, gates, rounds) applies, with the changes
below.

## In-tree sections for the coordinator

`REVIEW.md` "Four-Gate Verification Filter", §3, and §4, and the title of each
Review in §2 (the lens objectives). `AGENTS.md` "Performance sensitivity" (the
hot paths, to choose the lenses; it still names `runsc/fsgofer`, which is
now `runsc/gofer`), "Git / GitHub / PR Guidelines", and
"Adversarial review". For a lens proposal that you start, name its sections in
the `Lens:` objective. When you draft pr-review comments: `examples.md` in
this directory.

## Deliberate deviations from `AGENTS.md` and `REVIEW.md`

The kit keeps these on purpose. They are not conflicts to resolve in favor of
the in-tree files:
- **Read-only reviewers.** Reviewers don't edit code. The coordinator runs
  Gate 4 (the kit's `coordinator.md`).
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
  NITs, which the coordinator settles alone (the kit's `coordinator.md`, "Arguing").
  A finding is argued for at most two exchanges, not the three in
  `AGENTS.md`.
- **Sections, not whole files.** Each reviewer reads only the in-tree
  sections for its lens (the table in `review.md`, "Read the in-tree
  guidance for your lens").
- **Test coverage is not a finding by itself.** `REVIEW.md` Review 2 asks
  for proportional tests. This overlay reports a missing test only under
  the conditions in `review.md`, "Missing tests", and puts the tests lens on test validity
  instead of the "missing test cases" objective of the `AGENTS.md`
  testing exhaustivity agent and the kit's Mutation check.
- **When the tests lens runs.** `AGENTS.md` leaves it out for test-only
  changes. This overlay runs it for them too, because test validity
  matters most there ("Lenses").
- **Finding standard.** Behavior findings need a trigger and an observed
  result (`review.md`, "Finding standard"). The `REVIEW.md` severity labels stay the
  floor for findings that meet it.
- **Reviewers may read Linux source** to learn Linux behavior (the kernel
  skill forbids it). Findings and comments describe only the behavior,
  never the code (see `review.md`, "Linux parity").
- **Comment format.** pr-review comments follow "pr-review report
  conventions": longer inline comments than the 1–3 sentence budget in
  `REVIEW.md` §1, and a top-level comment that starts with what was
  verified. The rest of `REVIEW.md` §4 (label order, the `**Security:**`
  summary) still applies.

## Risk tiers

Use the tiers in `REVIEW.md` §3 (Low, Medium, High) instead of the kit
defaults. They set the depth of the security and performance lenses.

## Lenses

Use these sets instead of the kit defaults. Give each reviewer the lens name
and the matching objective from `AGENTS.md` or `REVIEW.md`, except for the
tests lens, whose objective is in `review.md`, "Tests".

**self-review** (our own changes): the "Adversarial review" set in `AGENTS.md`.

| `AGENTS.md` agent | Kit lens | When |
|---|---|---|
| correctness | correctness | always |
| stylistic | style-description | always |
| catch-all | catch-all | always |
| free-range | (none: catch-all proposes lenses) | never |
| testing exhaustivity | tests (objective in `review.md`, "Tests") | unless the change only touches build infra or docs |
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
| Review 2: tests | tests (objective in `review.md`, "Tests"), with the self-review condition |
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
commit messages (because Review 1 checks them), and the performance lens gets
the PR description when present (because authors often put `benchstat` tables
in the PR body rather than the commit message).

## Merge with `master` and CI

Before you start the
reviewers (`REVIEW.md` §2 Step 0), check the three-way merge with the
current `master` (`git merge-tree`), not only the conflicts: callers or
tests added on `master` since the fork point may still use an old
signature. Read the failed CI jobs (Buildkite, lint, nogo) and find the
root cause in the log. Reviewers can't do this: their sandbox has no
network and a read-only repo. Report a problem as a finding with source
`coordinator`.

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
- **Commits:** when a commit breaks the "Each commit stands alone" rule
  (`review.md`, "Design rules"), ask to fold the fixup into the commit that
  turns the behavior on.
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
     references to Linux source (see `review.md`, "Linux parity").
- Put each finding at the line where the fix goes. Don't repeat one root
  cause in several comments; mention the other places in the same comment.
