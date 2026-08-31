# Feature map — the designed genome and what it costs to activate

Status: **ACCEPTED** (drafted 2026-08-31; survived one adversarial
falsification round the same day — 7 blocking findings amended before
ruling).

Ruling: ACCEPTED — operator ruling of 2026-08-31, recorded by the
agent on the operator's explicit instruction. The ruling explicitly
accepts F-1's scope bridge (an untestable sentence can never be
correspondence-checked, so F-1 polices eligibility for the one
question); F-1's gating layer therefore stands.

## Lifecycle: DESIGNED → BOUGHT → BUILT

This map reconciles day-one design with constitution C1. DO-178C's move
is transplanted whole: its 71 objectives predate every project that
meets them — nobody invents rigor per-project. Here the genome is
designed ahead; a feature is *activated* only when harm pays for it.

- **DESIGNED** — the row exists here, with its mechanics specified. No
  code for it may exist anywhere in the repository (a declared
  intention: nothing sweeps for premature code until a complaint buys
  such a sweep).
- **BOUGHT** — a filed complaint's disposition names one concrete
  mechanism and the feature id it instantiates, in the register's
  format `bought F-N: <mechanism> (date)`. A complaint buys one
  **mechanism**, never a feature wholesale (complaints/README.md); a
  feature reaches BOUGHT when its first mechanism is bought, and a
  feature with several mechanical parts needs a purchase per part.
- **BUILT** — the bought mechanism exists, was witnessed red on a
  seeded fault before it gates (C2), and has its metric row with a
  probation date (C3).
- **RETIRED** — removed by its own gate-metrics record (C3). The row
  stays, status-changed and dated; ids are never reused (C5).

Feature ids `F-N` are allocated in `docs/registers/prefixes.md`.

Each feature below names the DO-178-shaped distrust it transplants —
the concrete way projects deceive themselves that it exists to catch.

## Summary

| Id | Feature | Distrust addressed | Tier | LLM role | Status |
|---|---|---|---|---|---|
| F-1 | Spec testability lint | "we built the wrong thing, correctly" | client | proposer | DESIGNED |
| F-2 | Bidirectional traceability mirror | "the code does more than was written" | client | none | DESIGNED |
| F-3 | Test non-vacuity check | "the test passed and proved nothing" | client | none | DESIGNED |
| F-4 | Fresh-context verifier | "the author cannot see their own blind spots" | client | reviewer | DESIGNED |
| F-5 | Evidence capsules + suspect projection | "what shipped is not what was checked" | client | none | DESIGNED |
| F-6 | Gate canaries + birth metrics | "the tool lied and we believed it" | per-instance | none | BUILT (first instance) |
| F-7 | Business criticality tiers | "uniform rigor is fake rigor" | client | proposer | DESIGNED |
| F-8 | Separation canary | "the dogfood leaked into the product" | engine-dev | none | DESIGNED |

## F-1 — Spec testability lint

**Transplants:** requirements analysis, the cheapest defect source in
IV&V (a requirements defect found at requirements costs 1×; at test,
10–50×; in production, 100×+).

**Scope bridge (explicit ruling item).** scope.md asks one question —
does a sentence still correspond to the repository — and F-1 inspects a
sentence *before* any correspondence exists. The bridge argument: an
untestable sentence can never be correspondence-checked at all, so F-1
polices *eligibility* for the one question, not a second question.
Whether this bridge holds is put to the operator explicitly at this
document's ruling; if refused, F-1's gating layer is struck and only
its proposer layer survives.

**Mechanics.** Two layers with different authority. The *mechanical*
layer gates on syntax only: a sentence is **normative** iff it contains
a keyword from a declared, versioned list (default: shall, must,
always, never, only); a normative sentence containing a term from the
banned-vagueness vocabulary ("appropriate", "adequate", "fast",
"reasonable", "etc.") is red. Nothing else gates — in particular
"measurable object" and clause-reachability are judgment-shaped and are
demoted to the *LLM* layer, which proposes: it flags sentences it
judges untestable, missing `if not X` dispositions included, and
drafts their decomposition into `SC-` assertions (F-2's input) —
landing as `proposed-by: llm` artifacts per architecture §6, never
gating.

**Bought by (complaint class):** a spec sentence that could not be
tested caused rework, a dispute, or a shipped misunderstanding.

**Refuses:** judging whether a requirement is the *right* requirement
(scope R1).

## F-2 — Bidirectional traceability mirror

**Transplants:** bidirectional traceability (DO-178C §6.4.4.3 doctrine,
IEEE 29148) at grep weight. The design is inherited from the v1
spec-coverage pilot, which survived two adversarial falsification
rounds; its amendments (sorted headerless manifests, docstring-first
citations, ids as names never renumbered) are adopted as a starting
point — that history is **unverified in this repository** (the rounds
live in v1's records, not here) and the design is re-falsified at
BUILT, not trusted on citation.

**Mechanics.** Testable assertions get ids `SC-<slug>-NNN`, present
both inline in the spec and as one line of a sibling manifest
(`<spec>.sc.txt`). Tests cite the id as the first docstring line. Two
set-difference checks, one per direction: a manifest id no test cites
is a coverage gap; a cited id absent from the manifest is an orphan.
Both directions red by default.

**Bought by:** a spec assertion shipped with no test, or a test cited
an assertion that did not exist, and somebody paid for the gap.

**Refuses:** measuring *how well* a citing test exercises its assertion
— that is F-3's distrust, and beyond it, structural coverage, which is
refused outright (see "Not transplanted").

## F-3 — Test non-vacuity check

**Transplants:** the doctrine that a test which has never failed proves
nothing (v1's EPI-302; Fagan-era inspection wisdom; mutation testing's
premise).

**Mechanics.** For a new or changed test, the check materializes the
pre-change tree (`git show` into a scratch dir) and **overlays the new
test file onto it** — the test is always the new one, the code under
test always the old. The old code must fail the test, and only an
**assertion failure counts as the witnessed red**: a collection error,
import error, or missing-fixture error is an *inconclusive* run
carrying zero evidence about assertion strength (a test for a brand-new
module errors on the old tree by construction — that is not a pass of
this check), and inconclusive is reported as inconclusive, never as
red. A test green on both trees carries no evidence about the change.
Deterministic, git-only, no instrumentation. Mutation-lite (a handful
of seeded mutants on demand) may extend it later — but that extension
is a separate purchase.

**Bought by:** a green test that asserted nothing, or a planted or real
defect that a supposedly-covering test missed.

**Refuses:** coverage percentages of any kind (scope R3).

## F-4 — Fresh-context verifier

**Transplants:** verifier independence (IEEE 1012's three axes) — the
one axis an LLM can actually supply: independence of **context**.

**Mechanics.** A claim marked for verification is handed to a fresh LLM
session that inherits nothing from the author: only the claim, its
capsule recipe, and repository access. The reviewer re-derives the
evidence (runs the recipe, checks the anchor commit did what the claim
says) and files a report artifact per architecture §6 — including the
mandatory limit header: independent in context, not in failure. The
report never gates; a human disposes of it.

**Bought by:** an author-verified claim later proven false — the
author's own confirmation was the failing control.

**Refuses:** claiming IEEE-1012 independence (organizational and
financial axes are structurally absent and are declared so, not
simulated).

## F-5 — Evidence capsules + suspect projection

**Transplants:** configuration audit ("what flew is what we checked":
FCA/PCA, reproducible builds, in-toto/SLSA provenance) applied to
sentences.

**Mechanics.** A capsule binds: the sentence, the command that
evidences it, the hash of that command's output, the commit anchor, and
the watched paths. Appended to `capsules.jsonl`, append-only. Recheck
re-runs the command and compares hashes. Suspect status is a read-time
projection (architecture §2): a capsule is suspect iff git shows a
watched path changed since its anchor — nothing is stored, git already
knows.

**Bought by:** a recorded, believed sentence went stale silently and
someone acted on it.

**Refuses:** capsules over judgments ("the design is clean") — a
capsule's command must be deterministic and its output comparable by
hash, or the sentence is not capsule material (scope R2).

## F-6 — Gate canaries + birth metrics — BUILT

**Transplants:** tool qualification's premise (DO-330: never trust an
unchecked checker) and fault seeding (Mills 1972), at hobby weight.

**Mechanics.** The discipline is owned by the constitution (C2, C3);
F-6 is its instantiation record, not its source: every gate is
witnessed red on a seeded fault before it may block, and is born with a
metric row and probation date in `gate-metrics.md`. First live
instance: `scripts/githooks/commit-msg` (bought by CMP-001, witnessed
red 2026-08-31, probation 2026-11-30). **F-6 grants no standing
mandate**: every future gate still enters through its own complaint
(C1) — F-6 supplies only the birth discipline (C2/C3) that gate must
then satisfy. Calling a new gate "an instance of F-6" waives nothing.
Tier is per-instance: each gate carries its own `client` or
`engine-dev` label (C6); the discipline applies to both tiers.

## F-7 — Business criticality tiers

**Transplants:** DO-178's level A–E proportionality — rigor priced by
consequence, decided before work, not during it.

**Mechanics.** The installation carries a classification file mapping
repository paths to business criticality classes: `money`, `auth`,
`data-integrity`, `compliance`, `plain`. Client-tier gates read it and
scale: which checks run, which block versus warn. The LLM may propose a
classification from repository structure (`proposed-by: llm` artifact);
the operator ratifies it — an unratified classification means every
path is `plain` and gates stay minimal, because unearned rigor is how
alarm fatigue starts.

**Bought by:** an alarm-fatigue complaint (checks crying wolf on
trivial paths) or a miss on a path that deserved more than it got.

**Refuses:** inferring criticality silently — classification is an
operator ruling, recorded and dated.

## F-8 — Separation canary

**Transplants:** the engine/installation boundary made falsifiable
(architecture §4) — the v1 failure it prevents is documented in
constitution C4's purchase record.

**Mechanics.** Install the client tier into a sandbox with no access to
the engine repository; run a full client cycle — defined as **every
client-tier verb that exists at run time**, so the obligation grows
with the surface instead of quantifying over an unbuilt one; trace file
access; any read outside the sandbox is red. Runs engine-dev-side on
release tagging.

**Bought by:** an installation observed reading outside its repository,
or a client artifact found depending on an engine-dev file.

## Not transplanted — executive refusals

Each of these is a deliberate absence, priced:

- **Structural coverage / MC/DC** — a red-ocean tool category
  (coverage.py, commercial analyzers). Their *reports* may enter F-5
  capsules as evidence; rebuilding them is refused (scope R3).
- **Full DO-330 tool qualification** — F-6's canaries buy the premise
  at a price a business tool can carry; the full regime has no buyer
  here.
- **Three requirement levels (system/HLR/LLR)** — business software
  carries two usefully: the spec sentence and its `SC-` assertions.
  A third level is ceremony at this weight.
- **SOI audits** — there is no certification authority; its role is
  played by C3 probation (gates die by their own record) and the
  operator's rulings.
- **Validation and process assurance** — scope R1 and R4.

## Declared ceiling of this class of apparatus

truth-ledger v1's most valuable self-measurement, adopted here as a
disclosure: catches in this class of apparatus concern **form** —
correspondence, presence, staleness of sentences — not the substance
of the work the sentences describe. The measurement lives in v1's
catch-log records, not here, and is cited unverified (AGENTS.md
rule 8). A buyer reading this map should read it with that ceiling in
view: nothing in F-1..F-8 will ever say the work was good, only that
the record of it still corresponds.

## Consistency clauses

1. A feature introducing any identifier space needs its prefix row
   (C5) before first use — as `F-N` itself did, and as `SC-` now has
   (status: reserved until F-2 is bought).
2. Every LLM role in this map is bounded by architecture §6; a feature
   description cannot widen it.
3. A feature's "Bought by" class constrains the complaint that may cite
   it: a disposition citing a feature outside its class is a scope
   question for the operator, not a purchase. Because the filer of a
   complaint is the least reliable judge of its reach (CMP-001's own
   lesson), **every `bought` disposition is written or countersigned by
   the operator**, never by the agent that filed the complaint or wants
   the mechanism.
4. File formats and vocabularies named in this map (`capsules.jsonl`,
   `<spec>.sc.txt`, `SC-<slug>-NNN`, the criticality class names) are
   design placeholders, revisable without ceremony until their feature
   reaches BUILT. This differs deliberately from the CLI surface, which
   architecture §3 leaves unnamed until first purchase: a placeholder
   inside a PROPOSED map misleads nobody; a named public surface
   acquires users.
