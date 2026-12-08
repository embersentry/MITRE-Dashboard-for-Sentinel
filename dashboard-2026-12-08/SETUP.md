# Detection Coverage Board — shared setup

Two files, one folder, no admin involvement.

```
Detection Board/          <- a SharePoint document library folder
  index.html              <- the dashboard
  board.json              <- the shared data (created on first export)
```

---

## 1. Put the folder in SharePoint

Create a folder in the team's document library and upload `index.html`.
Don't upload `board.json` yet — you'll generate it in step 3.

## 2. Everyone syncs the library

In SharePoint, open the library and click **Sync** (or **Add shortcut to OneDrive**).
The folder then appears in File Explorer under your organisation's name.

**This step is not optional.** Opening `index.html` by clicking it in the
SharePoint web interface will not work — SharePoint serves HTML files as
downloads rather than rendering them. The dashboard has to be opened from the
synced folder in File Explorer.

Tell people to open it from Explorer and pin the tab.

## 3. Create the shared file (maintainer, once)

1. Open `index.html` from the synced folder.
2. Set up the board — customer views, analytics, OneNote links.
3. Click **Export JSON**. `board.json` lands in your Downloads folder.
4. Move it into the synced `Detection Board` folder, beside `index.html`.
5. Wait for OneDrive to show the green tick.

Anyone who opens the dashboard can now click **Connect file**, pick this
`board.json`, and they are on the team board.

## 4. Live write-back (maintainer, once per device)

Rather than re-saving and copying the file by hand every time:

1. Click **Connect file** in the toolbar.
2. Pick `board.json` from the synced folder.
3. Grant access when the browser asks.

The indicator turns green and every change is written to `board.json`
about a second after you make it. OneDrive syncs it to the team.
The connection survives restarts — you won't be asked again on that device.

Chrome and Edge only. Firefox and Safari fall back to **Export JSON** plus
**Import file**, which still works, just manually.

---

## Who needs what

| Role | What they do |
|---|---|
| Viewers | Open `index.html` from the synced folder, click **Connect file** once, pick `board.json`. |
| Editors | Same. Their edits then write straight back to the shared file. |

Anyone can work without connecting — the changes just stay on their device
until they either connect or use **Export JSON** and hand the file over.

---

## When two people edit at once

On open, the dashboard compares the shared file's timestamp against what's
in your browser. If yours is newer, it asks:

- **Merge both** — keeps everything from both sides. Customer views are
  matched by name; analytics are matched by reference (CA-012) or by name
  if there's no reference. Nothing is lost.
- **Use the file** — discards your local changes.
- **Keep mine** — ignores the file this session.

**Merge both** is the safe default. The only thing it can't do is reconcile
two different edits to the *same* analytic — the existing one wins.

For a team of a few people this is fine. If you find yourself hitting the
prompt constantly, that's the signal to move the data to a SharePoint list
with a proper backend.

---

## Serving it over HTTPS instead

If you later host the dashboard on an Azure Static Web App or Azure Storage
static website, it works unchanged:

- Put `board.json` (use **Export JSON**) next to `index.html`.
- The page fetches it automatically on load — no Connect step, no syncing.

This is the better long-term answer: it renders on mobile, needs no sync,
and the JSON is readable by Power BI or a Python script.

---

## Things worth knowing

- **OneDrive sync isn't instant.** A save can take a minute or two to reach
  others. It is not a live multiplayer document.
- **Files On-Demand** may leave `board.json` as a cloud placeholder. The first
  open downloads it, so it can lag briefly.
- **Keep a backup.** Click **Export JSON** occasionally and keep it somewhere
  outside the folder. SharePoint version history on `board.json` also gives you
  rollback — right-click the file, Version history.
- **Auto-load needs https.** A page opened from a file path cannot fetch
  `board.json` — browsers block it. From a synced folder, everyone clicks
  **Connect file** once per device; the permission then persists. Hosting
  the page over https removes that step entirely.
- **Your name.** The first time you save to the shared file you're asked for
  your name or initials. It's recorded in the file so the team can see who
  saved last, and it's stored only on your own device.

---

## Quick troubleshooting

**"Local only" and it won't pick up the shared file**
Expected when opening from a file path. Click **Connect file** and pick
`board.json`. If it isn't there, OneDrive hasn't finished syncing it down —
check for the green tick.

**The HTML downloads instead of opening**
You clicked it in SharePoint's web interface. Open it from the synced folder
in File Explorer instead.

**"Connect file" does nothing**
Firefox or Safari. Use Chrome or Edge, or fall back to **Export JSON** and
**Import file**.

**"Save failed"**
Usually the file is open in another program, or OneDrive is mid-sync.
Try again in a moment; your work is still safe in the browser.

**Someone's changes vanished**
They edited without connecting and without saving. Their browser still holds
the work — have them open the board, choose **Keep mine** if prompted, then
click **Export JSON**, then import that file on a connected machine and
choose **Merge both**.

---

## Watchlists

Each analytic carries a list of Sentinel watchlist file names. Open a
technique, Edit an analytic, and use the **Watchlist files used by this
analytic** field: type a name and press Enter or click Add; click the ×
on a chip to remove it. Pasting several names separated by commas adds
them all at once, and duplicates are ignored.

The names show on the analytic's card, are searchable from the toolbar
search box, and appear in both the CSV export (Watchlists column) and the
.kql export (a `// Watchlists:` header comment above each query).

---

## Populating from a Sentinel CSV export

**Import file** takes a CSV of your analytics rules as well as a board
`.json`. The columns it looks for are `DisplayName`, `Severity`,
`Techniques`, `Status` and `Description`, plus optional `Query`, `OneNote`,
`Watchlists` and `Reference`. Order does not matter and extra columns are
ignored.

Before anything changes you get a report — rules read, how many mapped,
how many have no technique, which retired IDs were remapped — and you
choose **Merge**, **Replace** or **Import as a new view**.

Merging keeps OneNote links, queries and watchlists you added by hand, and
updates existing rules rather than duplicating them. So you can re-export
from Sentinel each month and import straight over the top.

Rules with no technique land in an **Unmapped** bucket; an amber
**Unmapped (N)** button appears in the toolbar where you can give each one
a technique ID and place it on the board.
