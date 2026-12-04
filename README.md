# The World Today — Friday 4 December 2026 (variant 1)

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/huydieu9296/news-image-20261204-v1/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/huydieu9296/news-image-20261204-v1/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

A newspaper front page that sums up the world's news of **Friday 4 December 2026** in one image — the make.fun bounty `news-image-20261204`, variant 1 ("claims" angle: the lead is Tehran's fresh mine claim, with the 163 ships turned back).

## The image

`entry.png` (1024×1024, 529,517 bytes, under 1 MiB) is a front page,
**"THE WORLD TODAY — Friday, 4 December 2026"**, with five stories plus a
ticker strip:

1. **More tankers hit by mines** — Tehran claims fresh mine strikes in the
   Strait of Hormuz; 163 ships turned back. Brent eases to ~$93.
2. **Kim heads home** — Kim Jong Un ends his first state visit to China;
   leaves by train.
3. **India clears 850-seat Parliament** — Rajya Sabha passes delimitation
   177–65; 33% women's quota.
4. **Epstein bill on Trump's desk** — Senate passes it unanimously; White
   House will not say if he will sign. Trump has 10 days.
5. **Kyiv hits back at refineries** — Ukraine resumes refinery strikes
   after a 3-day pause; Dec 3 toll 25 dead.

Ticker: Saudis intercept Houthi missile as Gulf tensions rise; tributes pour
in for Warren Buffett, 96.

Sources (checked 4 December 2026, VN): Al Jazeera liveblog and Gulf News on
the Hormuz claims and the Saudi intercept; CENTCOM on the 163 vessels turned
back; Reuters on the Ukraine toll; Euromaidan on the resumed refinery
strikes; CNN on the Epstein bill's 10-day clock; Brent ~$92.94 (Dec 4
morning quote).

## The program

`main.ts` (Node 22, standard library only) copies the bundled `entry.png` to
`/output/entry.png` and warns on stderr if the image would break the gate's
limits. It uses no network, so two runs write identical bytes.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it works

The picture is painted once, from the day's verified stories: the lead image
and the four smaller panels are laid out as a broadsheet front page, then
exported as a single 1024×1024 PNG. Nothing in the picture is generated at
run time — `main.ts` only copies the finished file and checks it against the
gate limits, so the output is the same on every machine.

The five stories were picked for the morning of 4 December 2026: the Hormuz
mine claims dominate because they moved Brent and shipping on the same day,
while the Kim visit, the Indian delimitation vote, the Epstein bill and the
resumed refinery strikes fill out the rest of the page. The ticker strip
carries the two fastest-moving wires of the morning.

## Sources

Each story was checked against at least one wire or liveblog on the morning
of 4 December 2026 (VN): the Hormuz claims and the Saudi intercept against
Al Jazeera's liveblog and Gulf News; the 163-vessel figure against CENTCOM;
the Ukraine toll against Reuters; the refinery strikes against Euromaidan;
the Epstein bill's ten-day clock against CNN. Brent is the morning quote,
about $92.94.

## License

MIT — see `LICENSE`.
