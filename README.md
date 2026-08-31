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

## Current state: founding documents, zero mechanisms

This is deliberate, and it is the single largest lesson of
truth-ledger v1: **refusal before mechanism.** The order of first work
is binding and lives at the end of
`docs/governance/constitution.md` — ratify, file the first complaint,
build the first gate that turns red on it, then stop.

## Read order

1. `docs/scope.md` — what this refuses to be (5 refusals)
2. `docs/governance/constitution.md` — how anything enters (6 rules,
   each priced by a named v1 failure)
3. `docs/registers/prefixes.md` — the one register that exists
4. `docs/complaints/README.md` — the door mechanisms enter through
5. `AGENTS.md` — conduct for agents working here
