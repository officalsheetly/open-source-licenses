# Sound sources

The recordings Sheetly's instruments and sounds are made from.

## In the app today

| Sound | Source | Licence |
| --- | --- | --- |
| Every instrument and the drum kit in score playback | [GeneralUser GS 2.0.3](https://schristiancollins.com/generaluser.php) by S. Christian Collins (the SF3 edition distributed with SpessaSynth, loaded from jsDelivr) | [GeneralUser GS License v2.0](generaluser-gs/LICENSE.txt): free to use, including commercially |
| Fallback sound bank, only if GeneralUser GS cannot load | FluidR3Mono GM, by Frank Wen (FluidR3) and Michael Cowgill (mono edition), as distributed with [MuseScore 4.7.2](https://github.com/musescore/MuseScore/tree/v4.7.2/share/sound) | [MIT](fluidr3mono/LICENSE.md) |
| Onboarding music | Joseph Haydn, String Quartet in D major Op. 64 No. 5 "The Lark", I. Allegro moderato, performed by the Musopen String Quartet ([Musopen](https://musopen.org/music/5261-string-quartets-hob-iii63-68/), [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Haydn_-_String_Quartet,_Op._64_No._5_in_D_major_%27The_Lark%27_-_I._Allegro_moderato_(Musopen_String_Quartet).flac)) | Public domain (recording released into the public domain by Musopen; the composition's copyright has expired). Sheetly cut the exposition into a seamless loop, compressed and normalised it. |
| Onboarding pop, count-in clicks, metronome | Made by Sheetly (synthesised) | Sheetly's own |

## Used in Sheetly 2.6

Sheetly 2.6 plays scores with a native sampler and sampled instruments. Sheetly built its sound packs from these
recordings: notes split, tuned, level-matched, looped and compressed to Ogg Vorbis.

| Instrument | Source | Licence |
| --- | --- | --- |
| Piano | **Salamander Grand Piano V3** by Alexander Holm (Yamaha C5; [archive.org](https://archive.org/details/SalamanderGrandPianoV3), SFZ edition [sfzinstruments/SalamanderGrandPiano](https://github.com/sfzinstruments/SalamanderGrandPiano)) | [CC BY 3.0](sheetly-2.6/salamander-grand-piano/LICENSE.txt), credit in [NOTICE.md](../NOTICE.md) |
| Trumpet, trombone, clarinet, acoustic guitar | [University of Iowa Musical Instrument Samples](https://theremin.music.uiowa.edu/MIS.html), Electronic Music Studios, University of Iowa (Lawrence Fritts) | [Free for any project, without restrictions](sheetly-2.6/iowa-mis/TERMS.txt) |
| Flute, violin | [VS Chamber Orchestra: Community Edition](https://github.com/sgossner/VSCO-2-CE) (VSCO 2 CE), Versilian Studios | [CC0 1.0](sheetly-2.6/vsco-2-ce/LICENSE.txt) |
| Alto saxophone | [Weresax](https://github.com/sfzinstruments/karoryfer.weresax), Karoryfer Samples | [CC0 1.0](sheetly-2.6/karoryfer-weresax/LICENSE.txt) |
| Cello, drums and every other instrument | GeneralUser GS 2.0.3 (above), converted to SFZ with its samples unchanged | [GeneralUser GS License v2.0](generaluser-gs/LICENSE.txt) |

The sampler is **[sfizz 1.2.3](https://github.com/sfztools/sfizz)** by the sfizz contributors (SFZTools),
[BSD-2-Clause](sheetly-2.6/sfizz/LICENSE.txt). These libraries are built into it, each with its licence in
[sheetly-2.6/sfizz/third-party/](sheetly-2.6/sfizz/third-party/):

| Library | Licence |
| --- | --- |
| Abseil C++ (Google) | Apache-2.0 |
| atomic_queue (Maxim Egorushkin) | MIT |
| Cephes (Stephen L. Moshier) | BSD-3-Clause wrapper, used with the author's permission |
| cpuid and platform (Steinwurf ApS) | BSD-3-Clause |
| dr_libs (David Reid) | Unlicense or MIT-0 |
| ghc::filesystem (Steffen Schümann) | MIT |
| HIIR (Laurent de Soras) | WTFPL |
| jsl (Jean Pierre Cimalando) | BSL-1.0 |
| KISS FFT (Mark Borgerding) | BSD-3-Clause |
| libaiff (Marco Trillo) | MIT |
| pugixml (Arseny Kapoulkine) | MIT |
| SIMDe (Evan Nemerson and contributors) | MIT |
| spline (Roland Rabien) | BSD-3-Clause |
| st_audiofile (Jean Pierre Cimalando) | BSD-2-Clause |
| stb_vorbis (Sean Barrett) | MIT or public domain |
| Tuning library (Paul Walker, Surge Synth Team) | MIT |
| WavPack (David Bryant) | BSD-3-Clause |

The licence files for the 2.6 sources are in [sheetly-2.6/](sheetly-2.6/).
