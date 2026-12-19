**Research preview · 18 December 2026**

No title has passed the gameplay and hardware checks. The project has a native diagnostic that can execute translated code, load more compiled PowerPC code when needed and draw recognizable screens.

## What has been verified

| Stage | Evidence | Limit |
| --- | --- | --- |
| Public converter | [Main at 16a53b1](https://github.com/Haisom/PS2-to-Wii-Recomp/tree/16a53b1c5e20bf57ad77e88b37355a8686677785) includes the graphics fixes that produced a readable memory-card prompt. | A successful link or a readable prompt cannot establish playability. |
| Later development builds | Scheduled Down and Cross inputs changed the selection and advanced to the opening publisher card. | These are private Wii-target test results. The corresponding changes may still be under review or local. |
| Native code loading | Between guest vertical blanks 352 and 368, the [latest placement](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#opening-graphics-and-code-placement) reduced actual loads from 2,374 to 1,056. | No confirmed frame-rate improvement. |
| Audio and controls | The development runner submitted audio blocks and detected synthetic presses and releases. | Frequent audio gaps. Physical controllers, aiming and sound fidelity are unverified. |

[Runs 47 and 48](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#opening-graphics-and-code-placement) matched at all 24 shared checkpoints for dispatch counts and disc activity. All 11 shared source images matched. The last additional picture still showed the opening publisher card. Audio underruns remain frequent.

## What comes next

Measure time spent reading and preparing native code, check rendering beyond the publisher card and keep unsupported paths explicit. A playable conversion requires a representative gameplay loop, native execution throughout, working controls and repeatable verification.

[Test evidence and build identifiers](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility) · [Full roadmap](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Roadmap) · [Next engineering tasks](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Developer-Handoff#resume-here)
