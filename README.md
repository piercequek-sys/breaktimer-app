# Break Timer App

A Workday-themed break timer with a countdown ring, phase milestones, and a full **Disco Mode** complete with Web Audio music synthesis and confetti rain.

**Live site:** https://piercequek-sys.github.io/breaktimer-app/

---

## Features

- Circular SVG countdown ring that changes colour as time runs low (amber → orange)
- Phase milestone dots tracking progress through a break
- Progress bar fill
- **Disco Mode** — launches on timer completion with:
  - Strobing CSS animations (disco ball, banner, ring)
  - 160-particle confetti canvas
  - Web Audio synthesiser (kick drums, hi-hats, Cm7 stabs, bass line) via a 16-step lookahead scheduler

## Tech Stack

| Layer | Choice |
|---|---|
| Markup | Vanilla HTML5 |
| Styling | Plain CSS (animations, CSS custom properties) |
| Logic | Vanilla ES6 JavaScript |
| Audio | Web Audio API |
| Graphics | SVG + Canvas 2D |
| Build | None — single file |

## File Structure

```
breaktimer-app/
└── timer-app.html   # Entire app — HTML, CSS, and JS in one file
```

## Running Locally

Just open the file in any modern browser:

```bash
open timer-app.html
# or serve it:
npx serve .
```

No npm install, no build step, no dependencies.

## Deployment

Deployed automatically to GitHub Pages via GitHub Actions on every push to `main`. See [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).
