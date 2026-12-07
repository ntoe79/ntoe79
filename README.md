# LifeSim 3D 🎂🏙️

A 3D third-person life-simulation game that runs in your browser. You control a
character in a living low-poly town — walk around, go to school, get a job, fall
in love, grow old, and die with a story.

**Play: https://ntoe79.github.io/ntoe79/**

## How to play

| Key | Action |
|---|---|
| **W A S D** | Move |
| **Shift** | Run |
| **Space** | Jump |
| **Mouse drag** | Rotate camera |
| **Scroll** | Zoom |
| **E** | Interact with a building (when prompted) |
| **T** | Life story log |
| **Esc** | Close a menu |

1. **Create a character** — name, gender, difficulty (Easy / Normal / Hard).
2. **Time flows** — 1 day ≈ 6 real seconds, and every 5 days you have a birthday
   (+1 year). Sleep at home to skip ahead.
3. **As a kid** go to SCHOOL daily for smarts. From 16 you can work and date.
4. **At 18** graduate and choose: College ($12k/yr, best careers), Trade School,
   or straight to work.
5. **Careers** — apply at the OFFICE tower (16 jobs, stat-gated), work shifts for
   pay, ask for promotions, retire at 65+.
6. **Life** — gym for health, café for coffee/friends/love, salon for looks,
   hospital when sick, park to relax. Marry, have kids, survive life's random
   events, and see how long you last.

## Features

- Full 3D town built with Three.js (from CDN): buildings, roads, plaza with
  fountain, trees, street lamps, and wandering NPC citizens
- Third-person character controller with walk/run animation, jump, collision,
  orbit camera, and zoom
- Day/night cycle — dynamic sun, sky, fog, and street lamps that light up at night
- Stat system: Health, Happiness, Smarts, Looks — aging effects included
- Education pipeline: elementary → middle → high school → college/trade/work
- 16 careers with requirements, shifts, promotions, bonuses, and retirement
- Relationships: parents, friends, partners, marriage, children — and funerals
- Random life events, birthday gifts, expenses, illnesses, windfalls
- Mortality: die of old age, poor health, or bad luck — with a life summary
- Pure vanilla JS + Three.js in a single `index.html`; no build step

## Run locally

Open `index.html` in a browser (internet needed once for the Three.js CDN), or:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```
