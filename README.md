# Duddu Panam Panam — static site (GitHub Pages build)

This repo holds the static-site version of the Duddu Panam Panam flow-alerts
page, moved off Muse artifact hosting so updates publish with **no
per-publish approval tap**: a commit pushed to GitHub Pages is the publish.

`index.html` is byte-faithful to the page exported from the Muse artifact on
Dec 14, 2026, except for two marker regions (below). Header/revision line,
the information-only notice, videos, explainers, the Economic Events view and
the A+ Results view are exactly as exported and are never touched by the
publisher.

## Marker regions in index.html

- `<!-- ALERTS:BEGIN -->` / `<!-- ALERTS:END -->` — wrap the cards inside the
  top "Today's alerts" `<section id="todaysList">`. This is the only part of
  the page that changes during a market day.
- `<!-- ARCHIVE:BEGIN -->` / `<!-- ARCHIVE:END -->` — wrap the
  `<script id="validation-data" type="application/json">` element. The
  archive table's `<tbody id="vBody">` is **empty** in the static HTML: the
  page renders the table client-side from this JSON payload, so the payload
  is the archive table body. The markers sit *outside* the `<script>`
  element on purpose — anything inside it must stay pure JSON or the page's
  own `JSON.parse` breaks. Payload row format (newest first):
  `[date, ticker, "C"|"P", strike, expiry, premium_M, grade, detector
  (Y/N/U), peak_pct|null, hit_30 (0/1), hit_50 (0/1)]`.
- `<!-- STATS:BEGIN -->` / `<!-- STATS:END -->` — wrap the four hero stat
  chips inside `<section class="stats">` (nightly step 2c(d)). The export
  predates these markers: the publisher plants them around the section's
  contents on its first `--archive` run and uses them from then on.
- `<!-- COUNTER:BEGIN -->` / `<!-- COUNTER:END -->` — wrap the two lines of
  the data-counter strip directly under the hero (nightly step 2i). Planted
  the same way on the first `--archive` run.
- `<!-- LAB:BEGIN -->` / `<!-- LAB:END -->` — wrap the Paper Lab snapshot
  inside `<div id="view-lab">` (the "🧪 Paper Lab" view tab, added Dec 15,
  2026 with its nav button, view-switch branch, and a small lab-table CSS
  block — a one-time structural edit, commit `0213dca`). Both publisher
  modes rebuild this region from the Paper Engine's ledger (see below);
  the shell around the markers (learning notice, section head, the spec's
  intro line) is static page furniture the publisher never touches.

## publish.py

Reads the live record from
`~/workspace/goals/profitraja-flowbot-alerts/hidden_files/`:

- `grade-validation-log.csv` — grades, premiums, outcomes (no time column).
- `birth-chain.jsonl` — birth seals; supplies each print's `time_ct` for the
  cards' "Posted:" line. Seals exist only from Dec 13, 2026 onward; an
  unsealed print sorts last in its tier and shows a date-only Posted line
  (with a printed warning).

Modes:

- `python3 publish.py --alerts [--date YYYY-MM-DD]`
  Rebuilds ONLY the Alert section for the date (default: today,
  America/Chicago): every print graded A+ or A that day, A+ block first,
  then the A block, newest first within tier (log order breaks ties) — the
  same cards the flow monitor's page step produces today. Card markup is
  copied from the exported page's own cards. PENDING prints read
  "In progress / Still being tracked"; decided prints show the scored peak
  (`+53.5%`) with the archive's status vocabulary (Hit +50% / Hit +30% /
  Closed). Prints whose option expiry is before the build day
  (America/Chicago) are excluded from the Alert section — expired cards
  live in the archive, not the Alert section (Bala, Dec 15, 2026); a print
  expiring on the build day stays, and an unparseable expiry keeps its
  card with a printed warning.
- `python3 publish.py --archive [--date YYYY-MM-DD]`
  Rebuilds the archive payload from the FULL validation log **merged** with
  the page's existing payload: log rows are regenerated from the log (fresh
  outcomes win), and rows that exist only in the page — the historical
  archive that predates the live log (the payload holds ~3,982 rows back to
  Dec 2025; the live log holds ~2,714) — are preserved verbatim, in place.
  A pure from-log rebuild would silently delete that history, so the merge
  is deliberate. Also rolls the Alert section to the date's A/A+ cards
  (this is the nightly job's roll-down, in one step).
  The `--archive` run also covers the nightly job's other page regions:
  - **Hero chips** (step 2c(d)): recomputed from the merged payload —
    total prints; % of ALL rows whose peak so far reached +30% / +50%
    (in-progress prints count at peak so far, as the chips' own labels
    state); the Grade A+ record over the archive's **decided** A+ rows
    only — the A+ chip counts DECIDED A+ prints only (rows with a scored
    peak; pending prints are excluded from both numerator and
    denominator — Bala's Dec 12 rule, re-affirmed Dec 14, 2026;
    publisher fixed Dec 14). Among decided A+ rows the `<b>` numerator
    is the +50% hit count (the house convention, "15/17 at +50%"; the
    label shows the +30% and +50% rates separately).
  - **Data-counter strip** (step 2i): the three numbers are refreshed from
    `data-capture-ledger.json` + the live log. The strip counts the four
    pre-winner-first study components (year archive, SPX 0DTE backtest,
    lemon squeeze, interesting flow) plus the live graded prints — the
    composition the page's strip has always used and the ledger's own
    `captured_total_note` describes — with live_graded taken as the
    current data-row count of grade-validation-log.csv (the same figure
    step 2i writes into the ledger). The strip's wording is the page's
    own; only the numbers change. If the ledger is missing or unreadable,
    the strip is left as-is (step 2i's skip rule). NOTE — a known
    discrepancy, preserved deliberately: step 2i's literal formula
    (`captured_total = study_captured_total + live_graded`) includes the
    winner-first study and would print 1,115,901 / 607,720 in different
    wording; the exported page and the ledger note both exclude it
    (winner-first sits in the ledger as `pending_winner_first`). The
    publisher follows the page; reconciling the two is a Bala call, not a
    publisher decision.
  - **Archive count displays**: the archive panel's heading
    ("Archive — N prints and growing"), the static "Showing N of N" line
    (the page's script overwrites it at runtime), and the table's
    aria-label are restamped with the merged row count.

Both modes also restamp the "today only — <Weekday, Mon D, YYYY>" line
above the Alert section with the rebuild date, since both rebuild that
section.

Both modes also rebuild the **Paper Lab region** from the Paper Engine's
own ledger in the flow goal's hidden_files (`paper-engine-state.json`,
`paper-engine-log.csv`, `paper-engine-intake-log.csv`), with every figure
computed by the lab's own renderer — the publisher imports
`paper-card.py`'s `build_snapshot`, so the tab is the lab's public daily
card in page form and cannot drift from it: equity/total-P&L/pace chips
(the pace line is the live-rulebook overlay pace against the $1,000/day
goal, exactly as the card prints it), the Account Snapshot (including the
reconciliation rule — a non-zero discrepancy prints as "Figures under
review", never adjusted), completed trades with peaks, per-trade overlay
lines and the Stop Judge running tally, still-open positions, and the
not-taken (skipped / no-fill) record. The tab publishes no category of
information the daily card does not already publish. If the lab files are
missing or unreadable, the region is left as-is with a warning.

Both modes rewrite the region(s) in place and `git add -A && git commit`
with a timestamped message, printing what changed. Idempotent: no new data
→ byte-identical file → no commit. The script never pushes, never edits
anything outside this repo, and makes no network calls.

## Cutover status

Done (Dec 14, 2026): the GitHub repo exists
(`duddupanampanam/duddupanampanam.github.io`), GitHub Pages serves this
site at https://duddupanampanam.github.io/, and both jobs are rewired —
the flow monitor publishes with `--alerts` + an API push after grading,
and the nightly validation job's page step is `--archive` + push (see the
"PAGE PUBLISHING — GITHUB PAGES" section of cron grade-validation-daily).
The Muse artifact page is frozen.

Still remaining:

1. Point the domain: `duddupanampanam.com` (once purchased on GoDaddy) via
   a `CNAME` file in this repo + DNS at the registrar; until then the site
   lives at the `*.github.io` URL.
2. Retire the Muse artifact page (or leave it as a frozen snapshot) once
   the group has the new link.

## Documented gaps — nightly regions the publisher does NOT cover

- **Dealer gamma strip** (nightly step 2c(e)): NOT covered. The strip has
  never existed on the page (no "Dealer gamma" markup in the export), its
  snapshot file `uw-gex-snapshot.json` has never existed, and its producer
  (`uw-page-data.py gex`) states in its own header that no live call has
  ever been made with it and its API routes are inferred, pending
  confirmation on a first keyed run. There is no faithful data source to
  rebuild the strip from, so the publisher does not invent one. When a
  real snapshot exists, this can be added as another marker region.
- **Prediction-odds strip** (nightly step 2c(f)): NOT covered, for the
  same reasons — no "What the prediction markets say" content exists in
  the export, `uw-odds-snapshot.json` has never existed, and the producer's
  routes/classification are unconfirmed. The events view's existing
  scenario prose (which mentions "hike odds" in words) is editorial copy
  and is left untouched.

## Known carry-overs from the export (not publisher bugs)

- The archive script's in-progress test uses a hardcoded 2026-12-11 date;
  it shipped in the export (client-side script, outside every marker
  region) and the publisher leaves it exactly as it is. The "today only"
  header date, by contrast, IS restamped by the publisher in both modes —
  it names the day the Alert section was rebuilt for.
- Two prose mentions of the old 2,908 archive total remain as exported:
  the archive panel's provenance paragraph ("…taking the total to
  **2,908 prints**" — the 2,242 + 50 + 616 build arithmetic, true of the
  day it describes) and a how-it-works list item ("2,908 prints and
  growing, appended daily"). Both are narrative copy, not count displays;
  the recompute owns the panel's count displays (heading, "Showing" line,
  aria-label) and the hero chips, and those are what it restamps.
- There is no born-A+ card in the exported Alert section to copy from (no
  A+ printed on export day), so the A+ card template mirrors the A card
  exactly with the grade label swapped — same badge class (`grade-a` is
  used for both tiers elsewhere on the page).
