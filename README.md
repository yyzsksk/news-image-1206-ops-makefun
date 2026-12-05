# news-image-1206-ops-makefun

[![make.fun · Today's News in One Image](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/yyzsksk/news-image-1206-ops-makefun/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/yyzsksk/news-image-1206-ops-makefun/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

Sum up Sunday 6 December 2026's world news in one image: a newspaper front
page drawn entirely by code — 30 stories, 13 drawn scenes, 12 regions, every
story sourced and dated 6 Dec 2026. The lead story is the US F-16 down over
the Strait of Hormuz (pilot rescued by a drone boat), followed by the Reko Diq
mine siege in Pakistan, the Fujian tunnel fire that killed 26, Bitcoin under
$42,000, the missile downed over Riyadh, Gaza's flooded tents, Japan's $18.8B
household support, and 23 more — from chess in Geneva to floods in Morocco.
Every headline was checked against 6 Dec 2026 reporting (AP, Reuters, AFP,
CCTV, UN News, Kyiv Post, FIDE, Jagran, SAMAA).

`main.py` is pure Python 3.13 standard library: its own rasterizer, a 5x7
bitmap font, and a hand-rolled PNG encoder. No network, no clock, no
randomness, no files read — two runs write byte-identical output.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/output python3 main.py
```

This writes `/output/entry.png` (1024x1024 PNG, 49,175 bytes, sha256
`94a4bf6ae674fab8cb5c4f0f05af0d718a5ed4266e2e32b52d81a6be4c97f9c2`).
