<p align="center">
  <img src="assets/sheetly-icon.png" alt="Sheetly" width="96" height="96">
</p>

<h1 align="center">Open-source licences in Sheetly</h1>

Sheetly is an iPhone and iPad app that reads sheet music, plays it back and helps you practise. It is built on a
lot of open-source software, fonts and freely licensed recordings. This repository lists every one of them with its
full licence text, collects the credits those licences ask for, and points to the source code the GNU GPL asks for.

In the app, **Settings → Help & legal → Open-source licences** opens this page.

<!-- counts:start (scripts/oss-licenses/generate.mjs writes this block) -->
- App libraries: **690** npm packages (59 direct, 54 with iOS native code)
- Native iOS libraries from CocoaPods: **20**
- Generated 2026-11-30 for Sheetly 3.0
<!-- counts:end -->

## What is in here

| Folder | What it covers | Licences |
| --- | --- | --- |
| [app-libraries](app-libraries/README.md) | React Native, Expo and every other npm package the app is built from | MIT, ISC, BSD, Apache-2.0 and others, one licence file per package |
| [native](native/README.md) | iOS libraries compiled into the app from CocoaPods: image decoding, in-app purchases, React Native's C++ core | MIT, BSD, Apache-2.0, Boost |
| [music-engine](music-engine/README.md) | Drawing the sheet (OpenSheetMusicDisplay, VexFlow), reading imported PDFs (pdf.js), the fallback synthesizer (SpessaSynth) | BSD-3-Clause, MIT, Apache-2.0 |
| [sound-engine](sound-engine/README.md) | sfizz, the sampler that plays every instrument, and the libraries inside it | BSD-2-Clause and others |
| [sound-sources](sound-sources/README.md) | The recordings the instruments are made from | CC BY 3.0, CC0, University of Iowa terms, GeneralUser GS licence, MIT, public domain |
| [pdf-engine](pdf-engine/README.md) | MuseScore Studio 4.7.7 engraving, which lays out the PDFs you export | **GPL-3.0**, source in [sheetly-mscore-engine](https://github.com/officalsheetly/sheetly-mscore-engine) |
| [fonts](fonts/README.md) | Sheetly's typefaces and the open fonts they are built on | SIL Open Font License 1.1 |

[NOTICE.md](NOTICE.md) collects the credits, copyright lines and notices these licences ask for.

## Not covered here

- Sheetly's own code, its mascot, icons, artwork and the Sheetly Logo typeface belong to Sheetly and are not open source.
- The scanner and the practice coach run on Sheetly's servers. They are not part of the app you install.
- Music you scan, import or write is yours. A PDF you export from Sheetly is not covered by the PDF engine's GPL
  (see [pdf-engine](pdf-engine/README.md#your-pdfs)).

## Kept up to date

The lists in `app-libraries/` and `native/`, the PDF engine's licence files and the block at the top of this page
are regenerated from the app's own dependency tree for every release, and the app's test suite fails when what the
app ships and what this page lists drift apart.

## Questions

Write to hello@trysheetly.com. If you are the author of something listed here and something is missing or wrong,
we will fix it.
