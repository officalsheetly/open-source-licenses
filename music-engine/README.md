# Music engine

The libraries that draw the sheet, read imported PDFs and play the score.

| Component | Version | What Sheetly uses it for | Licence | Copyright |
| --- | --- | --- | --- | --- |
| [OpenSheetMusicDisplay](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay) | OpenSheetMusicDisplay 1.9.9 | Draws the sheet music on screen | [BSD-3-Clause](opensheetmusicdisplay/LICENSE.txt) | PhonicScore |
| [VexFlow](https://github.com/0xfe/vexflow) | 1.2.93, inside OpenSheetMusicDisplay | Music notation rendering | [MIT](vexflow/LICENSE.txt) | Mohit Muthanna Cheppudira |
| [pdf.js](https://github.com/mozilla/pdf.js) | pdf.js 6.4.299 (legacy build) | Reads the pages of a PDF you import, on the phone | [Apache-2.0](pdfjs/LICENSE.txt) | Mozilla Foundation |
| [SpessaSynth](https://github.com/spessasus/SpessaSynth) | spessasynth_core 4.3.8, spessasynth_lib 4.3.7 | The synthesizer that plays the score | [Apache-2.0](spessasynth/LICENSE.txt) | spessasus and contributors |

OpenSheetMusicDisplay's other parts (JSZip, loglevel, typescript-collections) are listed with their licences in
[app-libraries](../app-libraries/README.md). SpessaSynth is not stored in the app: the app loads these exact
versions from the jsDelivr CDN when it starts the player. The sound bank it plays is in
[sound-sources](../sound-sources/README.md).

Sheetly 2.6 adds a native player built on the sfizz sampler, with sampled instruments; SpessaSynth stays as the
fallback. See [sound-sources](../sound-sources/README.md#used-in-sheetly-26).
