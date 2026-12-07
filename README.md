# Fields of Mistria: Museum Donation Checklist & Finder

Static page. A searchable, sortable, filterable table of all 409 museum donations (name, section, set, season, weather, time, where to find it, how to get it). Tick a donation off and it is saved in this browser's `localStorage` (no accounts, no network); a progress panel shows a count and bar per section and overall.

## Data

Parsed from `../source.html` (bloxodes.com, "Fields of Mistria Museum Donations", https://bloxodes.com/wiki/fields-of-mistria/museum-donations, fetched 2026-12-07) via `../parse.py` into `../parsed.json`, then embedded in `data.js` by `../build_data.py`.

409 donations parsed, 0 parse anomalies, no duplicate names. Section counts: Archaeology 110, Fish 109, Flora 95, Insects 95 (sums to 409). These match the source page filter counts except Archaeology, which the page's own label also states as 110.

"Where to Find It" is present for 375 of the 409 donations. The source page itself shows "-" (no value) for the other 34, stored here as `where: null` and displayed as "not in source" rather than guessed. The CHARTER's own page-label estimate for this field was 380/29; the parser's direct count from the source HTML (375/34) is the one used, and the gap between the two is disclosed here rather than silently resolved either way.

"How to Get It" text sits behind a "Read more" toggle in the source's CSS (a `line-clamp-4` class), but the full text is present in the underlying HTML for every card; `parse.py` reads that full text directly, not the visually clamped version.

## Files

- `index.html` -- the page
- `data.js` -- the 409 donations' section/set/season/weather/time/where/how-to-get data (also usable from Node via `module.exports`)
- `test.js` -- known-answer tests, run with `node test.js`

## Caveat

Single source. Verify in game.
