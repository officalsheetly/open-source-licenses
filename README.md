# Open-source licenses in Sheetly

Sheetly is an iOS app that reads sheet music, plays it back and helps you practise. It is built with the help of a
lot of open-source software, fonts and freely licensed recordings. This repository lists every one of them, with
its full licence text, and the source code the GNU GPL asks for.

In the app: **Settings → Help & legal → Open source licenses** opens this page.

<!-- counts:start (scripts/oss-licenses/generate.mjs writes this block) -->
- App libraries: **683** npm packages (58 direct, 47 with iOS native code)
- Native iOS libraries from CocoaPods: **20**
- Generated 2026-11-29 for Sheetly 2.5.6
<!-- counts:end -->

## What Sheetly uses

| Group | What it is | Details |
| --- | --- | --- |
| [App libraries](app-libraries/README.md) | React Native, Expo and every other npm package the app is built from | MIT, ISC, BSD, Apache-2.0 and others, one licence file per package |
| [PDF engine](pdf-engine/README.md) | MuseScore Studio 4.7.7 engraving, compiled to WebAssembly: it lays out the PDFs you export | **GPL-3.0**, with the complete corresponding source |
| [Music engine](music-engine/README.md) | OpenSheetMusicDisplay and VexFlow draw the sheet, pdf.js reads imported PDFs, SpessaSynth plays the score | BSD-3-Clause, MIT, Apache-2.0 |
| [Sound sources](sound-sources/README.md) | The recordings the instruments are made from | GeneralUser GS licence, MIT, public domain; in Sheetly 2.6 also CC BY 3.0, CC0 and the University of Iowa terms |
| [Fonts](fonts/README.md) | Sheetly's own typefaces and the open fonts they are built on | SIL Open Font License 1.1 |
| [Native iOS libraries](native/README.md) | Libraries compiled into the iOS app from CocoaPods (image decoding, in-app purchases, React Native's C++ core) | MIT, BSD, Apache-2.0, Boost |

[NOTICE.md](NOTICE.md) collects the attributions these licences ask for (credits, copyright lines and notices).

## Not covered here

- Sheetly's own code, its mascot, icons, artwork and the Sheetly Logo typeface belong to Sheetly and are not open source.
- The scanner and the AI coach run on Sheetly's servers. They are not part of the app you install.
- Music you scan, import or write is yours. A PDF you export from Sheetly is not covered by the PDF engine's GPL
  (see [pdf-engine](pdf-engine/README.md)).

## Questions

Write to hello@trysheetly.com. If you are the author of something listed here and something is missing or wrong,
we will fix it.

The lists in `app-libraries/` and `native/` are generated for each release from the app's dependency tree, so they
match what the app is built from.
