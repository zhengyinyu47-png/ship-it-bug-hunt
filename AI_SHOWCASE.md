# AI Workflow Showcase — SHIP IT! Bug Hunt Clutch

Honest record of JetBrains tooling actually used on this project.
Nothing is claimed here that did not happen.

## Licences

- All Products Pack and JetBrains AI Ultimate promo codes (2 months each,
  provided by the Cloud9 x JetBrains hackathon) redeemed 2026-12-25 on the
  official JetBrains store; licences valid through February 2027.
- Junie CLI signed in with "Continue with JetBrains AI (individual)" —
  subscription (AI Ultimate) route, not usage-based API-key billing.

## Tools installed (official packages, SHA-256 verified)

- Junie CLI 26.12.2 (4327.12) — used for the audited task below.
- WebStorm 2026.3.2 (WS-263.9005.87) Linux package downloaded and verified;
  the build VM is headless, so the WebStorm GUI itself has not been run yet.
  `.idea/` contains the WebStorm project structure for opening this folder.
- JetBrains Air CLI 3.3.0 installed; not used for development yet.

## Audited Junie task #1 — 2026-12-25

Prompt given to Junie CLI (non-interactive, project trusted):

> Review index.html (single-file Three.js game SHIP IT!). Make ONE small,
> safe improvement only: add a meta description tag and aria-label
> attributes to the sound toggle and start buttons if missing. Do not
> change gameplay, scoring, audio logic, or any other code. Keep the file
> self-contained. Afterwards summarize exactly what you changed.

What Junie did: searched the markup, opened the relevant sections, edited
`index.html`, then re-searched to verify. It reported the existing meta
description was already present and left it unchanged.

Resulting diff (verified against a pre-task backup):

```diff
-  <button id="muteBtn" title="Sound on/off" aria-pressed="true">🔊 ON</button>
+  <button id="muteBtn" title="Sound on/off" aria-label="Sound" aria-pressed="true">🔊 ON</button>
-  '<button id="startBtn">▶&nbsp; START DEPLOY</button>'+
+  '<button id="startBtn" aria-label="Start deploy">▶&nbsp; START DEPLOY</button>'+
```

## Audited Junie task #2 — 2026-12-25

Prompt given to Junie CLI (non-interactive, project trusted, subscription
sign-in — "Authenticated successfully"):

> Implement ONE feature in index.html (single-file Three.js game SHIP IT!):
> a downloadable PNG share card on the result screen. Add a DOWNLOAD CARD
> button on the result overlay near Copy result, touch-friendly. Clicking
> draws a 1200x630 offscreen canvas in cinematic teal/orange night-launch
> styling with SHIP IT! title, final SCORE, rank label, best combo streak,
> BUILD % and accuracy, using existing state (S.score, S.bestStreak,
> S.build, rankOf). Download via canvas.toBlob + temporary anchor
> (ship-it-score.png), toDataURL fallback. Single file, no external
> resources; do not change gameplay, scoring, audio, or existing buttons.

What Junie did: inspected showResult/rankOf and the overlay CSS, edited
`index.html`, then wrote and ran its own Node vm harness covering script
syntax, button wiring, PNG blob export, four fallback paths (missing /
null / throwing toBlob, createObjectURL failure), total export failure,
zero-shot stats, and the existing Copy result handler — all passed.

Resulting diff (verified against a pre-task backup, +58 lines):

- CSS: `#overlay.result` switched to `justify-content:flex-start` with
  auto margins on first/last child so the taller result screen scrolls
  safely on small phones instead of clipping.
- New `renderShareCard()`: 1200×630 canvas, navy gradient, teal/orange
  radial glows, star specks, SHIP IT! title, FINAL SCORE, rank label,
  stat panel (BEST COMBO STREAK / BUILD % / ACCURACY), footer strip.
- New `downloadShareCard()`: toBlob → object URL → anchor download
  `ship-it-score.png`, toDataURL fallback, button shows
  "Download unavailable" only if every export path fails.
- `showResult` adds `<button id="cardBtn" class="ghost">⬇ DOWNLOAD CARD</button>`
  beside Copy result and wires `$('cardBtn').onclick=downloadShareCard`.

Independent verification after the task (headless Chromium, 390×844,
touch emulation, localStorage getter throwing): start → countdown →
gameplay with sound toggle ON, zero JS errors; `?demo=result` result
screen shows DOWNLOAD CARD, tapping it downloaded a real 1200×630
`ship-it-score.png` (score 2,840, A — SOLID RELEASE, streak 21,
BUILD 88%, accuracy 86%). Screenshots: `screenshots/v6-mobile-start.png`,
`v6-mobile-play.png`, `v6-mobile-result-card.png`, `v6-share-card.png`.

## Next

- Open the project in the WebStorm GUI (desktop) and capture an IDE frame
  for the demo video.
