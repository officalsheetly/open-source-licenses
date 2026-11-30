# Sound sources

The recordings Sheetly's instruments and sounds are made from. Sheetly built its instruments from them: notes
split, tuned, level-matched, looped and compressed to Ogg Vorbis. They are played by the
[sound engine](../sound-engine/README.md).

## Instruments

| Instrument | Source | Licence |
| --- | --- | --- |
| Piano | **Salamander Grand Piano V3** by Alexander Holm (Yamaha C5; [archive.org](https://archive.org/details/SalamanderGrandPianoV3), SFZ edition [sfzinstruments/SalamanderGrandPiano](https://github.com/sfzinstruments/SalamanderGrandPiano)) | [CC BY 3.0](salamander-grand-piano/LICENSE.txt), credit in [NOTICE.md](../NOTICE.md) |
| Trumpet, trombone, clarinet, acoustic guitar | [University of Iowa Musical Instrument Samples](https://theremin.music.uiowa.edu/MIS.html), Electronic Music Studios, University of Iowa (Lawrence Fritts) | [Free for any project, without restrictions](iowa-mis/TERMS.txt) |
| Flute, violin | [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE) (VS Chamber Orchestra: Community Edition), Versilian Studios | [CC0 1.0](vsco-2-ce/LICENSE.txt) |
| Alto saxophone | [Weresax](https://github.com/sfzinstruments/karoryfer.weresax), Karoryfer Samples | [CC0 1.0](karoryfer-weresax/LICENSE.txt) |
| Cello, drums and every other instrument | [GeneralUser GS 2.0.3](https://schristiancollins.com/generaluser.php) by S. Christian Collins, converted to SFZ with its samples unchanged | [GeneralUser GS License v2.0](generaluser-gs/LICENSE.txt): free to use, including commercially |

## When the sound engine is not available

On devices or builds where the native sound engine cannot run, the app plays the score with SpessaSynth (see
[music-engine](../music-engine/README.md)) and these banks:

| Sound bank | Source | Licence |
| --- | --- | --- |
| Every instrument and the drum kit | GeneralUser GS 2.0.3 (above), the SF3 edition distributed with SpessaSynth, loaded from jsDelivr | [GeneralUser GS License v2.0](generaluser-gs/LICENSE.txt) |
| Fallback, only if GeneralUser GS cannot load | FluidR3Mono GM, by Frank Wen (FluidR3) and Michael Cowgill (mono edition), as distributed with [MuseScore 4.7.2](https://github.com/musescore/MuseScore/tree/v4.7.2/share/sound) | [MIT](fluidr3mono/LICENSE.md) |

## Other sounds

| Sound | Source | Licence |
| --- | --- | --- |
| Onboarding music | Joseph Haydn, String Quartet Op. 64 No. 5 "The Lark", I. Allegro moderato, performed by the Musopen String Quartet ([Musopen](https://musopen.org/music/5261-string-quartets-hob-iii63-68/), [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Haydn_-_String_Quartet,_Op._64_No._5_in_D_major_%27The_Lark%27_-_I._Allegro_moderato_(Musopen_String_Quartet).flac)) | Public domain (recording released into the public domain by Musopen; the composition's copyright has expired). Sheetly cut the exposition into a seamless loop, compressed and normalised it. |
| Onboarding answer notes | Rendered by Sheetly from the instruments above | As the instrument's source |
| Count-in clicks, metronome, onboarding pop | Made by Sheetly (synthesised) | Sheetly's own |
