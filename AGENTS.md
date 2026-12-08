# AGENTS.md — orientation for agents working in this repo

TDEE Calculator ([madebydia.com/tdee](https://madebydia.com/tdee/)) is a
single-page vanilla JS calculator: enter target weight, height, age, sex, and
activity level; it estimates maintenance calories, BMR, activity add-on, and
fat-loss targets. One file (`index.html`), no build step, no dependencies.

## Working here

- Open `index.html` in a browser to test. Verify the math against the README
  formula block (Harris-Benedict-style imperial equations; TDEE = BMR ×
  activity multiplier; deficits −250/−500). The math has been verified to the
  calorie before — keep it exact.
- Check the failure path too: an invalid/empty target must clear stale
  readouts, not leave the previous numbers on screen.

## Deploy

- Branch-based GitHub Pages from `main`, served at `/tdee/` under the
  user-site domain. No workflow file, no CNAME.
- **Domain history (gotcha):** the site used to be `tdee.thecarnivoremama.com`.
  That domain no longer resolves, so the CNAME was removed 2026-11-22 and all
  old-domain references were stripped. Do not restore a CNAME or old-domain
  canonical/og URLs — the repo path is canonical now.
- Madebydia.com is Cloudflare-proxied → no HTTP→HTTPS redirect at Pages level.
  Known, not fixable in-repo.

## Conventions and gotchas

- Age input `min` is 18 to match the "estimates best for ages 18+" copy; keep
  copy and constraint in sync.
- Estimates only — keep the "not medical advice" note.
- No analytics/trackers by design. No og:image yet (single file; add one only
  if the owner asks).
