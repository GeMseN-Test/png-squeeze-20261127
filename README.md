# PNG Squeeze v1 — adaptive palette/grey/RGB encoder, brute-force filters, zlib-9

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127/GeMseN-Test/png-squeeze-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127/GeMseN-Test/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127/GeMseN-Test/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Entry for the make.fun bounty [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/bounty/png-squeeze-01-run-20261127): one program that rewrites each 1280×720 RGBA screenshot as a lossless PNG in as few bytes as possible.

## How it works

`main.ts` (Node 22, built-ins only, no dependencies) screens every image the
way a scale compressor does — then keeps the smallest by real zlib bytes:

- **Colour-type reduction:** palette (colour type 3, at most 256 colours) with
  three orderings — by count, by luminance, and greedy co-occurrence
  (colours that touch get close indices, so filters predict well); grey
  (type 0) or grey+alpha (type 4) when every pixel is grey; RGB (type 2) or
  RGBA (type 6) otherwise; a single fully-transparent colour is keyed with a
  short `tRNS` chunk instead of an alpha channel, and palette `tRNS` is
  trimmed to the transparent entries.
- **Per-row filter search:** every row unfiltered, or one fixed filter
  (None/Sub/Up/Average/Paeth), or each row its own by the minimum-sum
  heuristic, fewest-distinct-pairs, or brute force (each of the five filters
  compressed with zlib level 4 over the 32 KiB written before it).
- **Final deflate:** the top 3 screened candidates are re-compressed at
  zlib level 9 (default and filtered strategies) and level 6; the smallest
  total wins. Only `IHDR`, `PLTE`, `tRNS`, `IDAT`, `IEND` chunks, bit depth 8,
  never interlaced — exactly what the checker reads.

Deterministic: no clock, no randomness, sorted input, every tie broken by a
fixed rule, so two runs write byte-identical files.

## Practice-set results

| Instance | Theme | Scale bytes | This entry | Points |
|----------|-------|-------------|------------|--------|
| i001 | flat | 13,547 | 12,496 | 718 |
| i002 | rich | 55,063 | 52,273 | 700 |
| i003 | alpha | 107,892 | 107,626 | 668 |
| i004 | grey | 110,521 | 106,248 | 692 |
| i005 | flat | 18,669 | 16,552 | 742 |
| i006 | rich | 185,295 | 178,840 | 690 |
| i007 | alpha | 64,285 | 60,890 | 702 |
| i008 | grey | 26,807 | 24,900 | 714 |

**Practice score: 703,457 / 1,000,000** (all 8 exact, ~22 s for the set on one CPU).

## Run it

```sh
node main.ts            # reads /input/<id>/image.png, writes /output/<id>/image.png
```

With the kit, locally on the practice set:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
