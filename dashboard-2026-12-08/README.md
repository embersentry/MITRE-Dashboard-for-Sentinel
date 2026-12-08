# Dashboard build — 2026-12-08

A newer dashboard than the copy in the repository root. Same data format, so
an existing `board.json` loads unchanged and the Logic App sync keeps working.

| File | Purpose |
|---|---|
| `ATTCK_Coverage_Board.html` | The dashboard. |
| `board.json` | Baseline board: 47 detections with their full KQL, across 83 techniques. Use it to start a view, or ignore it if the Logic App already populates yours. |
| `rule_import_template.csv` | Column template for the CSV import. |
| `DASHBOARD_GUIDE.md` | Full guide — part 1 what it does, part 2 how the code works. |
| `SETUP.md` | Rolling it out to a team from a synced SharePoint folder. |

## What is new since the root copy

**CSV import.** `Import file` now takes a CSV rule export as well as a board
`.json`, detected by extension or header row. Columns are found by name, so
order does not matter: `DisplayName`, `Severity`, `Techniques`, `Status`,
`Description`, plus optional `Query`, `OneNote`, `Watchlists`, `Reference`.
Quoted fields containing commas and line breaks parse correctly, and
semicolon-delimited files are handled.

Nothing changes until you confirm. The import shows what it found — rules
read, how many mapped and onto how many techniques, how many carry no
technique, which retired IDs were remapped, which were not recognised — and
offers Merge, Replace, or Import as a new view.

Merging matches on reference, or on name where there is none, so re-importing
updates rather than duplicates. OneNote links, queries, watchlists and notes
added by hand survive where the CSV has nothing for them.

**Retired technique IDs.** 74 remappings, each verified against the v19.2
matrix, covering the IDs Sentinel content still emits — `T1562` Impair
Defenses being the common one, now split across `T1685`/`T1686`. An unknown
sub-technique falls back to its parent. Anything still unrecognised is
reported rather than silently dropped.

**Unmapped bucket.** Rules exported with `[]` for techniques are held rather
than discarded, under an amber `Unmapped (N)` button. Each shows as a normal
card with a technique-ID field; type an ID and it moves onto the board. They
are included in the CSV and `.kql` exports.

**Watchlists per analytic.** A chip editor on each analytic for the watchlist
files it depends on. Searchable, and carried into both exports.

**Visual pass.** Larger type throughout, and severity now reads at a glance —
Critical, High, Medium, Low and Informational each have their own colour.
Background is unchanged.

## Interaction with the Logic App sync

The sync marks its entries `source: "sentinel"`, which is how it recognises
its own work and knows which entries to refresh or remove on later runs.

A CSV merge **preserves that marker**, so importing a CSV over synced entries
does not take them away from the sync. Without that, every synced entry a CSV
touched would become hand-added: never refreshed, and left behind when the
rule is deleted in Sentinel.

Two things from the root README's known limits still apply:

- **The edit form drops `source`.** Editing a synced entry by hand in the
  dashboard still makes it permanent. Only the import path preserves the
  marker.
- **Merge is additive.** After a sync run, prefer `Use the file` over
  `Merge`, or `Reload` before editing, or Merge can restore entries the sync
  removed.

If you run the Logic App, you probably do not need the CSV import for the
same workspace — it is there for workspaces the sync does not cover, or for
a one-off load from an export someone sends you.
