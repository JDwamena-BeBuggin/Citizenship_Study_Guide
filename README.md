# 🍁 Discover Canada — Citizenship Study Guide

An interactive, single-file web app to help prepare for the Canadian citizenship test. Built from the official *Discover Canada* study guide.

## Features

| Section | What it does |
|---|---|
| **Study Guide** | 9 topic cards covering Rights, History, Government, Elections, Justice, Symbols, Economy, and Regions — each with detailed key-fact notes |
| **Flashcards** | 50+ flip cards with category filtering, shuffle, and know/review ratings that persist across sessions via `localStorage` |
| **Practice Quiz** | 15 randomly drawn multiple-choice questions with instant feedback and a scored results screen |
| **History Timeline** | Chronological scroll from ~1000 AD to 2008 covering every major date in the study guide |

## Live Demo

Enable GitHub Pages on this repo (Settings → Pages → Deploy from `main`) and the app will be available at:

```
https://jdwamena-bebuggin.github.io/Citizenship_Study_Guide/
```

## Usage

No build step, no dependencies, no server required.

**Option 1 — Open locally:**
```bash
open index.html
```

**Option 2 — Clone and serve:**
```bash
git clone https://github.com/JDwamena-BeBuggin/Citizenship_Study_Guide.git
cd Citizenship_Study_Guide
open index.html
```

The entire app is contained in `index.html`. Google Fonts are loaded from a CDN — an internet connection is needed for the typography, but the app is otherwise fully offline-capable.

## Topics Covered

- Rights & Responsibilities of Citizenship
- Who We Are (Aboriginal peoples, French & British founding, diversity)
- Canada's History (explorers → Confederation → modern era)
- How Canadians Govern Themselves (Parliament, federal/provincial powers)
- Federal Elections (voting rights, ridings, electoral process)
- The Justice System (rule of law, due process, habeas corpus)
- Canadian Symbols (flag, anthem, coat of arms, Crown)
- Canada's Economy (industries, NAFTA, G8)
- Canada's Regions (all 10 provinces and 3 territories)

## Flashcard Progress

Ratings ("I Know This" / "Need Review") are saved automatically in your browser's `localStorage` and persist between sessions. Use the **Reset** button in the Flashcards tab to clear your progress.

## License

Content is derived from the Government of Canada's *Discover Canada: The Rights and Responsibilities of Citizenship* study guide, which is available under the [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada).
