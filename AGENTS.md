# AGENTS.md

## Standard

This book follows the [QuadriviumPress MyST baseline](https://github.com/QuadriviumPress/bindery/blob/main/doc/myst-baseline.md) and the [presentation skill](https://github.com/QuadriviumPress/bindery/blob/main/skills/quadrivium-myst-presentation/SKILL.md).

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

Both build commands run `scripts/check-site.mjs`. Edit the page slugs in
`scripts/site-check.json` when replacing the examples. Run `npm run verify`
for the metadata and site checker tests. The optional web photo converter
takes explicit JPEG paths and writes sibling AVIF files.
