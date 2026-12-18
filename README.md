# Parithi Earth

Parithi Earth is a casual handwriting typeface made from the print handwriting of ElamParithi Arul:
each character was handwritten on a template, scanned, and redrawn along the centre of the
stroke with one even, round pen, then aligned to common baseline, x-height, capital,
ascender and descender lines.

![Sample](documentation/article/ParithiEarth-sample.png)

## Features
- Google Fonts Latin Core character set (319 characters)
- Contextual alternates (`calt`): repeated e, o, n, s, r, i and t rotate between handwritten versions
- Mark positioning for combining accents
- Kerning
- Tabular figures (`tnum`)

## Changelog

**1.000** (2026-12-18): First release. Google Fonts Latin Core plus extended Latin (499 glyphs),
contextual alternates, kerning, mark positioning, tabular figures.

## Credits

Designed by ElamParithi Arul, drawn from the designer’s own handwriting.

## Building

Fonts are built with [gftools builder](https://github.com/googlefonts/gftools):

```bash
python3 -m venv venv
venv/bin/pip install gftools
venv/bin/gftools builder sources/config.yaml
```

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is available with a FAQ at https://openfontlicense.org

## Repository layout

This font repository follows the Google Fonts project template:
- `sources/`: UFO source and build configuration
- `fonts/`: built font files
- `documentation/`: images and article
