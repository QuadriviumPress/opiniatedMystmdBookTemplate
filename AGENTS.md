# AGENTS.md

## Standard

<!-- Bindery standard -->
This book follows the [QuadriviumPress MyST baseline](https://github.com/QuadriviumPress/bindery/blob/main/doc/myst-baseline.md) and the [presentation skill](https://github.com/QuadriviumPress/bindery/blob/main/skills/quadrivium-myst-presentation/SKILL.md).

Run `npm ci` before using the shared tools. Both `build` and `check` run
`myst-tools check-site`. Keep the page slugs in `scripts/site-check.json`
aligned with the TOC when renaming pages. For reviewed JPEG photographs,
`npx myst-tools photos images/photo.jpg` writes a sibling AVIF. Preserve
the original and its attribution.
<!-- End Bindery standard -->

## Commands

```bash
npm run start
npm run build
npm run verify
npm run check
```

`npm run check` is the production-equivalent verification and HTML build.

## Intentional differences

None. This repository is the starter copy of the baseline. Copy it for a new MyST book, then list any extra script here.

## Presentation gap

The sample chapters demonstrate the target markup. There is no deferred gap in this starter.

## Site checks

Both build commands run `myst-tools check-site`. Edit the page slugs in
`scripts/site-check.json` when replacing the examples. Run `npm run verify`
for the metadata and site checker tests. The optional web photo converter
takes explicit JPEG paths and writes sibling AVIF files.
