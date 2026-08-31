# Constitution — how anything enters this system

Status: **ACCEPTED** (operator ruling of 2026-08-31, together with
`docs/scope.md`; status line updated 2026-08-31 on operator instruction
after external review noted it still read PROPOSED).

Scope (`docs/scope.md`) says what this system refuses to be. This file
says how anything gets in. Six rules. Every rule below was bought by a
measured failure in truth-ledger v1; the purchase is named so a future
reader can check whether the reason still holds.

**C1 — No mechanism without a complaint.** A gate, register, hook, or
instrument enters only with a reference to a filed complaint
(`docs/complaints/`) naming the concrete harm that bought it.
*Bought by:* v1 accreted ~60 ADRs of machinery bottom-up from pain,
with no floor for "no" — the scope card arrived on day ~200 instead of
day 1.

**C2 — A gate proves it can fail before it may block.** Before any
check gates anything, a seeded fault must be witnessed turning it red.
A gate that has never been red proves nothing.
*Bought by:* the narrow-regex incident — a traceability check whose
regex did not know the conventions it policed reported 13 false
failures out of 15; the check itself was the defect.

**C3 — Every gate is born with a metric and a probation date.** Catch
and false-alarm counts from day one; a gate that catches nothing by its
probation date is removed by its own record. Alarm fatigue kills
verification tools faster than missing features.
*Bought by:* v1's post-commit hook, killed at 3.6% PPV; and the 1.5%
verification hit rate the system honestly reported against itself.

**C4 — The engine verifies itself only through the public surface.**
This repository's own installation uses exactly the entry points,
manifests, and client-side gates a customer installation gets. Dev-side
rigor (mutation runs, engine canaries) is additional rigor over the
engine, never a private alternative surface.
*Bought by:* an external reviewer mistook v1's internal 14-arm battery
for the buyer's cost — the two tiers were not labeled.

**C5 — No identifier space before a register row.** Any new ID scheme
(prefix, numbering) is allocated in `docs/registers/prefixes.md` before
first use.
*Bought by:* three v1 registers independently allocated EPI-001..031 to
different principles; every session locally-rationally started at 001.

**C6 — Two gate tiers, labeled at birth.** Every instrument declares
`tier: engine-dev` (lives here, never installs) or `tier: client`
(ships, minimal, scope-gated). An unlabeled instrument does not enter.
*Bought by:* same incident as C4.

## The founding exception is closed (operator ruling, 2026-08-31)

The six rules above were bought with a second currency: lessons of
truth-ledger v1, which have no register here and are not falsifiable
inside this repository. External review correctly named this an
unregistered purchase currency — a standing gap in C1. Ruling: that
currency was **valid once, at founding, and is now closed**. From this
ruling forward the only purchase currency is a filed `CMP-` complaint;
an appeal to "a v1 lesson" buys nothing.

## Order of first work (binding)

1. Operator ratifies scope + this file (one ruling, one date).
2. First complaint is filed — one concrete sentence that stopped being
   true and was not noticed, with its cost.
3. First gate: the smallest mechanical check that turns red on that one
   complaint, entering through C2 and C3.
4. Nothing else, until 3 has caught or missed something recordable.
