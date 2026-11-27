[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Kazutor/png-squeeze-entry/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Kazutor/png-squeeze-entry/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

# PNG Squeezer

A lossless PNG re-encoder for the [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/c/png-squeeze-01-run-20261127) bounty ($100 total, top 50 share it).

`main.ts` (Node 22) reads each 1280×720 RGBA screenshot from `/input/<id>/image.png` and writes the same image, pixel-for-pixel lossless, as small as it can to `/output/<id>/image.png`. It decodes the stored PNG, then tries several lossless forms and per-row filter choices and keeps the smallest valid PNG:

- palette (colour type 3) when the image holds at most 256 colours, in three palette orders (by count, by luminance, by first appearance);
- grey (type 0) / grey+alpha (type 4) when every pixel is grey;
- RGB (type 2) with a tRNS key when every non-opaque pixel is one fully transparent value and no opaque pixel shares it;
- RGBA (type 6) otherwise.
- per-row filters: fixed 0/1/2/3/4, minimum-signed-sum, fewest-distinct-byte-pairs, and brute force (each filter weighed by a real level-4 deflate of the row against the previous 32 KiB of output).

Every candidate is screened by a real zlib deflate at level 6; the best one or two are re-compressed at level 9 with the default and filtered strategies and the smallest stream wins.

## Results (practice set, kit's own scorer)

- **705,542 / 1,000,000** — vs the house baseline (make.fun fixed-paeth 1.0.0) at **420,399**. Beats the baseline by 285,143 points.
- Runtime ~22s for the full 8-image set (limit 60s).
- Deterministic: two runs produce byte-identical output (fixed work only, no clock, no randomness, no environment reads).
- Pure Node built-ins only (`node:fs`, `node:path`, `node:zlib`).

## Files

- `main.ts` — the entry point: the encoder.
- `png.mjs` — the kit's own PNG codec (make.fun, MIT): the checker's decoder and chunk writer, shipped here as the entry's PNG reader/writer.

## License

MIT — see [LICENSE](LICENSE).
