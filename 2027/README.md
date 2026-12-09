# 2027 Season – Handoff Notes

Last updated: Dec 8, 2026. Read this first before working on the 2027 site.

## Where things stand

**Live on chbcircuit.com (main branch):**
- Homepage = 2027 transition page: comp list (North/South, months), prize poll link, How it Works, What CHBC Celebrates, Learn More About the 2027 Circuit links, Past Seasons buttons (2026, 2025).
- /2027/methodology/ and /2027/circuit-structure/ – copies of 2026 with the year changed (methodology did NOT change).
- /2027/competition-list/ – 2027 comps, organizers, months; Results/BOS columns say "Coming soon".
- /2027/prizing/ – MoreBeer! working on packages, poll link, eligibility "coming once packages are set".
- 2025 and 2026 are frozen archives: pages read /2025/data/*.csv and /2026/data/*.csv (no Google Sheet dependency).

**This branch (2027-season):** scaffold copies of the 2026 results pages with `EXPORT_CSV_URL_2027` placeholders and a noindex tag. NOTE: main now has its own /2027/ folder (methodology, competition-list, prizing, circuit-structure). Before building, start a fresh branch from main and copy over only the results pages from here, so the live versions of those four pages aren't overwritten.

## Stage plan

1. **Stage 1 (build before first comp – Romancing the Beer, Feb):**
   - Build North, South, Combined, Club Leaderboard, Brewer Lookup, Club Lookup, matching the 2026 look exactly (incl. Brewer and Club dashboards).
   - All read the single Export feed (below) and total points in the browser (by brewer, club, division).
   - Empty feed → show "Standings pending. Results will appear after the first 2027 competition."
   - Homepage: add "View Full 2027 Results" section (same 6 links as 2026) that is hidden until the Export feed has rows, then appears on its own. No manual step later.
   - Test: load 2026 results into a TEST copy of the sheet/feed and confirm the 2027 pages match the 2026 final standings exactly.
2. **Stage 2 (in season):** Doug checks Live on a comp in the sheet → pages and homepage links fill in automatically. Add Results/BOS links on /2027/competition-list/ as comps are scored.
3. **Stage 3 (end of season):** freeze 2027 into /2027/data/ like 2025/2026.

## Export feed (only the Export tab is published; Preview/Name Check/Instructions return 403)

https://docs.google.com/spreadsheets/d/e/2PACX-1vTVumEe0RvxCRRX5GwpEBZJJFUqmNOpw2ZVDHqu8I7bxM1I9lUWtRgWxAp1pw4zaKB3fD_J_UkKk-JE/pub?gid=90003&single=true&output=csv

Columns: Code, Competition, Division, Month, Type (Category/BOS), Table, Entries, Place, Brewer, Brewer (as entered), Club, Style, Entry Name, Base Pts, Weighted, Counts (Yes/No/BOS), Final Pts.
- Brewer = circuit name after Aliases. Final Pts is already capped (top 3 weighted per brewer per comp) and includes BOS 3/2/1. Pages just sum Final Pts.
- Only comps with Live checked appear in Export.

## Rules for site copy (Doug's preferences)
- Show Doug proposed copy and get OK before committing to a page. Ask when unsure of a fact (dates, hosts, links) instead of guessing.
- Never "medal/medaled" (no actual medals; "placed" works).
- Internal comp codes (WCOB, AFC, etc.) stay off public pages.
- Reuse existing 2026 site language rather than rewriting.

## Comp facts (2027)
- North: World Cup of Beer (Mar, Bay Area Mashers), PUBS Invitational (Apr, Placer Ultimate Brewing Society, entries Jan 1–Apr 6, judging Apr 10), BABO (May, Mad Zymurgists), Cal State Fair (May), Cal Homebrew Comp (Nov, DOZE).
- South: Romancing the Beer (Feb), America's Finest City (Apr, QUAFF), Mayfaire (Apr, Maltose Falcons), BeerMe Cup (est. June, Beer Me Brew Club, no website known), Pacific Brewers Cup (Sept, Pacific Gravity – confirmed; their sites are http only, so no link).
- 2026 months hold unless Doug says otherwise.

## Related
- Sheet: "CHBC 2027 (Weighted)" – Web Comps tab drives everything (Live checkbox). Instructions tab explains the workflow.
- Ingest script: /Volumes/KNW/CHBC/2027 Results/chbc_ingest.py (drop files in "Results Ingest", double-click "Run CHBC Ingest.command").
- Prize Ideas poll (Google Form "CHBC 2027 Prize Ideas Poll"): https://docs.google.com/forms/d/e/1FAIpQLSfVs5lkS20WTmmCcAnFrTcZpWID-e_yUMebx8SRul5t_UwlMQ/viewform – responses not yet linked to a sheet.
- Prize opt-in form: https://docs.google.com/forms/d/1cPve_rTBpneSP10IUAxk7lQ-NQjoCSH1igKMUamTd7Q/viewform – opens later (most opt in once they're in the running). Delete the 3 test responses first. Prize Eligibility tab still needs rebuilding from Brewer Opt-In.
