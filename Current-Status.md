**Research preview · 19 December 2026**

No title has passed the gameplay and hardware checks. The project has a native diagnostic that can execute translated code, load more compiled PowerPC code when needed and draw recognizable screens.

## Public release

[v0.1.0-alpha.1](https://github.com/Haisom/PS2-to-Wii-Recomp/releases/tag/v0.1.0-alpha.1) is a source-only preview for contributors. It includes [the VU recording fix](https://github.com/Haisom/PS2-to-Wii-Recomp/pull/10) and keeps the stopped diagnostic visible until HOME or the test timeout. [Checks on the tagged revision](https://github.com/Haisom/PS2-to-Wii-Recomp/actions/runs/50488957610) passed. On a clean checkout of the same source tree, the local checks passed 47 Python tests, six C++ programs and the English catalog round trip. The release includes no game data or ready-to-run Wii game.

## What has been verified

| Stage | Evidence | Limit |
| --- | --- | --- |
| Public converter | [Main at 16a53b1](https://github.com/Haisom/PS2-to-Wii-Recomp/tree/16a53b1c5e20bf57ad77e88b37355a8686677785) includes the graphics fixes that produced a readable memory-card prompt. | A successful link or a readable prompt cannot establish playability. |
| Later development builds | Scheduled Down and Cross inputs changed the selection and advanced to the opening publisher card. | These are private Wii-target test results. The corresponding changes may still be under review or local. |
| Private vector translation | Run 55 captured a missing VU1 program. The compiler generated two entries, including a jump target. Both entries and their linked PowerPC addresses were checked in build 56. | Native execution past the previous stop still needs verification. |
| Native code loading | Between guest vertical blanks 352 and 368, the [latest placement](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#opening-graphics-and-code-placement) reduced actual loads from 2,374 to 1,056. | No confirmed frame-rate improvement. |
| Audio and controls | The development runner submitted audio blocks and detected synthetic presses and releases. | Frequent audio gaps. Physical controllers, aiming and sound fidelity are unverified. |

[Runs 50 and 51](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#timing-native-code-loads) matched all 13 shared source pictures. The last sampled picture still showed the publisher card. The file layout experiment did not demonstrate an overall speed gain. Audio underruns remain frequent.

## What comes next

Check the new VU1 translation past guest vertical blank 554. Compare scheduled input, shared pictures and the next visible scene. Continue stopping on unsupported paths. A playable conversion requires a representative gameplay loop, native execution throughout, working controls and repeatable verification.

[Test evidence and build identifiers](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility) · [Full roadmap](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Roadmap) · [Next engineering tasks](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Developer-Handoff#resume-here)
