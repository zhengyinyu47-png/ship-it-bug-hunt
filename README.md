# SHIP IT! — Bug Hunt Clutch

**Category:** Event Mini Game (Cloud9 x JetBrains: Sky's The Limit Hackathon 2026)

> Production deploys in 60 seconds and the build is crawling.
> Squash the bugs. Grab the hotfixes. **Never delete a feature.**

A one-tap **3D** booth game for event crowds and stream breaks. You are the last
engineer before a Friday deploy — and the bugs are not on a flat screen, they are
**crawling on the rocket itself**. Sixty seconds, one pointer, instant rank:
**Clean Deploy** or **Rolled Back**. Win, and the rocket really launches.

## The innovation: targets live on the rocket
Aim trainers put targets on a flat wall; anyone can copy that. Here the playfield
is a slowly rotating 3D rocket on a night launch pad (Three.js r128 embedded inline in `index.html` —
a single self-contained file, playable offline, no dependencies):
- 🐞 **Bugs crawl the hull** — segmented 3D insects with animated legs, at real
  depth and angles; the hull rotation carries them toward the edge and back, so
  you read trajectories and pre-aim instead of whack-a-mole.
- 🛰 **Feature satellites orbit the rocket** — a green shield bubble circling the
  fuselage that periodically crosses your line of fire. Delete one: −25, streak dead.
- 🪂 **Hotfix pods parachute in** from the sky; catch them before they land.
- ⬡ **Legacy armor plates hug the fuselage** — two hits: crack, then kill.
- 🚀 **The payoff is physical:** score ≥900 and the rocket ignites and lifts off
  with rumble, smoke and camera shake; fail and it smokes and rolls back.

![Gameplay — 3D Deploy Clutch](screenshots/v6-mobile-play.png)

## How to play
- 🐞 **BUG** (red, on the hull) — squash it. Faster + closer to center = more points.
- 🪂 **HOTFIX** (gold pod) — rare, falls fast, big points.
- ⬡ **LEGACY v1** (purple armor plate) — first hit cracks it, second kills it.
- 🛰 **FEATURE** (green satellite) — never delete it: −25 and your streak dies.
- Clicking empty sky is a miss: −5 and your streak resets. Escaped bugs break streaks too.
- Every 8-hit streak raises your combo multiplier (up to ×4). Watch the **BUILD** bar:
  green build, at risk, or failing — it reacts to everything you do.

Three acts, no tutorial needed: **Warm-up Build** (0–15s) → **Merge Conflicts**
(15–45s, moving + armored targets) → **Deploy Clutch** (45–60s, arena goes red,
spawn rate spikes, hotfixes rain).

## Built for a booth, not just a browser tab
- **Attract screen** with one-sentence pitch and the current booth champion.
- **Top-10 local leaderboard** (localStorage, works with no Wi-Fi), name entry after
  a qualifying run, **Next Player** one-tap reset, 60-second idle auto-return to attract.
- **Second-screen leaderboard:** open `index.html?board=1` on a side display — it
  live-syncs via BroadcastChannel/storage events while people play.
- **Daily seed mode:** everyone today gets the exact same bug pattern (seeded RNG),
  so booth scores are fair and comparable. Random mode also available.
- **Zero friction:** single HTML file, no dependencies, no sign-up, mouse or touch,
  works fully offline. Sound is synthesized live (Web Audio, zero audio files) —
  hit pitch climbs a pentatonic scale with your streak. Mute + reduced-motion toggles included.
- **Colourblind-safe:** every target is shape-coded *and* colour-coded
  (spiky bug / star / shield / hexagon), never colour alone.

## Scoring is calibrated, not vibes
Points = (base + center-precision bonus + reaction-speed bonus) × combo.
Rank thresholds were set from a 2,000-run Monte-Carlo simulation per skill tier
(spawn plan, hit rates, reaction distributions modelled after the in-game acts):

| Tier (simulated) | Median score | Rank earned |
|---|---|---|
| Novice | ~710 | D — Rolled Back (<900) |
| Casual | ~1,470 | B — Shipped* (≥1,500) is a stretch goal |
| Good | ~2,630 | A — Solid Release (≥2,200) |
| Pro | ~5,000 | S — Clean Deploy (≥3,200) |

Results screen shows score, accuracy, average reaction time, best streak, bugs
fixed, features deleted, and points needed for the next rank — real metrics to
argue about in the queue. "Copy result" gives a shareable one-liner.

## Play
Play online: https://zhengyinyu47-png.github.io/ship-it-bug-hunt/

Or open `index.html` in any browser. That's it — Three.js is embedded
inline, so the single file works fully offline with no build step.
Screenshot staging states: `index.html?demo=cover` / `?demo=result`.

## Built with
- Vanilla HTML/CSS/JavaScript, single file (~670 KB including the embedded
  Three.js r128, MIT), canvas particles, Web Audio synthesized SFX.
  No external dependencies, no build step.
- JetBrains tooling: All Products Pack + AI Ultimate licences redeemed
  2026-12-25. Junie CLI 26.12.2 (subscription sign-in) completed an audited
  accessibility pass on `index.html`; prompt and diff are recorded in
  `AI_SHOWCASE.md`. `.idea/` holds the WebStorm project structure
  (WebStorm 2026.3.2 package verified; GUI session still to capture).

## Roadmap before submission
- [x] Junie development pass #1 + `.idea/` + `AI_SHOWCASE.md` (Bonus Prize)
- [x] Junie task #2 (gameplay feature: downloadable share-card PNG)
- [ ] WebStorm GUI frame for demo video
- [x] Share-card PNG generated from the final rank
- [ ] Ghost pace bar (race your best / S-rank pace)
- [ ] 10-run booth soak test + offline test recorded here

## License
MIT — see [LICENSE](LICENSE). Embedded Three.js r128 remains MIT-licensed
by the Three.js Authors (notice retained inline in `index.html`).
