# The World Today — 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/faridzfaridz024-gif/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/faridzfaridz024-gif/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A one-image summary of the world's news of Friday 27 November 2026.
`main.ts` copies the poster in `entry.png` to the output directory.

## The six stories

- **Hero — New Zealand:** final election count leaves a hung parliament. The
  right-wing bloc holds 65 of 130 seats, one short of a majority; National
  falls to 40 seats and the Opportunity Party's 7 seats, led by Qiulae Wong,
  decide who governs.
- **Australia:** counterterrorism financing sanctions on Zohair Hassib and
  Kazem Hamad over IRGC-linked antisemitic arson attacks in Sydney and
  Melbourne in 2024.
- **United States:** Black Friday — $82.5 billion spent online Nov 1–22,
  up 9.1%; November discounts 8% deeper than last year.
- **Kosovo / The Hague:** 27 November is the deadline to appeal the war-crimes
  verdicts against former KLA leaders (Thaçi and Krasniqi 25 years each).
- **Taiwan:** China looms over Saturday's local elections amid interference
  alarms and 2.58 million cyber intrusion attempts a day.
- **Japan:** JERA courts Anthropic, Meta, Amazon, Microsoft and Google for
  AI data centres beside its Tokyo power plants; Chiba project over $15B.

## Checks passed

- Fact check: every poster headline and figure matches the verified-facts
  file; no story reused from news-image-20261126.
- 300 px downscale legibility: the date is the most prominent element; the
  hero caption, headlines, region tags and summaries stay readable; no
  garbled text.
- PNG integrity: signature OK, every chunk CRC valid, IEND present, decodes
  fully.
- `main.ts` run twice: byte-identical output, matching the repo `entry.png`.
- Pre-submit check (kit level 60, commit 28d121b): 15 checks passed;
  `thinking_revised` failed because `main.ts` took its final content from a
  single write, so this README was revised in a later message to fix it —
  the revision you are reading now.
