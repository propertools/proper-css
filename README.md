# proper-css

A small, opinionated CSS foundation. Tokens, typography, and a handful of components — what Proper Tools uses on its own properties.

> "*proper*" here means "what Proper Tools uses." Not "the proper way to do CSS." This is one opinion among many.

No build step. No JavaScript. No dependencies. One stylesheet, one font file, MIT licensed.

## What's in the box

- **Design tokens.** Fibonacci spacing scale (`--sp-1` through `--sp-21`), golden-ratio type scale (`--fs-xs` through `--fs-xl`), brand colours, max-width and shadow primitives.
- **Typography.** Body in a neutral system stack, headlines in Doves Headline (font *not* included — see [Doves Headline](#doves-headline) below), φ-based line-height.
- **Layout primitives.** Centred `.page` wrapper, `.site-header` / `.site-nav` / `.site-footer` system.
- **Components.** `.section-card`, `.list`, `.btn` / `.btn.primary`, `.lede`, `.note`, `.figure`, `.essay`, `.essay-aside`, table styling, newsletter form.

## Quickstart

Sideload from the canonical deployment:

```html
<link rel="stylesheet" href="https://proper-css.propertools.be/proper.css">
```

Or copy `proper.css` into your own project. No build step required. (The font file is not distributed — see [Doves Headline](#doves-headline) below.)

## The Fibonacci property is at the API level

The token names *are* the math:

```
--sp-1 + --sp-2 = --sp-3        (8  + 16 = 24)
--sp-2 + --sp-3 = --sp-5        (16 + 24 = 40)
--sp-3 + --sp-5 = --sp-8        (24 + 40 = 64)
--sp-5 + --sp-8 = --sp-13       (40 + 64 = 104)
--sp-8 + --sp-13 = --sp-21      (64 + 104 = 168)
```

Each token is `8px × F(n)` where `F(n)` is the Fibonacci number in the token's name. F(n) + F(n+1) = F(n+2), so the same identity holds at the variable level. Composition becomes mental arithmetic — you can size things without a calculator.

The type scale is similarly principled: each `--fs-*` token is approximately the previous multiplied by φ, rooted at `--fs-base = 1rem`.

The values themselves are conventional. The naming is the move.

## Where this is wrong for you

Reach for something else if:

- **You want a comprehensive design system.** Use Material 3, IBM Carbon, Adobe Spectrum.
- **You want fluid type that scales with viewport.** Use [Utopia](https://utopia.fyi/). proper-css uses fixed sizes by design.
- **You want comprehensive, well-documented design tokens.** Use [Open Props](https://open-props.style/).
- **You want utility classes (Tailwind-style).** Use Tailwind.
- **You want dark mode out of the box.** This is light-mode only. Adding dark mode is on you.
- **You need a build step or PostCSS pipeline.** This is a single static file.

This is a small, durable, dependency-free opinion. It is not a framework.

## Doves Headline

`proper.css` declares an `@font-face` for "Doves Headline" but the font file is **not distributed** with this package due to licensing.

Doves Type is a commercial digital revival by Robert Green of the original Doves Press lead type (the type famously dumped into the Thames by T.J. Cobden-Sanderson in 1916). Licensed via [typespec.co.uk](https://typespec.co.uk/) and not redistributable.

If you want the full Proper Tools headline typography:

1. License Doves Type (or whichever Doves variant matches "Doves Headline") from the rights holder.
2. Place the woff2 at `assets/fonts/doves-headline.woff2` alongside `proper.css`.

Without the font file, the fallback chain in `proper.css` (`Georgia, serif`) takes over via `font-display: swap`. The site still looks coherent — Georgia is a defensible serif. You'll just be missing the headline character.

## Resilience

If `proper-css.propertools.be` is unreachable, your site degrades to system-stack typography and unstyled layout. For pages that must remain legible during outage, ship a small inline critical-CSS block in `<head>` that mirrors the foundational tokens and a minimal subset of typography. See [github.com/propertools/404/blob/main/404.html](https://github.com/propertools/404/blob/main/404.html) for a worked example.

## CORS

When sideloading across origins, your hosting must set `Access-Control-Allow-Origin` for font assets. Safari is strictest about cross-origin font requests. GitHub Pages does not allow custom headers, so cross-origin font sideloading from a GitHub Pages deployment can fail in Safari. Either deploy to a host that allows custom headers, or self-host the font file alongside your project.

## Versioning

Loose semver. There is no roadmap. Pull requests welcome. Issues triaged. No promises.

## License

MIT. See [LICENSE](LICENSE).

Derived from work on the propertools.be repo over many iterations. The artifact is now stable enough to extract.
