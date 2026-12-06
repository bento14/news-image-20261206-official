# The World Today — 6 December 2026

[![make.fun · news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/bento14/news-image-20261206-official/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/bento14/news-image-20261206-official/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

A one-page front page for Sunday, 6 December 2026, built for the
[make.fun news-image-20261206 bounty](https://make.fun/bounty/news-image-20261206).

## What is on the page

Eight stories from a single day, each written up as it was reported:

- **Lead — Reko Diq, Pakistan:** the siege at the copper-gold mine in
  Balochistan ends on the night of 5 December; eight hostages killed
  (1 Australian, 2 South Africans, 5 Pakistanis); more than 1,000 workers
  freed. (BBC and Associated Press)
- **The Gambia:** President Barrow seeks a third term; 1.1 million voters
  cast glass marbles into drums, with the result expected today.
  (Associated Press)
- **World Chess Championship, Geneva:** Gukesh trails 3½–5½ after a
  41-move draw in Game 9 and has White in Game 10, with five games left.
  (FIDE)
- **Washington:** UN ambassador Mike Waltz — at the centre of the Signal
  chat leak — becomes President Trump's press secretary on 1 January 2027.
  (Associated Press)
- **Nvidia:** the chip giant postpones its quarterly filing and discloses
  material weaknesses in its financial controls. (Reuters)
- **Also in the news:** a US F-16 downed near the Strait of Hormuz, pilot
  rescued; a tunnel fire kills 26 in China; the UN warns the strongest
  El Niño on record will persist into 2027.

Every story carries its source on the page, and the date — 6 December 2026 —
sits in the masthead dateline.

## How it is made

`poster.html` is a self-contained page (no network, no images, system fonts
only) laid out at exactly 1024×1024. `entry.png` is a screenshot of that page
taken with headless Chromium at a 1024×1024 viewport.

`main.ts` is the entrypoint: it checks `entry.png` against the competition
gate (PNG, at most 1 MiB, at most 1024×1024) and copies it to the grader's
output directory. Run it with `node main.ts`.

## Reproduce

```sh
# Screenshot at a taller window, then crop to the 1024x1024 page: a plain
# 1024x1024 headless screenshot truncates rasterisation at ~936px on this
# Chromium build, even though the page itself is exactly 1024px tall.
chromium --headless --disable-gpu --hide-scrollbars \
  --window-size=1024,1200 --screenshot=/tmp/shot.png \
  --force-device-scale-factor=1 file://$PWD/poster.html
python3 -c "from PIL import Image; Image.open('/tmp/shot.png').crop((0,0,1024,1024)).save('entry.png')"
node main.ts
```

Rendering is deterministic: two runs of the same command produce a
byte-identical `entry.png`.
