# Sound engine

Sheetly plays scores with **[sfizz 1.2.3](https://github.com/sfztools/sfizz)**, an open-source SFZ sampler by the
sfizz contributors (SFZTools), built into the iOS app as native code. Licence:
[BSD-2-Clause](sfizz/LICENSE.txt).

The recordings it plays are listed in [sound-sources](../sound-sources/README.md).

These libraries are built into sfizz, each with its licence in [sfizz/third-party/](sfizz/third-party/):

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

Sheetly's own code around the sampler (the audio host and the player that feeds it notes) is Sheetly's and is not
open source.
