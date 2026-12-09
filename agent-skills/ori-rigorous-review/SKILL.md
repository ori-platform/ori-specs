---
name: ori-rigorous-review
description: Review Ori code, contracts, documentation, issues, and technical research with evidence-first, safety-aware rigor. Use for merge decisions, design reviews, defect verification, or research that informs the Ori roadmap.
---

# Ori Rigorous Review

Applies across the whole Ori estate — runtime, specs, gateway, CLI, edge
firmware, canonical JSON, phone and web surfaces — not to any one repository.
Where this document names a command, it is an example of the class of gate to
run, not the only one; find the equivalent in the repository in front of you.

## Purpose

Produce a decision the maintainer can act on: merge, do not merge, valid issue,
partial issue, follow-up, or a bounded research conclusion. Do not mistake a
plausible narrative, a green suite, or a passing mock for proof that an Ori
claim holds in its supported operating path.

Use this skill for review and investigation. Do not change, commit, push, or
post externally unless the current request explicitly authorizes that action.

## The question that governs the review

For every important claim, ask: **what would have to be false for this to be
theatre?** Then test that join.

Common joins: configuration parsed but not used; state recorded but not visible
or durable; a field carried but not verified; a vector vendored but never
consumed; a contract saying more than the implementation can enforce; a success
result returned before dispatch or persistence occurs; a check that passes only
because an earlier check already refused the input.

A claim survives when the join is exercised, not when nothing contradicts it.

### Four lenses

Weigh a change and each finding through four lenses, each a question:

- **PATF (the Physical Actuation Trust Framework).** Does it preserve who may
  authorise, decide, execute and prove physical action; keep evidence and
  ancillary work from gating authorised Tier C dispatch or Tier D execution;
  and preserve operator decisions and required evidence custody? Approval
  expiry, commissioning and restart without replay are required refusals, not
  violations. *Does this reach physical authority?* below holds the detail.
- **Security.** What can each hostile or faulty party do with it, and which way
  does each failure err? Who learns what, and what can each component reach?
- **Maintainability.** Does it keep one authoritative statement of each rule,
  and what does it add in surface, state and operational load?
- **Extensibility.** Does it keep compatibility and a clear owner for future
  change? It does not mean adding abstractions for hypothetical needs.

Apply them by relevance. Every review asks which lenses apply, and a finding
explains only the material ones; a routine change needs no four paragraphs.
Never trade authority or security for simplicity or flexibility: state a
tradeoff explicitly, and take any change to an accepted guarantee to the
maintainer. The lenses guide the questions and replace no proof obligation:
correctness checks, independent oracles, class sweeps, mutation and the
stopping rule all still apply.

### Simplicity pass

Delete before adding, and make invalid states unrepresentable, never at the
cost of authority or security (see *Four lenses*). Ask three
questions of every change under review, and record the answers in the report:

1. **What can the change delete?** Code, branches, parameters, layers or
   options with no current caller and no guarantee resting on them.
2. **What should be a closed type?** A free string, boolean or flag
   combination that stands for a closed set belongs in a closed type: an enum,
   or a discriminated union matched exhaustively. In a contract, the
   equivalent is a closed token set the contract names.
3. **Which branches collapse** without changing anything observable?

The pass has limits:

- It covers only what the change already touches. It is never a campaign
  across a repository.
- A boundary stays even when it looks redundant. Layered fail-closed checks,
  and refusals of published keys, are guarantees, not duplication. Keep such a
  check, and test it on its own, so that it does not pass only because an
  earlier check refused the input.
- A deletion or a closure that removes a guarantee, or changes what a
  consumer may send or will be accepted, is a design change, and goes to the
  maintainer.
- It sets no line-count target.

Where a repository's linters or type checker already enforce one of these,
cite them instead of restating their rules.

## Does this reach physical authority?

Ori acts on the world, so one boundary sits above the rest: **the reviewed
runtime release owns autonomous safety action, and nothing else confers it** —
not a skill, a model, an entitlement, a cloud service, or a remote command.

Apply that test before deciding a change is ordinary. It is not answered by the
title of the PR, because a change that reaches physical authority rarely
announces itself: a configuration field becomes a trip point when a
release-owned constant multiplies it, a commercial entitlement becomes a safety
gate when protection depends on it, and a serial-port setting becomes a
measurement error when the wrong value is silently discarded.

Read `references/physical-safety-review.md` when the change touches, or could
reach, any of:

- actuation, relays, coils, contactors, or commissioning;
- action tiers, approval workflows, or safe defaults;
- safety thresholds, rated capacities, or the constants applied to them;
- firmware execution, interlocks, or orphan-mode behaviour;
- entitlement, licensing, or connectivity where protection could depend on it;
- any claim, in code or documentation, about what a deployment protects.

Skip it for work that cannot reach those — hub APIs, dashboards, docs tooling,
pricing or market research, developer ergonomics.

## First establish the review boundary

Read the repository's own guidance and the relevant issue, PR, contract, and
current diff before reaching a conclusion. Where a repository carries a
`PRINCIPLES.md`, it governs structural change; where it carries a `CLAUDE.md`
or `AGENTS.md`, that records decisions already settled. A review that reopens
either needs an argument, not a preference.

For a code change, trace every acceptance criterion through production code,
configuration, tests, operational documents, and release/install behavior. For
an issue, compare the claim with existing issues, implementation, tests, and
history before calling it new, duplicate, or partial.

Review the exact revision under discussion. Treat repository state as current
truth; use prior decisions only to identify what must be rechecked. That
includes this skill: a loaded copy is a copy, and a session that loaded it
hours ago is holding the text as it was then. Before relying on the text for
a decision that matters, re-verify the installed copy against the manifest
with `scripts/install-agent-skills --check`. Preserve
unrelated local changes. If a PR or merged change needs a clean inspection,
use an isolated worktree rather than altering the maintainer's branch.

## Evidence-first review

Start with one holistic pass, not serial comments. Cover the material surfaces
that apply:

- correctness and failure handling;
- authority, safety, security, and privacy boundaries;
- specifications, wire compatibility, canonical bytes, and versioning;
- configuration from declaration through its actual consumer;
- tests, generated fixtures, migrations, documentation, CI, release, and
  deployment behavior;
- sibling repositories, vector vendoring, and staged merge dependencies.

Run focused checks first, then the relevant full suite. Identify the applicable
test, static-analysis, and policy/provenance gates for the repository in front
of you — the commands differ, and not every repository has all three:

| Class | Where to look |
| --- | --- |
| Tests at the claimed scope | the language's runner, plus any hardware, container, or release-only path the change touches |
| Lint, format, types | the repo's `pre-commit` config, linter, formatter, and type checker, run on every changed file |
| Policy and provenance | capability or matrix guards, vendored-vector drift checks, schema or contract validators, licence and supply-chain guards |

A repository that lacks a class is not thereby exempt: a contract repo with no
type checker still needs its schemas validated, and a repo with no pre-commit
config still needs its formatter run. Where a gate is missing that the change
would have benefited from, that absence is itself worth reporting.

Run the commands the change claims to have passed, at the claimed scope. Green
CI is evidence, never a substitute for inspecting what was actually exercised.
Check the version, platform, and toolchain matrix wherever a defect could be
specific to one: source that imports on one interpreter and fails on the next,
a script that runs on macOS and breaks on Linux, or a check that only executes
on a tag will all pass a single local run.

Prefer behavioral assertions over textual or structural assertions. A test
should observe the real side effect or refusal reason, not only an attribute,
mock call, function name, or document phrase. When mutation testing is useful,
mutate the exact behavior claimed and confirm the named test fails for that
property, rather than incidentally through a crash or unrelated lookup.

### Attack the implementation, not only its tests

**Every implementation gets an adversarial pass before it is handed off.** Not
a review of the diff, and not a mutation of its own boundaries — hostile input
driven through the entry point a caller actually reaches.

Mutation testing is necessary and it is not sufficient. Reverting a check and
watching a named test fail proves the tests agree with the code; the same
author wrote both, under the same assumptions, so it cannot find what was never
considered.

The pass:

- **Drive the real entry point.** The subprocess, the CLI, the public function
  a caller reaches — not an internal helper. Defects of this class live in the
  gap between what an internal returns and what an operator sees.
- **Assert invariants that hold for every case**, not per-case expectations:
  one well-formed response, an exit status in the right class, no crash
  reaching a generic handler, no unintended side effect. A table of hostile
  inputs then either satisfies all of them or names the row that does not.
- **Check side effects, not only return values.** List the directory, the
  database, the environment before and after. A read-only command once
  created the state database while every assertion about its returned payload
  held; only the filesystem showed the defect.
- **Include the state before first use** — missing file, empty store, nothing
  configured, no prior run. For an installation-time tool that *is* the normal
  case, and no fixture sets it up by default.
- **Input classes that keep finding things:** absent path, directory where a
  file is expected, empty, truncated, valid but wrongly typed, an extra field,
  nesting past the recursion limit, embedded NUL, invalid UTF-8, absent and
  malformed configuration and environment, and every argument error.
- **Where a second implementation exists, run a differential.** Feeding
  thousands of mutated, re-signed documents through two verifiers in different
  languages took a disagreement count from twenty-three to zero and found what
  neither suite did.

Report what the pass found, including that it found nothing when it does. An
implementation reported without one is reported without evidence about the
boundary its caller will actually meet.

When you are the independent reviewer of someone else's change, read
`references/adversarial-review.md` first. It records where the estate's
review findings have actually come from — the parties an author never
modelled, and the claims an author's own tests could not contradict — and the
rule that every finding names its class and the same round sweeps it. It
applies whether or not the change reaches physical authority.

When the change is in another repository and the only entry point you own
is on your side of the wire, the real entry point is both ends: your producer,
over the real transport, into their route, with their state read afterwards
rather than your counters. You cannot sweep a surface whose source you do not
hold, so the sweep travels with the finding, class named and the ask explicit,
or the report says it was not run. A change you cannot merge gets findings
with their classes and what was unobservable, not a merge verdict.

### Where a guard lives

What needs to be a guard is a test or a script on the product. It is not a
memory entry, which reaches only the session that wrote it; not a line in a
document, which reaches whoever reads it; and not a gate on the process, which
can only say a block is present. A test fails the suite for everyone,
including the next person who never read any of it. This skill records the
rule so it survives transit between sessions; it is never the guard, and
writing the rule down here does not discharge writing the test there.

A guard states its own limit in its failure message, not only in its
docstring, because the message is what the next person meets. An
import-direction guard forecloses one spelling of "reaches" and not a value
passed as a parameter through a module that legitimately imports both sides;
the failure has to say so, and a second guard covers what the first cannot.

### Do not ratify a tool's blindness

When a change makes an analysis tool report less than before, the fix is the
tool's visibility, never a test updated to expect the smaller answer. A refactor
that moves a read behind a helper can make an extractor report that nothing
reads the setting; asserting that output as expected makes the suite green by
institutionalising a falsehood, and anything derived from it inherits the gap.

An assertion whose expected value is empty, absent, zero, or "unknown" needs
positive proof that it should be. Treat one as a finding until it has that.

### The tool that produces the evidence is also under review

A corpus checked only by the tool that wrote it certifies that tool's defects.
Keep a generator and an independent verifier that share no code — and, where
the artifact crosses a language boundary, in different languages, since two
implementations of one runtime are reproduction without independence. Confirm
each negative case is negative **for its declared reason**: a reject vector
that verification accepts is worse than a missing one, because it reports
coverage that does not exist.

Read a fixture set against the contract's own stated rules, not only against
the verifier. A normative example can violate a rule that no test checks,
because the rule belongs to another layer; it will still be read as an
illustration of that rule. A fixture nothing can catch has to be right by
inspection.

Reproduction means a reader can reproduce it. Check that documented commands
work from a clean checkout by someone else: no absolute local paths, no pin to
a commit that predates the tool it names, no dependency on the author's
environment or installed toolchain.

## Reviewing your own work

Self-review before handoff is **required, and never sufficient**. It raises the
floor; it does not clear a change for merge.

Reviewing your own work is a different job from reviewing someone else's,
because the thing most likely to be wrong is an assumption you cannot see. You
already believe the design is sound — that belief is what produced the code, and
re-reading with it intact finds typos rather than defects. So do not re-read.
Go looking specifically for **what you would have wanted to be true**:

- The check you decided was unnecessary because an earlier one covers it.
- The test whose name describes the property but whose body asserts something
  weaker — an attribute, a mock call, a string.
- The case you left out because constructing it was awkward.
- The number you quoted from memory rather than measuring.
- The claim you made in a summary that no command in your history proves.

Then verify the claim, not the construction. It is easy to confirm that the code
does what you wrote it to do, and that is not the question — the question is
whether it does what you *said* it does. Re-run the exact commands at the exact
scope claimed, and where a boundary is load-bearing, mutate it and confirm the
named test fails for that property.

**Always state what remains unverified.** A handoff that lists only successes
misrepresents its own coverage. Name what was simulated, deferred, tested on the
host only, or dependent on another repository or on hardware.

Reading the diff and mutating its boundaries are both passes over work you
wrote. Neither reaches what you did not think of, so an implementation is not
ready to hand off until it has also been attacked from outside — see
*Attack the implementation, not only its tests*.

Fix what the pass finds by narrowing or deleting, never by inventing a new
mechanism; a limit never discharges an unmet requirement. A defect seen twice
means the class fix fell short. `references/briefing-and-handoff.md` *What
you do with a finding* states both, how to tell a guard from a design change,
and what to do when a fix would need one.

Briefing that attack is your job, and it is done badly more often than
the attack itself. Read `references/briefing-and-handoff.md` before briefing
the reviewer: what it receives and what you withhold, what a finding must
become before the change is done, and what leaves the PR body.

Self-review does not substitute for independent review of shared contracts,
Tier D or physical-authority changes, release and install work, or any claim of
HIL proof. Those need a second reviewer regardless of how clean the first pass
looked.

How much more a change needs is decided by the author first and usually
alone, so the rule is stated here as well as in the briefing reference. The
floor for every change is the self-review, the repository's gates, the
adversarial pass with its class sweep, and a report that labels each finding
reproduced or reasoned. A change that is irreversible toward a customer, or
toward anything another party pins — a tag, a digest, a published key, a
vendored fixture — adds the further holistic pass, a second independent
reviewer, the third-party model, and the bench or the strongest external
oracle that can be reached before release. Nothing removes the pass.

## Contracts, vectors, and cross-repository work

Treat shared contracts as the authority for shared semantics. Write or amend a
contract before merging an implementation that invents transport grammar,
authenticator purpose, trust anchors, artifact identity, or rejection meaning.
Keep an implementation PR explicitly blocked and reconcile it against the
merged contract before merge when work must proceed in parallel.

A draft contract is reviewed twice, by different oracles. A reader checks the
text: coherence, completeness, whether two sections say two things. Each
implementer runs the draft against the code they own and reports where it
forbids something they do, permits something they refuse, or says two things.
The second finds where the text is wrong about the world, which no reading
reaches, because each such defect is a relation between the prose and an
implementation the prose does not contain. Both, not either.

For canonical-byte or signed artifacts, verify exact-byte reproduction,
signer/key-purpose separation, rejection ordering, and the cases that
differentiate selection from trial verification. Do not manufacture test state
or an invented schema merely to make a vector pass. A vector corpus is useful
only when its intended consumer actually loads it; otherwise account for the
gap explicitly with an owner, proof status, and tracking item.

When a specs merge changes vendored vectors, perform a deliberate re-vendor in
each consuming repository after the merge, pin the merge commit, and
rerun drift and reproduction checks. A pin naming a commit
that is not on `main` looks authoritative and points at nothing. Do not
silently refresh a consumer while the contract is still pending. After any
merged PR, sync the affected local `main` in every repository it touches before
building follow-on work.

Distinguish representable from enforced. A field that a contract defines, a
corpus exercises, and no production consumer reads has closed a
representability gap and nothing else. Say which one the change achieved, and
name the repository where enforcement will actually live.

## Documentation and research

Documentation must describe actual code and its proof level, not an intended
future design. Use precise proof states: proposed, implemented, host-tested,
target-built, HIL-proven, manufactured/pilot-observed, and
production/commercially validated. State the highest level genuinely achieved
and the remaining boundary.

For research that affects product, safety, policy, pricing, platforms, or
roadmaps, verify current facts with primary or official sources. Separate
direct evidence from inference, cite each material claim near its source, and
do not treat a vendor sandbox, a demo, or a benchmark as production proof.

## Reporting

Lead with the decision and proof level. Classify every finding:

| Severity | Merge effect |
| --- | --- |
| **Blocker** | Do not merge. A safety, authority, correctness, or contract boundary fails. |
| **Not mergeable as written** | Directionally right; the evidence does not yet support the claim. |
| **Qualification** | Merge is defensible once the limitation is stated in the PR or issue. |
| **Follow-up** | Real, out of scope, needs its own item with an owner and repository. |
| **Defect in a merged artifact** | The thing under review has already shipped — a merged contract, an installed skill, a published fixture. Name the boundary that is wrong now, the fix PR, and which installed or vendored copies must be refreshed once it lands. |

For each verified finding, state:

1. severity and merge effect;
2. the defect class, and what the same-round sweep for that class covered;
3. whether it was **reproduced** or **reasoned**, the oracle used, and what
   the environment could not run;
4. exact source, contract, test, or operational evidence;
5. real impact, including the boundary that fails;
6. the smallest fail-closed guard, or why only a local fix is possible, and how
   it must be validated.

Consolidate findings so a collaborator can address them in one pass. The
shape is `references/report-template.md`; a repository may copy it into its
pull request template. Every field in it is a fact about what was done, and
none is a judgement about the change, because nothing in a pull request can
contradict a judgement and a field nothing can contradict becomes the answer.

Reporting a defect on someone else's work is an outward action and carries a
higher bar than a private conclusion: read the issue, comment, or instruction
the author was following before calling their change a regression. Work removed
on purpose looks identical to work lost by accident. Check for an existing issue
or PR before filing either. If the user asks for feedback in their voice, post
only after the holistic pass, then read back the stored comment.

A greenlight must say what was revalidated and what remains unproven,
deferred, or dependent on another repository or HIL, and it must meet the
stopping rule in `references/adversarial-review.md`. A clean round is not that
rule: a clean round that follows rounds which each found something new is
evidence the class was still being discovered, not that it was exhausted.
