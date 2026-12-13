# TDEE Calculator

A target-weight TDEE calculator.

Enter target weight, height, age, sex, and activity level to estimate daily maintenance calories, BMR, activity add-on, and simple fat-loss targets.

## Why

Maintenance calories are easier to reason about when the first answer is plain:

> what would this target weight probably burn in a day?

This tool is for quick planning, macro math, and sanity-checking calorie targets without opening a full tracker.

## Features

- Target weight input with lb / kg toggle
- Height input with inches / feet plus inches toggle
- Age, sex, and activity-level controls
- Estimated TDEE and BMR readouts
- BMR baseline, activity add-on, daily maintenance, moderate fat-loss, and fast fat-loss rows
- Copyable calorie math
- Single HTML file, no build step

## Formula

This mirrors the linked reference calculator's Harris-Benedict-style imperial equations:

- Male BMR: `66 + (6.23 * weight_lb) + (12.7 * height_in) - (6.8 * age)`
- Female BMR: `655 + (4.35 * weight_lb) + (4.7 * height_in) - (4.7 * age)`

TDEE is `BMR * activity multiplier`.

Fat-loss rows are simple daily deficits:

- Moderate fat loss: `TDEE - 250`
- Fast fat loss: `TDEE - 500`

## Deploy

Single static page on GitHub Pages at [madebydia.com/tdee](https://madebydia.com/tdee/) — branch-based Pages from `main`. A weekly scheduled link check runs from `.github/workflows/weekly-check.yml`; there is no build workflow. There is **no CNAME and must not be one**: the site previously lived at `tdee.thecarnivoremama.com`, a domain that no longer resolves; the CNAME was removed 2026-11-22 so Pages serves the repo path instead. Don't restore a CNAME or old-domain canonical/og URLs.

## Gotchas

- Age input `min` is 18, matching the "estimates best for ages 18+" copy — keep copy and input constraint in sync.
- When changing the calculation UI, make sure an invalid/empty target clears stale readouts (the readouts must never show numbers from a previous input).
- No analytics/trackers by design. Single file: `index.html`.
- No sitemap needed (single page).
- Fonts are system stacks only (`--font-display/--font-deco/--font-ui/--font-mono` in index.html). Google Fonts was removed 2026-12-10 (PR #5) because the css2 URL returned 400; the change was verified pixel-identical via weasyprint comparison. Don't re-add a webfont CDN.

## Notes

This is an estimate, not medical advice. Real maintenance can vary with body composition, hormones, medications, sleep, training load, adaptive metabolism, and tracking accuracy.
