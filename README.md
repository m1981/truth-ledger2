# truth-ledger2

A commercial verification engine for business software. It answers one
question:

> Does a written sentence still correspond to the repository it
> describes?

Verification, not validation — it will never tell you a sentence is
about the wrong thing. See `docs/scope.md` for the four refusals that
define the product; they are the product.

## Architecture in one paragraph

An **engine** (stateless verifier code) and its **installations** (a
copy of the tools plus local state, living inside the repository it
verifies). This repository dogfoods the engine through its own
installation, which uses exactly the public surface a client
installation gets — no private doors. Client evidence never leaves the
client's repository.

## Current state: founding documents, one mechanism

The founding principle is **refusal before mechanism** — the single
largest lesson of truth-ledger v1. One mechanism exists, and it entered
by the book: CMP-001 (the founding agent broke its own English-only
rule within minutes) bought `scripts/githooks/commit-msg`, witnessed
red before it was allowed to block. Everything else is DESIGNED, not
built: the genome lives in `docs/features.md` and activates only
through complaints (constitution C1).

## Read order

1. `docs/scope.md` — what this refuses to be (5 refusals)
2. `docs/governance/constitution.md` — how anything enters (6 rules,
   each priced by a named v1 failure)
3. `docs/architecture.md` — engine, installations, the LLM rule
   (PROPOSED)
4. `docs/features.md` — the designed genome, F-1..F-8 (PROPOSED)
5. `docs/registers/prefixes.md` — identifier allocation
6. `docs/complaints/README.md` — the door mechanisms enter through
7. `AGENTS.md` — conduct for agents working here
