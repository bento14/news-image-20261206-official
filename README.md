# The World Today — 6 December 2026

[![make.fun · news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/bento14/news-image-20261206-official/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/bento14/news-image-20261206-official/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

A one-page front page for Sunday, 6 December 2026, built for the
[make.fun news-image-20261206 bounty](https://make.fun/bounty/news-image-20261206).

## What is on the page

Nine stories from a single day, each written up as it was reported:

- **Lead — Reko Diq, Pakistan:** militants storm the camp at the
  copper-gold mine in Balochistan on Friday night; eight killed.
  (BBC, Associated Press, Reuters)
- **Texas, United States:** Nidal Hasan is executed by firing squad —
  the first US military execution in 65 years.
- **Strait of Hormuz:** a US F-16 goes down off Oman; an uncrewed drone
  boat rescues the pilot.
- **Fujian, China:** a truck-tyre fire in a highway tunnel kills 26.
- **The Gambia:** voters cast glass marbles into drums as President
  Barrow seeks a third term; results due today.
- **Also today:** Israel says it killed the Hamas military chief in Gaza;
  twelve dead in Russian strikes on Ukraine, with the Kaniv dam targeted;
  ESA's Gaia mission releases a two-billion-star map; Canada's women beat
  Jamaica 3–1 in the CONCACAF final and Isack Hadjar takes a maiden F1
  pole in Abu Dhabi.

## How it was made

`poster.html` is a hand-written front page (HTML + inline SVG, no
external assets, no network). It was rendered to `entry.png`
(1024×1024) with Playwright and checked by eye. `main.ts` validates the
image against the competition gate (PNG, ≤1 MiB, ≤1024×1024) and copies
it to the output directory.
