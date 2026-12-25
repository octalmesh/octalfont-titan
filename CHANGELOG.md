# octalfont-titan

## 0.004

npm package: `@octalmesh/octal-titan@0.2.0`

### New features

- configure specimen sheets (ad42437)

### Bug fixes

- **glyph:** refine 'ii-cy' (457afc7)
- **glyph:** refine 'u' (96234d7)
- **glyph:** refine 'exclamdown' (338aded)
- **glyph:** refine 'exclam' (1193db9)
- **glyph:** refine 'braceright' (a283978)
- **glyph:** refine 'braceleft' (ef07d53)
- **glyph:** refine 'two' (99b8ecd)
- **glyph:** refine 'three' (418c095)
- **glyph:** refine 'six' (7ec1683)
- **glyph:** refine 'four' (0dc8a15)
- **glyph:** refine 'five' (2de0b73)
- **glyph:** refine 'eight' (8b269d4)
- **glyph:** refine 'less' (7f6b69e)
- **glyph:** refine 'greater' (e154ae1)
- **glyph:** refine 'copyright' (80871c8)
- **glyph:** refine 'cent' (0a9208f)
- **glyph:** refine 'asciicircum' (9397e40)
- **glyph:** refine 'ampersand' (9598159)
- **glyph:** refine 'at' (01979c1)
- **glyph:** refine 'je-cy' (f24a4eb)
- **glyph:** refine 'jdotless' (95352fc)
- **glyph:** refine 'j' (4bca0a4)
- **glyph:** refine 'germandbls' (1e436b9)
- **glyph:** refine 'gemiddlehook-cy' (5097392)
- **glyph:** refine 'ereversed-cy' (f66e312)
- **glyph:** refine 'e-cy' (7df397a)
- **glyph:** refine 'Zedescender-cy' (f82c107)
- **glyph:** refine 'Ze-cy' (0a5cccc)
- **glyph:** refine 'W' (04990cf)
- **glyph:** refine 'Ve-cy' (7444b71)
- **glyph:** refine 'V' (a15748f)
- **glyph:** refine 'Pe-cy' (73ba7c9)
- **glyph:** refine 'OE' (759c871)
- **glyph:** refine 'M' (b477113)
- **glyph:** refine 'Je-cy' (6da3fad)
- **glyph:** refine 'J' (88fdc96)
- **glyph:** refine 'Germandbls' (2562fbd)
- **glyph:** refine 'Gemiddlehook-cy' (84b62a0)
- **glyph:** refine 'Eth' (d123cf8)
- **glyph:** refine 'Em-cy' (df1d23e)
- **glyph:** refine 'Ef-cy' (fcefc29)
- **glyph:** refine 'De-cy' (e1a3860)
- **glyph:** refine 'Dcroat' (70c9b39)
- **glyph:** refine 'D' (9b8c94e)
- **glyph:** refine 'Be-cy' (22529d9)
- **glyph:** refine 'B' (7c89a39)
- **glyph:** refine 'A-cy' (ba06b47)
- **glyph:** refine 'A' (93158b5)
- **glif:** adjust yOffset for various components in glyph files (ab06e89)

### Documentation

- add the About article and specimen images (f29e736)

### Maintenance

- update article assets (125d349)

### Dependencies

- bump octalfont to v0.8.1 (3cc4189)
- bump octalfont to v0.8.0 (c1fdb46)

## 0.003

npm package: `@octalmesh/octal-titan@0.1.2`

### Documentation

- describe the new release flow (e9edcb8)

### Maintenance

- **dependabot:** switch to monthly grouped updates with cooldown (5bc57f2)
- release from conventional commits with octalfont v0.6.0 (404e689)

### Dependencies

- bump octalfont to v0.7.0 (9e60ef5)

## 0.002

npm package: `@octalmesh/octal-titan@0.1.1`

### Minor Changes

- c50e9b8: Pin `octalfont` to `v0.5.1` to fix tarball paths in `npm publish`.

## 0.001

npm package: `@octalmesh/octal-titan@0.1.0`

### Minor Changes

- 709aa61: Catalan punt volat: `periodcentered.loclCAT` and its case form had no outline,
  so the middle dot vanished wherever the CAT language tag applied. Both now use
  the regular middle dot until a dedicated design is drawn.

- c7b955c: First public release of Octal Titan: a monospaced geometric typeface covering
  Latin and Cyrillic.

- e5207b6: Latvian ģ (gcommaaccent) now carries its comma above the letter instead of below the descender; winDescent drops from 550 to 410.
