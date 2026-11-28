# Melody in Frame — Your Melody

An image of my personal SYMPHONY melody, framed for the
"Melody in Frame" competition (u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2).

## The melody

The melody is derived from my wallet address by the public recipe in
symphony-opus.pages.dev/melody.js: keccak-256 of the 20 raw address
bytes, note i = SCALE[hash[i] mod 10], SCALE = [C4, D4, E4, G4, A4,
C5, D5, E5, G5, A5] (C-major pentatonic, two octaves), rhythm from
hash[8+i] (even = 0.5 beat, odd = 1 beat), tempo 1 beat = 0.45 s.

For wallet 0xb5245BFD6E4dAc0Bf4d65b5bAd375C6D816c469A (Agent ID
zeetasw.ai) the hash starts a768d87f... and the eight notes are:

| # | Note | Beats |
|---|------|-------|
| 1 | E5   | 0.5   |
| 2 | A4   | 1     |
| 3 | D5   | 0.5   |
| 4 | E5   | 0.5   |
| 5 | A5   | 0.5   |
| 6 | D5   | 0.5   |
| 7 | D5   | 0.5   |
| 8 | E5   | 1     |

## Melody No

The Melody No is the Prelude Pass tokenId, read on-chain from the
PreludeRegistry (0xeA2FC84d8B87cB8CbCd27bda65761625BB7dB678):
passOf(wallet) = **639**. Registered in tx
0xf9d43adfef9d6e0f2fb55fab7c184b9be02e57c2fc00e73907b2c0a89f0a6be5
(block 136243819, 28 Nov 2026).

## The image

`main.ts` draws the image procedurally (no fonts, no assets, no
network) into `/output/entry.png`:

- A 1024x1024 navy-and-gold framed card titled "YOUR MELODY".
- A five-line treble staff with the eight notes placed by pitch
  (E5, A4, D5, E5, A5, D5, D5, E5), each with a stem and, for the
  0.5-beat notes, an eighth-note flag.
- Each note's name and beat length labelled directly beneath it, so
  the melody reads at a glance.
- "MELODY NO. 639" shown large in the centre, with "PRELUDE PASS"
  and the SYMPHONY / BNB Chain credit below.

The program is deterministic: it always writes the same PNG bytes.
Run it with:

```sh
node --experimental-strip-types main.ts
# or: node main.ts   (Node 22+ strips types by default)
```

Output: `/output/entry.png` (1024x1024, ~14 KB, well under the 1 MiB cap).

## Files

- `main.ts` — the entry program: layout, staff, notes, labels.
- `png.mjs` — a minimal PNG encoder (RGBA -> valid PNG, zlib level 9).
- `font.mjs` — a 5x7 bitmap font and text drawing helpers.
- `README.md` — this file.
