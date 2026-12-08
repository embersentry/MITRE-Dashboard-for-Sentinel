# Detection Coverage Board — full guide

`ATTCK_Coverage_Board.html` · ~1,020 lines · one self-contained file

Part 1 covers what it does. Part 2 covers how it does it, so you can
change it yourself.

---
---

# PART 1 — FUNCTIONALITY

## 1.1 What the thing is

A single HTML file holding the complete MITRE ATT&CK Enterprise matrix
(v19.2 — 15 tactics, 222 techniques, 475 sub-techniques) with your own
detection analytics mapped onto it. For each analytic you store a
reference, a name, a OneNote link, a status, a severity, the watchlist
files it depends on, free-text notes, and the full KQL query.

It answers three questions at a glance:

- Which techniques do we detect?
- Which detections are documented, and which are just claimed?
- Where are the gaps?

It runs from a file. No server, no install, no build step.

## 1.2 The board

Fifteen columns, one per tactic, in kill-chain order. Each column holds
its techniques as tiles; sub-techniques sit collapsed underneath their
parent.

**Reading a tile**

| Element | Meaning |
|---|---|
| Grey left edge | No analytic mapped — a gap |
| Amber left edge | Analytic exists, no OneNote link |
| Green left edge | Analytic with a OneNote link — documented |
| Filled chip (right) | Number of analytics on this technique |
| `▾` and a number | Number of sub-techniques. Click to expand |

Clicking anywhere else on a tile opens the detail panel.

**Column header** shows the tactic, its TA id, a two-tone progress meter
(green = documented, amber = mapped but unlinked), and a mapped/total
count.

**Top-right counters** are the same three states across all 697 unique
techniques, plus the percentage of the matrix touched.

## 1.3 The detail panel

Opens on the right when you click a technique. Shows the technique id,
name, its tactic, and a link to its page on attack.mitre.org.

Below that, a card per analytic:

- Reference (CA-027) and name
- Status and severity chips
- The OneNote link as **Open query in OneNote**, or an amber
  "No OneNote link yet"
- **Watchlists** — the Sentinel watchlist files this analytic depends on,
  as monospace chips, or "None linked"
- Notes
- **Show KQL query** — expands the full query with syntax colouring,
  a line count, **Copy**, and **Download .kql** for that one rule
- **Edit** / **Remove**

At the bottom, the **Add an analytic** form: reference, status, name,
OneNote URL, severity, notes, a watchlist editor, and a monospace KQL
field.

**The watchlist editor** — type a name and press Enter or click **Add**;
click the × on a chip to remove it. A comma- or newline-separated paste
adds several at once. Duplicates are ignored, case-insensitively. Nothing
is committed until you save the analytic, so Cancel discards chip changes
too.

Escape or clicking outside closes the panel.

## 1.4 Toolbar

**View** — dropdown switching between customer boards. Everything on the
page redraws for that customer.

**Manage** — customer panel. Per customer: Open, Rename, **Duplicate**,
Remove, plus analytics/linked counts. Add a new one at the bottom.
Duplicate deep-copies a whole board, which is how you stand up a new
customer from your baseline rather than starting empty.

**Connection indicator** — a dot, a label, **Connect file**, and
**Reload**. Covered in 1.6.

**Search** — matches technique id, technique name, analytic names, and
watchlist names.
Auto-expands sub-techniques that match.

**All / Covered / Missing link / Gaps** — filters the board by state.

**Expand sub-techniques** — toggles every tile open or shut.

**Save** — downloads `board.json`: every customer, every analytic, every
query. This is your backup, and the file you hand to someone else.

**Save to shared file** (in the connection pill) — writes the board
straight back to the connected `board.json`, immediately, rather than
waiting for the automatic debounced write. Ctrl/Cmd+S does the same. With
no file connected it opens the picker first, so one click connects and
saves. Nothing to press if you're happy with the automatic write — this is
for when you want certainty before closing the tab.

**Import file** — accepts a board `.json` **or** a rule-export `.csv`
(see 1.8). CSV is detected by extension or by its header row, so one button
handles both. For JSON: A full board triggers the
reconcile prompt (1.7). A flat single-view file lands as a new customer
named after the file.

After a successful import the connection pill fills with a turquoise
background and reads **Imported · <filename>**, flashing twice so the
change is hard to miss. The name is stored with the board (`importedFrom`),
so it survives a reload and tells you where the data came from. Hovering
the pill shows the live connection state underneath. Connecting or
disconnecting a file clears it, since the connected file is then the
authoritative source rather than the upload.

**Export CSV** — active customer, one row per analytic, including the
Watchlists and KQL columns and any unmapped rules. Filename carries the
customer name.

**Export .kql** — active customer, every stored query in one file with
tactic, technique, status, severity, OneNote link and watchlists as header
comments.
A deployable analytic pack.

**Clear all** — empties the *current* customer only. Other customers
untouched.

## 1.5 Where data lives

Three possible homes, in priority order:

1. **A connected file** — `board.json` in your synced SharePoint folder,
   written directly by the page. Authoritative.
2. **A read-only shared file** — `board.json` fetched at startup, which
   only works when the page is served over https.
3. **Browser localStorage**, key `attack-coverage-board-v3` — always
   written, acts as the offline cache and the fallback.

The HTML file itself is never modified.

## 1.8 Populating from a CSV rule export

**Import file** also takes a CSV export of your analytics rules — the shape
Sentinel produces. Columns are found by name, so order does not matter and
extra columns are ignored:

| Column | Accepted names | Notes |
|---|---|---|
| Rule name | `DisplayName`, `Name`, `Title`, `RuleName` | required |
| Severity | `Severity`, `Priority` | maps to Informational/Low/Medium/High/Critical |
| Techniques | `Techniques`, `TechniqueIds`, `MitreTechniques` | `["T1098","T1548"]`, `[]`, `T1098;T1548` or a bare ID |
| Status | `Status`, `Enabled`, `State` | active/enabled/true → Enabled; disabled/false → Disabled |
| Description | `Description`, `Details`, `Summary` | becomes the analytic's note |
| Reference | `Reference`, `RuleId`, `CAId` | optional; a bare GUID is ignored |
| Query | `Query`, `KQL`, `RuleQuery` | optional |
| OneNote | `OneNote`, `Url`, `Link` | optional |
| Watchlists | `Watchlists`, `WatchlistNames` | optional; semicolon or comma separated |

Semicolon-delimited files (Excel in some locales) are handled, as are quoted
fields containing commas and line breaks — so descriptions can be prose.

**Before anything changes** you get a report: how many rules were read, how
many mapped and onto how many techniques, how many have no technique, which
retired IDs were remapped, which were not recognised, and which columns were
used. You then choose **Merge**, **Replace** or **Import as a new view**.

**Merging is non-destructive.** Rules are matched by reference, or by name
where there is none. An existing analytic is updated rather than duplicated,
and any OneNote link, query, watchlist or note you added by hand is kept
where the CSV has nothing for it. So the working cycle is: export from
Sentinel, import, add links, re-import next month without losing the links.

**Retired technique IDs are remapped.** Sentinel content still references
IDs that ATT&CK has retired — `T1562` Impair Defenses is the common one,
now split across `T1685`/`T1686`. The board carries a table of 74 such
remappings, each verified against v19.2, and the report lists every one it
applied. An unknown sub-technique falls back to its parent; anything still
unrecognised is reported and ignored rather than silently dropped.

## 1.9 Unmapped analytics

Many exported rules carry `[]` for techniques. Rather than discard them, the
board holds them in an **Unmapped** bucket, and an amber **Unmapped (N)**
button appears in the toolbar.

Open it and each rule shows as a normal card — status, severity, description
— plus a **Technique ID** field. Type an ID and press Enter or click
**Assign**, and the rule moves onto the board. The ID is validated against
v19.2 and run through the same remap table, so an old ID still lands
correctly. The button disappears once the bucket is empty.

Unmapped rules are included in the CSV export (with `(unmapped)` as the
tactic) and in the `.kql` export, so nothing is hidden from your reporting.

## 1.6 Sharing with the team

**Everyone** opens `index.html` from a synced SharePoint folder in File
Explorer — not by clicking it in SharePoint's web interface, which serves
HTML as a download. Then **Connect file** once, pick `board.json`, and
grant access. The indicator turns green and every change is written to
the file about a second later; OneDrive syncs it out. The permission
survives browser restarts, so it is genuinely one-off per device.

Chrome and Edge only. Elsewhere, **Export JSON** / **Import file** by
hand.

**Over https** the page fetches `board.json` on load with no Connect step,
read-only.

First time you save to the shared file you're asked for your name. It's
recorded in the file so the team can see who saved last, and it's stored
only on your device.

## 1.7 Conflicts

On load, the shared file's `updated` timestamp is compared against your
browser's. If the file is newer or equal, it's adopted silently. If
**yours** is newer, you get a prompt:

- **Merge both** — keeps everything. Customers matched by name,
  analytics matched by reference (or name where there's no reference).
  Nothing is lost. The safe default.
- **Use the file** — discards local changes.
- **Keep mine** — ignores the file this session.

Merge can't reconcile two different edits to the *same* analytic — the
existing one wins. For a small team that's fine. If you're hitting the
prompt constantly, that's the signal to move to a SharePoint list with a
real backend.

---
---

# PART 2 — HOW THE CODE WORKS

## 2.1 File layout

| Lines | What |
|---|---|
| 1–9 | Head, Google Fonts links |
| 10–248 | All CSS |
| ~250–290 | Header, toolbar |
| ~291 | `<main class="board">` — the grid mounts here |
| ~292–316 | Drawer, modal, scrims, toast |
| ~318 | `TACTICS` — the whole matrix as one constant |
| ~319 | `SEED` — the 47 pre-loaded rules |
| next ~215 lines | State, serialising, merge, file access, reconcile |
| then ~90 | Rendering |
| then ~145 | Drawer, forms, watchlist editor, KQL highlighter |
| then ~80 | Customer views |
| then ~95 | Toolbar handlers, exports |
| last ~40 | Boot sequence |

Line numbers shifted when the banner and the second data format came out, so
the table gives regions rather than exact lines. Search for the function
names below — they are stable.

No framework. No build. Plain DOM.

## 2.2 The matrix constant

`TACTICS` is a generated array, one entry per tactic:

```js
{ tid:"TA0006", name:"Credential Access", sn:"credential-access",
  url:"https://attack.mitre.org/tactics/TA0006",
  t:[ { id:"T1003", n:"OS Credential Dumping", u:"...",
        s:[ {id:"T1003.001", n:"LSASS Memory", u:"..."}, ... ] } ] }
```

Keys are short (`t`, `s`, `n`, `u`) purely to keep the file size down —
it's ~90 KB of matrix. Built from MITRE's official STIX bundle
(`mitre-attack/attack-stix-data`), so to refresh for a new ATT&CK release
you regenerate this array rather than hand-editing.

Techniques appear under every tactic they belong to, so the same id can
occur in several columns. The counters deduplicate with
`[...new Set(...)]` at line 565.

## 2.3 State shape

```js
S = {
  v: 3,
  active: "c7x2k91",                        // current customer id
  updated: "2026-09-15T14:22:08.114Z",      // ISO, drives conflicts
  updatedBy: "Antonio",
  customers: [ {id:"c7x2k91", name:"Acme Manufacturing"} ],
  data: {
    c7x2k91: {
      "T1003.001": [ { id:"CA-027", name:"...", url:"...",
                       status:"Enabled", sev:"Critical",
                       watchlists:["HighValueAssets","TierZeroAdmins"],
                       note:"...", kql:"let lookback = 15m;\n..." } ]
    }
  }
}
```

Three accessors keep the rest of the code from touching `S` directly:

```js
bag()          // analytics object for the active customer
list(techId)   // array of analytics on one technique (or [])
activeName()   // current customer's display name
wls(a)         // an analytic's watchlists, [] if the field is absent
```

`wls()` exists because records written before watchlists were added have
no such field. Every read goes through it, so old data needs no
migration.

`save()` stamps `updated`/`updatedBy`, writes localStorage,
then calls `queueShared()`. Every mutation goes through it, which is why
file-writing needed no changes scattered across the code.

## 2.4 Derived state

Coverage isn't stored — it's computed from whether `url` is non-empty:

```js
stateOf(id)   // 'gap' | 'nolink' | 'covered'    
linked(id)    // count of analytics with a URL    
```

This is why adding a OneNote link turns a tile green instantly with no
extra bookkeeping.

## 2.5 Rendering

`render()` rebuilds the whole grid on every change. With ~250
parent tiles that's well under a frame, and it removes a whole class of
stale-DOM bugs. Per column it computes coverage, builds the header and
meter, then loops techniques through `matches()` which applies
search and filter together.

Sub-techniques render inside `.subs`, hidden by CSS until `.tile.open`.
When a search or filter is active, matching sub-techniques force the
parent open so hits aren't hidden.

The drawer is separate: `open()` sets the header, `paint()`
builds the cards. `paint(i)` swaps card *i* for an edit form — same
`form()` function handles add and edit, distinguished by whether
`idx` is undefined.

## 2.6 KQL highlighting

`highlight()` walks the source with one alternation regex
(774) over comments, strings, pipes, numbers/timespans, and keywords.
Each match is escaped and wrapped in a span; text between matches is
escaped too.

Tokenising **before** escaping matters. Escape first and `"` becomes
`&quot;`, so the string pattern no longer matches. Order is load-bearing.

`esc()` is used everywhere user content reaches `innerHTML`.

## 2.7 Shared file access

Two independent mechanisms.

**Read-only** — `loadSharedSource()` does `fetch('board.json')`. This
succeeds only when the page is served over http(s); from a `file://` path
the browser blocks it as a cross-origin request and the call fails
silently, leaving the board on *Local only* until someone connects a file.

**Read-write** — File System Access API. `connectFile()` calls
`showOpenFilePicker()`, stores the handle in IndexedDB (`putHandle`, 429)
so it survives restarts, and `writeShared()` does the write:

```js
if (await handle.queryPermission({mode:'readwrite'}) !== 'granted')
  await handle.requestPermission({mode:'readwrite'});
const w = await handle.createWritable();
await w.write(asJson());
await w.close();
```

The file is always written as plain JSON.

Writes are debounced 1,200 ms (`queueShared`, 454) and guarded by
`sharedBusy`/`pending` so a burst of edits produces one write and nothing
overlaps.

## 2.8 The data file

One format, `board.json`, written by `asJson` and read by
`parseShared` — a thin `JSON.parse` wrapper kept as a named function so
there is a single place to add validation or a version migration later.

```json
{"v":3,"active":"c1","updated":"2026-09-30T…","customers":[…],"data":{…}}
```

## 2.9 Conflict resolution

`reconcile(inc, label)` returns a Promise so boot can await the
user's decision. Logic:

```js
if (localEmpty || theirs >= mine)  adopt(inc);   // no conflict
else                               show prompt
```

ISO-8601 strings compare correctly with `>=`, so no date parsing.

`merge()` is a two-level union. Customers match on lowercased name,
creating the customer if absent. Within each, analytics key on
`keyOf()` — reference if present, else name — and only
non-duplicates are appended. Existing entries win.

The prompt reuses the customer-management modal: `reconcile` swaps its
title and body, `restoreMgr()` puts them back. One modal, two jobs.

## 2.10 Boot order

`boot()`:

1. Read localStorage → render immediately, so the board is usable at once
2. Check IndexedDB for a saved file handle. If permission is still
   granted, connect, read the file, reconcile, **stop**
3. Otherwise try `fetch('board.json')`. If it resolves, reconcile
4. Otherwise mark *Local only*

Priority is deliberate: a writable handle beats a read-only copy, because
the person who connected is the one maintaining the file.

---

## 2.11 Common modifications

**Refresh for a new ATT&CK release** — regenerate `TACTICS` from the
STIX bundle. Existing analytics keep working: they key on
technique id, and any id that disappears simply stops rendering while
staying in the data.

**Change the palette** — `:root`. The base stays navy (`--brand` / `--ink`
#0A183F) with surfaces as shades of it. The semantic colours are
`--live-bright` #00D4C6 and `--live` #1DBD8E (documented), `--partial`
#EEB72B (analytic without a link), `--alarm` #F24F4F (Critical), `--high`
#FF8F5C (High), `--beam` #3C93FA (links, focus, Low severity) and `--info`
#9151B8 (Informational). `--live*`, `--partial`, `--alarm`, `--high` and
`--info` carry meaning; the rest are surfaces.

**Change CSV column detection** — the `COLS` object lists the accepted
header names per field, lower-cased with non-alphanumerics stripped by
`norm()`. Add a name to the relevant array and that header is recognised.
`mapSev()`, `mapStatus()` and `mapTechs()` convert the values; `REMAP` is
the retired-ID table, and `TECHSET` is the set of valid v19.2 IDs that
validates everything.

**The unmapped bucket** is the reserved key `__unmapped` (the `UNMAPPED`
constant) inside the active customer's bag. `render()` iterates `TACTICS`
rather than the bag's keys, so it never renders as a tile; `openUnmapped()`
points `current` at a pseudo-technique so the existing drawer and card code
work unchanged, and `assignTech()` moves a record out of it.

**Change the type scale** — every `font-size` lives in the one `<style>`
block; there is no scale variable. The tile width `--col` and the drawer
width are sized to the current type, so if you change font sizes
substantially, adjust those too.

**Add a banner** — insert a `<div>` with an `<img>` immediately before
`<header>` and give it `flex:none`. The page is a flex column, so it
slots in above the title without touching anything else.

**Add a field to analytics** — three places: the form in `form()`,
the card markup in `paint()`, and the CSV header/row in the export
(931). Old records without the field read as `undefined`, so guard with
`a.newfield || ''`.

**More KQL keywords** — append to the `KW` regex.

**Point at a different shared filename** — the `src` on line 257 and the
`fetch()` in `loadSharedSource()`.

**Move to a real backend** — replace `save()` with a POST and
`loadSharedSource()` with a GET. Everything else is untouched,
because all mutations already funnel through those two.

## 2.12 Constraints worth knowing

- **`file://` and `fetch`** — blocked by CORS. Auto-loading `board.json`
  therefore only works over https; from a synced folder people must
  click **Connect file** once per device.
- **File System Access API** — Chrome/Edge only. `FS_OK` gates it
  and the UI degrades to manual save.
- **No localStorage in some contexts** — every access is wrapped in
  try/catch; the board still works, it just won't persist.
- **Google Fonts** — two `<link>` tags. On an offline or locked-down
  machine they fail silently and the CSS fallback stack takes over.
  Delete them if that's cleaner for your build.
- **`render()` rebuilds everything** — fine at this scale. If you add
  significantly more per-tile content, revisit it.
- **Last-write-wins** — OneDrive sync is minutes, not seconds. This is
  shared storage, not live collaboration.
