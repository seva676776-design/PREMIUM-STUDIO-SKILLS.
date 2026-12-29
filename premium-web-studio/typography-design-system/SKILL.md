---
name: typography-design-system
description: Select and implement distinctive, readable, fast-loading web typography and coherent type systems, including Cyrillic and multilingual support.
---

# Typography Design System

## Objective
Typography must communicate the brand, establish hierarchy and remain effortless to read. Treat type as part of the visual identity, not decoration.

## Selection workflow
1. Identify brand character, audience, language(s), content density and product category.
2. Select no more than two type families by default: a display/heading face and a text/UI face. A single high-quality family is often enough.
3. Consider variable fonts when their axes add useful flexibility.
4. Inspect the actual glyphs used by the site, especially Cyrillic: АБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ and lowercase, punctuation, currency signs and numerals. Never assume Latin support means Cyrillic support.
5. Check the family on Google Fonts or the foundry's official specimen and confirm script subsets, weights, variable axes and license.
6. Test real copy at actual desktop and mobile sizes before committing.

## Practical starting shortlist
These are starting candidates, not universal winners. Verify current availability, Cyrillic coverage, weights and license before use:
- UI / neutral: Inter, Manrope, DM Sans, IBM Plex Sans, Roboto.
- Geometric / contemporary: Plus Jakarta Sans, Space Grotesk, Sora, Onest.
- Editorial / luxury display: Cormorant Garamond, Playfair Display, Spectral.
- Technical / data: IBM Plex Mono, JetBrains Mono.
- Distinctive expressive display: use sparingly and pair with a highly readable text face.

Use Google Fonts and the type designer's own specimen as primary references. Google Fonts' own guidance recommends evaluating functionality, style range, language coverage and the complete character set.

## Typography system
Define:
- display, h1, h2, h3, body, small, label and numeric styles;
- font weight and line-height per role;
- responsive type sizes using a controlled fluid scale;
- maximum line length for long-form text;
- letter spacing only where visually justified;
- consistent tabular numerals for prices, stats and dashboards when useful.

## Performance
- Prefer WOFF2 for modern browsers.
- Load only required families, weights and language subsets.
- Use font-display with a deliberate fallback strategy.
- Preload only critical above-the-fold font files; avoid preloading every weight.
- Use sensible fallback metrics to reduce layout shift.
- Avoid loading remote font libraries if the project needs offline/self-hosted reliability.
- Check actual font loading in Network/Performance tools.

## QA
Test headings, buttons, forms, prices, long words, mixed Latin/Cyrillic, uppercase labels and narrow mobile widths. Look for clipped glyphs, awkward wrapping, poor contrast and tiny text. Do not select a font solely because it looks fashionable in a specimen.
