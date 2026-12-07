# Pujan Concepts brand identity v1.1

Read this file, then `brand/guidelines/PujanConcepts_Brand_Guidelines_v1.1.pdf`, before changing the look of this website. Everything in this folder is final as of December 2026.

## What is in this folder

| Path | What it is |
|---|---|
| `guidelines/PujanConcepts_Brand_Guidelines_v1.1.pdf` | The ten identity sheets: logo, sizes and symbol, colour, type and names, brand elements, construction, motion, digital assets, website parts, website page |
| `tokens/PujanConcepts_Design_Tokens_v1.1.json` | Every colour, type, radius, logo size and motion value |
| `tokens/brand-tokens.css` | The same values as CSS variables and type roles, plus the Google Fonts link |
| `logos/` | Logo, wordmark and symbol as SVG, each in four colourways |
| `icons/` | Ready-to-use web icons, under the same file names the site already uses |
| `social/` | Profile pictures (1080 x 1080) and the share image (1200 x 630) |
| `00_Overview_Marks.png` | Every mark and colourway on one sheet |

File names follow `PujanConcepts_<Mark>_<Colour>.svg`. Colours: `Green` (green letters, orange dot, for light backgrounds), `Cream` (cream letters, orange dot, for green backgrounds), `Green-1C` and `Cream-1C` (one colour, when orange cannot be used).

## The idea

Pujan Concepts develops and operates food and beverage brands. Every brand is a numbered concept: P.S. Coffee is Concept Nº 001. Many ideas go in, one brand comes out, and the next concept is always open. The identity shows both states at once: the raw working file (loose takes, guide lines, nodes) and the finished, solid brand.

## Strict rules (always apply)

**Logo**
- The logo is "pujan" with "concepts" hand-signed underneath. The p has six loose takes, the u three, the j one take and a solid fill, and a and n are solid. The orange dot of the j is the idea.
- Use the SVG files as they are. Never redraw, retype, stretch, rotate, outline or add effects. Never set "concepts" in a font.
- Sizes (on-screen width): `Logo` 240 px and up; `Logo-Small` 170 to 240 px; `Logo-XSmall` 120 to 170 px; below 120 px use the symbol.
- `Wordmark` ("pujan" only) is for places where the full name already appears nearby.
- `Symbol` is the open frame with the idea dot at its centre. Use it in square or tiny spaces. Never place it next to the logo.
- Clear space: at least one idea dot on every side of the logo.

**Colour**
- Primary: Blank page `#F2EFE8` and Draft `#E7E0D3` for backgrounds (60 to 70% of a layout).
- Secondary: greens `#173C35` (Launched), `#2E5A4E`, `#5B7D70`, `#A7BCB1`, `#DBE5DE`.
- Tertiary: orange `#E66C36` for the dot and highlights only, under 10% of a layout. Orange text on cream uses `#B94917`. Tints `#F3C3A6`, `#FAE5D8`.
- Never: pure white, pure black, near-black or dark-brown backgrounds, red, indigo, lime.
- The º in "Nº" is always orange.

**Type**
- Anek Latin: headlines and body text. Display 500, 48 to 96 px, letter spacing -2%. Heading 600, 22 to 32 px, -1%. Body 400, 16 to 18 px, line height 1.55.
- Martian Mono: labels, concept numbers, stages, dates. 500, 11 to 13 px, capitals, width 87.5, letter spacing +2%.
- Anek Gujarati: any Gujarati text, same weights and sizes as Anek Latin.
- No other fonts.

**The orange dot**
- Once per layout, on the one thing that is live, current or next: the current page in breadcrumbs, a live status, the one new item, the pen point at the end of a line, the centre of the symbol, the dot of the j.
- Never twice in one layout, never as a background wash, never as small orange text on light backgrounds, never turned into another shape.

**Accessibility**
- Text meets WCAG 2.2 AA contrast. Visible focus states. Logos carry text alternatives ("Pujan Concepts logo"). Gujarati text has `lang="gu"`.

## Flexible (adapt to the layout)

The website header, footer, page layouts, business cards, letterheads and all other stationery are **not fixed** by the guidelines. Sheets 05 (card), 08 (digital), 09 (website parts) and 10 (website page) in the PDF show one possible direction, as reference only. Design these to suit this website's own layouts and the needs of each piece.

What still applies to them: the logo files and their size rules, the colour palette and its proportions, the three fonts, and the orange dot rules above. Everything else (structure, spacing, placement, which brand elements to use, how much of the working-file language to show) is open.

## Brand elements (use where they help, not everywhere)

Guide lines that run past the edge. Nodes (square on corners, round on curves) as bullets, dividers and breadcrumb separators. Concept numbers in Martian Mono. Hatch for anything in progress. Takes (several slightly-off outlines) for ideas still being decided. Solid fills for anything launched. Open frames for empty slots and invitations. Stages: IDEA POOL, SHORTLIST, FINAL PICK, LAUNCHED, ACQUIRED.

## Redesign checklist for this repository

This is a static HTML and CSS site (no build step). Vercel deploys every push to `main`.

1. `styles.css` `:root`: replace the old variables with the values in `tokens/brand-tokens.css`. Remove `--acid` (lime), `--ink-deep` (`#0d2b26`), `--serif` (Playfair Display) and the Manrope and DM Sans stack.
2. Every page head: replace the Google Fonts link (DM Sans, Manrope, Playfair Display) with the one in `tokens/brand-tokens.css`. Bump the `styles.css?v=` number.
3. Header: replace the `.brand-mark` and `.brand-name` markup with the logo SVG (`Logo-Small_Green` at about 170 px, or `Logo_Green` if the header is larger). Footer on a green background: the `Cream` version.
4. Icons: replace `favicon.ico`, `assets/favicon.svg`, `assets/apple-touch-icon.png`, `assets/icon-192.png`, `assets/icon-512.png` and `assets/icon-maskable-512.png` with the files of the same names in `icons/`.
5. Share image: replace `assets/og-card.png` with `icons/og-card.png`. Update `assets/og-card.svg` to match, or remove it if no longer the source.
6. `site.webmanifest` and the `theme-color` meta tags: keep `#f2efe8`, or use `#173c35` for a green browser bar.
7. Keep every page, route, legal text, analytics script and the open items in `README.md`.
8. Check: contrast, mobile layout, the orange dot once per page, no leftover old colours or fonts. Preview on the Vercel branch deployment before merging to `main`.

The `brand/` folder is excluded from deployment by `.vercelignore`, so these files are not served on pujanconcepts.in.
