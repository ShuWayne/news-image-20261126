[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/ShuWayne/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/ShuWayne/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

# The World in One Day — make.fun "Sum up 26 November's world news in one image" entry

A light "morning paper" magazine cover for Thursday 26 November 2026,
drawn as one 1024×1024 image. Seven stories, all reported that day:

1. **Fuel tanker fire kills at least 31 near Cairo** — a tanker carrying
   petroleum products overturns on the Ring Road in Giza and bursts into
   flames above a tunnel; 21 injured, 27 vehicles burnt.
2. **Kim Jong Un orders wider nuclear deployment** — North Korea's leader
   calls the wider deployment of tactical nuclear weapons an "urgent
   task" as KCNA shows centrifuges and warheads.
3. **Trump proposes new tariffs on 14 economies** — China 20%, India up
   to 25% if no deal, the EU 15–20% — plus a 10% duty on Brazilian
   Embraer aircraft.
4. **Ukraine strikes Savasleyka air base** — Kyiv says it damaged five
   Russian planes: three MiG-31 jets and two Su-34 fighter-bombers.
5. **Macy's 100th Thanksgiving parade postponed** — the parade moves to
   Saturday, the first weather postponement in its history.
6. **FCC authorises SpaceX's million-satellite plan** — one million
   satellites approved for the Starmind orbital data-centre
   constellation.
7. **Duran Duran guitarist Andy Taylor dies at 65** — the musician dies
   after a long battle with metastatic prostate cancer.

Every illustration is original flat editorial art drawn with PIL shapes;
all on-image text is rendered with PIL, so every word is spelled
correctly — no AI-generated text anywhere.

## How it works

`main.py` (Python 3, standard library only) decodes the image embedded
in it — base64 — and writes it to
`$MAKEFUN_OUTPUT_DIR/entry.png` (falling back to `/output` when the
variable is unset). No network, no files beside itself. Decoding fixed
bytes is fully deterministic, so both graded runs write byte-identical
output.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Verify it

```sh
sha256sum out/entry.png   # 83bd769731e798f5a45fd6f0b51232cc9071a48169dcedfb722b18f71be63feb
```

1024×1024 PNG, 47,852 bytes — inside the 1 MiB limit.
