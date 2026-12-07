# LifeSim 🎂

A complete life-simulation game in a single dependency-free HTML file.

## Run it

Open `index.html` in any modern browser — no build step, no server, no internet required.

Or serve it locally:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## How to play

1. **Create a character** — name, gender, and difficulty (Easy / Normal / Hard).
2. **Age up** one year at a time with the big 🎂 button. Each year brings random events, school milestones, salary income, and cost of living.
3. **Use activities** — each is available once per year: gym, reading, meditation, doctor visits, salon, dating, job hunting, working harder, lottery tickets, and more.
4. **Live your life** — graduate high school and choose college, trade school, or work; climb a 16-job career ladder with promotions; find love, get married, and raise children.
5. **Die** — of old age, poor health, or bad luck — and see your life summary.

## Features

- 4 core stats (Health, Happiness, Smarts, Looks) with drift, aging, and event effects
- Full education pipeline: elementary → middle → high school → college / trade school / workforce
- 16 careers with stat/education requirements, applications, bonuses, promotions, and retirement
- Relationship system: parents, friends, partners, spouses, children — with aging, decay, and death
- Marriage, divorce settlements, breakups, and children
- Age-gated random events and branching choice modals (investments, crushes, expenses…)
- Color-coded life-story log and a game-over summary screen
- Pure vanilla HTML/CSS/JS in one file (~1,000 lines), responsive dark UI
