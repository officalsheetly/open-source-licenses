# PDF engine: MuseScore Studio 4.7.7 (GPL-3.0)

When you export a score as a PDF, Sheetly lays out the pages with the engraving engine of
**MuseScore Studio 4.7.7**, compiled to WebAssembly through [webmscore](https://github.com/crespinl/webmscore).
Sheetly 2.5.6 and later carry the engine inside the app, in the folder `mscore-4.7.7-s1` of the app bundle:

| File | sha256 |
| --- | --- |
| `webmscore.lib.js` | `5fcb9b6ff4fef3e4d32e3bbdb58faf0c2c2d21c00392341afedac54bd9fbdced` |
| `webmscore.lib.wasm` | `fca6c6ddc7e5bb3d08474d403bec6ce31b0d8715a4d020c75179420cbaa16cec` |
| `webmscore.lib.data` | `c4a3052a54c91e585175721c87d1ee6a830a11c1397c3dccd9db3f77f401e0e4` |

The same folder carries [COPYING.txt](COPYING.txt), [SOURCE.txt](SOURCE.txt) and the font licences in
[fonts/](fonts/). The copies here are taken from the app bundle for each release.

## Licence

The engine is free software under the **GNU General Public License, version 3** ([COPYING.txt](COPYING.txt):
MuseScore's notice and the full GPL-3 text). It comes with ABSOLUTELY NO WARRANTY. You may redistribute and
modify it under the terms of the GPL-3.

- MuseScore Studio: Copyright (C) 1999-2026 MuseScore Limited and others, https://github.com/musescore/MuseScore
- webmscore: LibreScore and contributors, GPL-3.0
- Qt 6.10.2: statically linked, used under the GPL-3.0, source at https://download.qt.io/archive/qt/6.10/6.10.2/single/

## Source code (GPL-3.0 section 6)

The complete corresponding source of the engine in the app is public:

**https://github.com/officalsheetly/sheetly-mscore-engine**
(the release in Sheetly 2.5.6: commit
[`1f7671ee`](https://github.com/officalsheetly/sheetly-mscore-engine/tree/1f7671eec7f878d0463ea6a54b359af4ad2061b6))

| In that repository | What it is |
| --- | --- |
| `webmscore/` | The exact source tree the engine was built from: webmscore commit `7414586f43f8068a94b6059dc6cf2049336491db` (MuseScore v4.7.7 with the webmscore WebAssembly layer), submodules included |
| `tools/mscore-wasm/patches/0001-sheetly-engrave.patch` | Sheetly's changes to it |
| `tools/mscore-wasm/` | The build: Dockerfile and `build.sh` (emscripten 4.0.7, Qt 6.10.2 `wasm_singlethread`); it rebuilds the three files byte for byte |
| `app/engine-page.js` | The script the app runs in the engine's page to drive it, published under the GPL-3.0 like the engine |
| `style/sheetly-a4.mss` | The page style the app engraves with |
| `SHA256SUMS` | The three files as the app ships them (the table above) |

If you would rather have the source on a physical medium, or have any question about it, write to
hello@trysheetly.com. This offer stands for as long as Sheetly ships the engine and for at least three years after.

## The rest of the app

The engine runs in its own hidden web page inside the app. The app hands it a MusicXML file and a page style and
reads back a PDF; nothing else passes between them. The rest of Sheetly is a separate program and is not covered by
the GPL.

## Your PDFs

A PDF the engine makes from your music is your document. MuseScore's notice in [COPYING.txt](COPYING.txt) includes
a font exception: embedding the engine's fonts in a document does not by itself put that document under the GPL.

## Fonts inside the engine

| Font | Licence | File |
| --- | --- | --- |
| Leland, Leland Text (MuseScore) | SIL Open Font License 1.1 | [fonts/LICENSE-Leland.txt](fonts/LICENSE-Leland.txt) |
| Edwin (MuseScore) | SIL Open Font License 1.1 | [fonts/LICENSE-Edwin.txt](fonts/LICENSE-Edwin.txt) |
| Bravura, Bravura Text (Steinberg) | SIL Open Font License 1.1 | [fonts/LICENSE-Bravura.txt](fonts/LICENSE-Bravura.txt) |
| DejaVu Sans | Bitstream Vera / Arev / DejaVu licence | [fonts/LICENSE-DejaVu.txt](fonts/LICENSE-DejaVu.txt) |
