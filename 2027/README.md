# 2027 season pages (work in progress)

These pages were copied from `/2026/` as a starting point. They are not linked from the site, and every page has a `noindex` tag until launch.

## What was changed in the copy
- "2026" replaced with "2027" in text and links (`/2026/...` now points to `/2027/...`).
- Every Google Sheets CSV link replaced with the placeholder `EXPORT_CSV_URL_2027`.
- `<meta name="robots" content="noindex, nofollow">` added to every page.

## Data source for 2027
One published CSV: the **Export** tab of the "CHBC 2027 (Weighted)" sheet
(File > Share > Publish to web > Export > CSV). Paste that link in place of `EXPORT_CSV_URL_2027`.

Export has one row per placing, Live comps only. Columns:

`Code, Competition, Division, Month, Type, Table, Entries, Place, Brewer, Brewer (as entered), Club, Style, Entry Name, Base Pts, Weighted, Counts, Final Pts`

- `Division`: North or South. All-State = all rows.
- `Type`: Category or BOS.
- `Counts`: Yes / No for category rows (top 3 weighted per brewer per comp), BOS for BOS rows.
- `Final Pts`: what counts toward standings. Sum by Brewer (or Club) for leaderboards.
- `Brewer`: the cleaned circuit name (aliases and first-named co-brewer already applied). `Brewer (as entered)` is the raw name.

The 2026 pages read several pre-summed Fetch CSVs. The 2027 pages need to read the one Export CSV and do the grouping and ranking in the page.

## To do before launch
- [ ] Publish Export as CSV and swap in the link.
- [ ] Rewrite each page's data loading for the single Export CSV (north-results, south-results, combined-results, dashboard, club-leaderboard, brewer-lookup, club-lookup, homepage).
- [ ] Homepage: replace the 2026 final-results layout with an in-season layout.
- [ ] Competition list: 2027 comps (North: WCOB, PUBS, BABO, CSF, CHC. South: RTB, AFC, BMC, MF, PBC). SCRHC out, BeerMe Cup and PUBS Invitational in.
- [ ] Methodology: say HMs earn no points, add a tie rule.
- [ ] Prize opt-in page: link the 2027 form (link is on the sheet's Instructions tab).
- [ ] Remove the noindex tags, link /2027/ from the root homepage, update sitemap.xml.

## Export feed (published 2026-12-08)

https://docs.google.com/spreadsheets/d/e/2PACX-1vTVumEe0RvxCRRX5GwpEBZJJFUqmNOpw2ZVDHqu8I7bxM1I9lUWtRgWxAp1pw4zaKB3fD_J_UkKk-JE/pub?gid=90003&single=true&output=csv

Only the Export tab is published (Preview, Name Check etc. return 403).
