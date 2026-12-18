**Research preview · 18 December 2026**

No title has passed the gameplay and hardware checks. The project has a native diagnostic that can execute translated code, load more compiled PowerPC code when needed and draw recognizable screens.

## What has been verified

| Stage | Evidence | Limit |
| --- | --- | --- |
| Public converter | [Main at 16a53b1](https://github.com/Haisom/PS2-to-Wii-Recomp/tree/16a53b1c5e20bf57ad77e88b37355a8686677785) includes the graphics fixes that produced a readable memory-card prompt. | A successful link or a readable prompt cannot establish playability. |
| Later development builds | Scheduled Down and Cross inputs changed the selection and advanced to the opening publisher card. | These are private Wii-target test results. The corresponding changes may still be under review or local. |
| Native code loading | At a matched checkpoint the new placement reduced cumulative code bytes read by 84.5%. | No confirmed frame-rate improvement. |
| Audio and controls | The development runner submitted audio blocks and detected synthetic presses and releases. | Frequent audio gaps. Physical controllers, aiming and sound fidelity are unverified. |

[The latest diagnostic](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#expanded-profiling-during-the-opening) tracked 344 code blocks during the opening sequence. The last inspected frame still showed the opening card. The next rendering changes have passed synthetic checks and still need verification on the Wii target.

## What comes next

Trace code reloads during the opening, check the rendered output and keep unsupported code paths explicit. A playable conversion requires a representative gameplay loop, native execution throughout, working controls and repeatable verification.

[Test evidence and build identifiers](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility) · [Full roadmap](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Roadmap) · [Next engineering tasks](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Developer-Handoff#resume-here)
