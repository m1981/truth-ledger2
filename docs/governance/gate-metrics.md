# Gate metrics — every gate's birth record, catches, and probation date

Per constitution C3: a gate is born with this row, counts its catches
and false alarms, and is removed by its own record if it catches
nothing by its probation date.

| Gate | Tier | Bought by | Born | Witnessed red | Catches | False alarms | Probation |
|---|---|---|---|---|---|---|---|
| `scripts/githooks/commit-msg` | engine-dev | CMP-001 | 2026-08-31 | 2026-08-31 detector 1 (seeded: the CMP-001 message itself); 2026-08-31 detector 2 (seeded: diacritic-free Polish with "oraz") | 0 | 0 (design-time: "jest" collision with the Jest framework measured by external review before any real block; word removed same day) | 2026-11-30 |

Counting rules:

- A catch is a rejected message that was genuinely Polish; a false
  alarm is a rejected message that was not. Both are one-line edits to
  this table, made in the same session that saw the event.
- "Witnessed red" cites the seeded fault that proved the gate can fail
  (C2). A gate without that cell never blocks.
- Probation dates are swept by people, not hope: **any session that
  edits a gate or this file checks every probation date first** and
  retires what its record has already killed. A false alarm is
  recorded by whoever overrides the gate, in the same commit as the
  `--no-verify` — an unrecorded override is itself a reportable event.
