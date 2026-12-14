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
  Closed).
- `python3 publish.py --archive [--date YYYY-MM-DD]`
  Rebuilds the archive payload from the FULL validation log **merged** with
  the page's existing payload: log rows are regenerated from the log (fresh
  outcomes win), and rows that exist only in the page — the historical
  archive that predates the live log (the payload holds ~3,982 rows back to
  Dec 2025; the live log holds ~2,714) — are preserved verbatim, in place.
  A pure from-log rebuild would silently delete that history, so the merge
  is deliberate. Also rolls the Alert section to the date's A/A+ cards
  (this is the nightly job's roll-down, in one step).

Both modes rewrite the region(s) in place and `git add -A && git commit`
with a timestamped message, printing what changed. Idempotent: no new data
→ byte-identical file → no commit. The script never pushes, never edits
anything outside this repo, and makes no network calls.

## Cutover steps that remain

1. Create the GitHub repo (needs Bala's GitHub auth — not yet in place) and
   add it as this repo's remote.
2. `git push` the initial history; enable GitHub Pages on the repo
   (Settings → Pages → deploy from the default branch, root).
3. Point the domain: `duddupanampanam.com` (once purchased on GoDaddy) via a
   `CNAME` file in this repo + DNS at the registrar; until then the site
   lives at the `*.github.io` URL.
4. Rewire the flow monitor: replace its page step (artifact.edit +
   artifact.share) with `python3 ~/workspace/duddu-site/publish.py --alerts`
   after grading, and the nightly validation job's page step with
   `--archive`; add a `git push` after each successful publisher commit.
   (Cron edits are a separate, Bala-approved step — not done by this repo.)
5. Retire the Muse artifact page (or leave it as a frozen snapshot) once
   the group has the new link.

## Known carry-overs from the export (not publisher bugs)

- The "Today's alerts" header copy still says "today only — Wednesday,
  Dec 9, 2026" and the archive script's in-progress test uses a hardcoded
  2026-12-11 date; both shipped in the export and are outside the marker
  regions, so the publisher leaves them exactly as they are.
- Page copy says "2,908 archived prints" while the payload actually holds
  3,982 rows — pre-existing copy/data drift in the export.
- There is no born-A+ card in the exported Alert section to copy from (no
  A+ printed on export day), so the A+ card template mirrors the A card
  exactly with the grade label swapped — same badge class (`grade-a` is
  used for both tiers elsewhere on the page).
