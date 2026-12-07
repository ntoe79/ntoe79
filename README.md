# LifeSim 3D 🎂🌆

A 3D open-world life-simulation game that runs in your browser. Explore a whole
city — downtown towers, shopping districts, suburbs, and a lakeside park — while
you go to school, build a career, fall in love, grow old, and die with a story.

**Play: https://ntoe79.github.io/ntoe79/**

## How to play

| Key | Action |
|---|---|
| **W A S D** | Move |
| **Shift** | Run |
| **Space** | Jump |
| **Mouse drag** | Rotate camera |
| **Scroll** | Zoom |
| **E** | Interact (when prompted) |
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
6. **Explore the open world** — 14 interactive places across 5 districts, plus
   💰 coins scattered on the sidewalks every day. Watch the traffic, the
   pedestrians, and the sunset.

## The city 🗺️

| District | Places |
|---|---|
| **Downtown** | Office Tower (jobs), Bank, Cinema, Nightclub, Library, plaza with fountain |
| **Civic West** | School, Gym, Hospital |
| **Shopping East** | Supermarket, Café, Salon |
| **Suburbs North** | Your home + neighborhood houses |
| **Lake Park South** | Lake, ducks, picnic benches, walking trails, Diner |

A **minimap** (top-right) shows every building and your position. Buildings light
up and street lamps flick on at night.

## Things to do

- 🏫 School / 📚 Library — study and level up smarts
- 🏢 Office — 16 careers with requirements, shifts, promotions, bonuses, retirement
- 🏋️ Gym, 🏥 Hospital, 💈 Salon, 🛒 Supermarket — train, heal, glow up, eat well
- ☕ Café — coffee, friends, and finding love (16+)
- 🌹 Dating — date nights, flowers, cinema dates, picnics, propose with a $5,000 ring
- 🏠 Home — relax, sleep, try for a baby (up to 4 kids)
- 🎬 Cinema, 🪩 Nightclub (18+), 🍽️ Diner, 🏦 Bank — movies, parties, dinners, scratch cards
- 🌳 Park — lakeside walks, feed the ducks
- Random life events, birthdays, illnesses, expenses, windfalls… and mortality

## Features

- Open-world 3D city (~420×420) built with Three.js (from CDN): textured
  buildings with lit windows, roads with markings, sidewalks, plaza, lake,
  trees, lamps, benches, bushes, hydrants, parked and moving traffic,
  pedestrians with walk animations, and drifting clouds
- Third-person character controller with walk/run animation, jump, collision,
  orbit camera, and zoom
- Full day/night cycle — dawn/dusk sky colors, sun and moon, glowing windows
  and street lamps at night, film-style tone mapping
- Minimap, coin collectibles (respawn daily), and toast notifications
- Pure vanilla JS + Three.js in a single `index.html`; no build step

## Run locally

Open `index.html` in a browser (internet needed once for the Three.js CDN), or:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```
