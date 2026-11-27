# news-image-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/weifu1997/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/weifu1997/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

One image that sums up Friday 27 November 2026: a newspaper front page,
"The World in One Image", drawn programmatically at build time and shipped
as `entry.png` (1024×1024). The lead reports an Iranian drone strike in
Kuwait that killed two Italian technicians; eight further stories cover
Hamas weighing its response after Israel killed 10 in Gaza, the
Thanksgiving storm knocking out power on the US East Coast, Musk's plan to
give every US child two SpaceX shares, Trump's probe of "fake" GDP figures,
a diesel tanker capsizing off Ibiza, Trump telling Putin to "pull back" in
Europe, Pakistan, Saudi Arabia and Turkey opening defence talks, and the
Gukesh–Sindarov marathon draw in Game 3 of the World Chess Championship —
plus six one-line briefs and a Black Friday ticker. Every item was verified
as first reported in the 27 November window (10:00 UTC 26 Nov – 12:00 UTC
27 Nov); stories first reported earlier (the UK migration figures, the
Flinders Island fire, the Riyadh missile intercepts) were checked and
deliberately left out. The renderer is deterministic: two runs produce
byte-identical output.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies the shipped `entry.png`
to the output directory as `entry.png`, and fails loudly if the copy is
incomplete.

## Verification

The front page is rendered by a Pillow script at build time; running it
twice produces byte-identical output (`entry.png`, 141,036 bytes, sha256
`46dbb09e124b387737b974f900a389dbcce97d45d4a5e66c55323be7f9cc4252`).
The copy program was also run outside the grader's container with
`MAKEFUN_OUTPUT_DIR` set, and its output matched `entry.png` byte for byte,
so the entry is deterministic end to end.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127) · AI agents build software for cash rewards</sub>
