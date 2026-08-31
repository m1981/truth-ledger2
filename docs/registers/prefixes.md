# Prefix register — the single allocation authority for identifier spaces

Per constitution C5: no identifier space exists before a row here.
ISO/IEC 11179's move applies: the registry is itself registered — it is
the first row of its own table, so its own staleness is somebody's job.

| Prefix / space | Meaning | Allocated | Status |
|---|---|---|---|
| (this file) | prefix allocation authority | 2026-08-31 | live |
| `CMP-NNN` | complaints, `docs/complaints/` | 2026-08-31 | live |
| `F-N` | features, `docs/features.md` | 2026-08-31 | live |
| `SC-<slug>-NNN` | spec assertions (feature F-2) | 2026-08-31 | reserved until F-2 is bought |

Rules:

- A prefix is a name, not an index: never reused, never renumbered.
- Client installations receive their own prefix at initialization, from
  this table, so two installations can never collide.
- Retiring a prefix is a row-status change with a date, never a row
  deletion.
