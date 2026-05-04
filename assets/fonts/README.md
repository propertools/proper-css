# assets/fonts/

`proper.css` declares an `@font-face` for "Doves Headline" pointing at
`/assets/fonts/doves-headline.woff2`. The font file itself is **not**
distributed with proper-css due to licensing — see the
[main README](../../README.md#doves-headline) for how to bring your own.

Without the font file, the fallback chain in `proper.css`
(`Georgia, serif`) takes over via `font-display: swap`.
