## Objective and constraints

Build a reusable native PowerPC converter with optional title adapters. Only translated code and reimplemented services may run. Stop and report unsupported code. Keep original images read-only and all game-derived material, test profiles and captures outside Git. Use Dolphin only to test the generated Wii DOL in an isolated profile and close that process after testing. The software is open for experimental contributions. Require evidence of native gameplay and tested controls before marking a title playable.

## Latest verified progress

- One authorized US source is under analysis, Shadow of the Colossus. No title is playable. The native diagnostic reached the opening title card after scheduled input changed a menu selection. Physical controls, gameplay, audio, saves and frame rate remain unverified.
- The EE translation produced 167 C++ files from the ELF and three XFF candidates. The first seven-block build showed a **return from a loaded native PPC overlay** at 0x92320704, in addition to static EE code. The profiled build groups 153 units into 148 blocks sharing a 17 MiB code reservation. Bank count depends on the input profile.
- The IRX linker places 11 modules and discovers 1,806 roots. A single linked image yields 44,373 strict IOP entries. Repeating the generation with 23 older captures added produced an identical instruction table. The other historical count of 130,676 included scanning zero-filled memory. Never apply a link report's roots to arbitrary snapshots.
- At 163 dispatches the EE main thread was waiting on semaphore 13 after an asynchronous FILEIO stat. The disc RPC and six LOADFILE calls had already returned. FILEIO wrote its result to IOP RAM instead of the registered EE buffer. Correcting that destination let the completion handler signal the waiting thread. The earlier report confused an initial count of one with a semaphore ID.
- The strict Wii Makefile rejects interpreter builds. Capturing a new instruction never authorizes executing it. Supply verified inputs, regenerate and rebuild. The Wii ThreadLocal implementation still has a 32-slot limit and handle reuse needs checking.
- Main CLI translations use the optional PS2WII_CATALOG file. See [Localization](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Localization) for export and validation. The catalog reloads per command. Detailed errors and secondary tools still need coverage.

## Resume here

Use the [latest comparison](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#code-placement-during-the-opening) to reproduce the recorded placement. The 256-block trace reached capacity. Test the expanded profile after startup and record audio starvation separately from code loads.

Run 40 produced a **readable memory-card prompt** in source copy 311. Run 39 had scrambled text. Preserve the guest byte order of shared GS memory, even when writing wide pixels and reading narrow texture indices. Preserve raw VIF payloads when forwarding graphics commands. See [compatibility evidence](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility) for the tested build.

Run 41 found a disconnected Remote during both scheduled presses. Run 42 extended the idle timeout only for [button diagnostics](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Experimental-Diagnostics#checking-a-menu-with-diagnostic-inputs). The Remote remained available. SIO2 reported Down, release, Cross and release. The cursor moved from Retry to Continue and the opening title card appeared. The cause of the earlier disconnect remains unproven. See [run 42](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#first-menu-transition) for the exact build and limits.

[Run 43](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#input-timing-and-code-traffic) verified the same transition with input latched on guest vertical blanks. The game saw the requested masks and releases at 278, 282, 298 and 302. The last picture was the opening card. At vertical blank 352 the runner had loaded over 1.2 GB of native code. Audio DMA requested silence repeatedly when no mixed block was available. No physical controls, sound quality, saving or gameplay verified.

## Earlier investigations

[Synthetic checks](https://github.com/Haisom/PS2-to-Wii-Recomp/actions/workflows/synthetic.yml) run automatically on pushes to main and on pull requests. Use `python -m tools.check --cxx clang++` for one local summary. Keep all title diagnostics private.

The public preview at `fd678a4` passed all 25 Python tests, the C++ profile test and catalog validation from a clean checkout. The Wii runtime built there using private translated objects and a grouping plan. Its 300-second run reached 135 guest vertical blanks and 132 framebuffer copies. No recognizable game picture was captured. The runner passed the 16-mask cross-object vector check. Keep checking other vector operations and compiler versions.

Run 23 reached 246 guest vertical blanks and 243 framebuffer copies in 540 seconds. The burst after vertical blank 109 subsided around 180. Thread 11 blocked on semaphore 13 and thread 6 signaled it repeatedly. Keep semaphore handling intact. Run 24 cached the validated unit metadata and reached 287 vertical blanks and 284 copies in 540 seconds with the same placement. Both runs showed one untextured sprite in each retained graphics sample, matching draw and display pages, and no nonuniform picture.

Run 25 exercised 45 banks. Runs 26 and 27 added cumulative code and disc I/O and per-thread activity every 16 guest vertical blanks. Both retained 197 disc reads, zero short reads and a sleeping main thread after the dispatch burst. The 45-bank run reloaded 34 blocks per interval of one vertical blank from 208 to 272. The 43-bank run reloaded 39 from 272 to 352. The one shared checkpoint differed by 17 dispatches. Keep the strict comparison and avoid speed claims. All pictures remain uniform.

Use a fresh directory for each `--ee-unit-kib` value. The 16 KiB default reproduces the previous generator. All three sizes passed entry-table and direct-call checks. The 4 KiB variant compiled 657 PPC objects with 606 loadable units. Run 28 tested the 129-bank static placement for 480 seconds and retained all 14 checkpoints through vertical blank 224. Use a new placement profile for each layout. See [the build handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build) for staging and comparison.

Run 29 used the same 4 KiB DOL with 154 banks. The runs matched at 11 checkpoints. At guest vertical blank 176, the cumulative load count fell from 12,700 to 212. Run 30 matched all 20 run 29 checkpoints through 320 using 209 banks. It loaded each of the 232 observed blocks once. The display was still gray after loading stopped. Three units of the same module accounted for most repeated transitions. Avoid comparing grouped profiles with `compare-loads`, which requires identical unit grouping.

Run 31 grouped three units using the run 29 profile with `--min-reuses 5000000`. Run 32 returned to the run 30 placement with `PS2WII_REUSE_PROFILE=0` and reached 726 guest vertical blanks. The main thread slept at vertical blank 3 with no observed wake request. Other threads woke normally. At vertical blank 720 thread 6 recorded more than 2.7 million system calls in 16 vertical blanks. Preserve FILEIO completion behavior.

Run 33 confirmed that the Wii diagnostic loaded the US IR profile and saw a Remote connection. It saw no valid IR point. See [the input guide](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Wii-Controls) for the profile schema and synthetic test coverage. The title still has no verified gameplay control mapping.

Run 34 reached 294 guest vertical blanks and 289 framebuffer copies. The screen remained gray. Semaphore 13 had 908,336 waits and signals each with no blocks in the last complete interval. The SIF samples showed no queued requests. Thread 11 last slept at vertical blank 196 after a wake from thread 9. The private XFF2 correlation tool found one candidate near resource loading, corroborated by thread 12's entry. See the [handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build) for limits and reproduction.

Runs 35 and 36 added optional private EE memory snapshots. Run 36 confirmed the inferred module location. The active work item at guest vertical blanks 176 and 192 was gone by 208. All five queues were empty at 208 and 272. The stage script waited on three graphics completions while the callback's counter remained zero.

Run 37 corrected byte order in DMA, VIF and GIF transfers. The callback counter reached 205 by vertical blank 272. Stage loading resumed and 53 textured draws were observed in one copy. The first nonuniform source picture had only three nonblack pixels. Use the optional follow-up picture capture in the [handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build) to review later frames. The later workload reloaded 256 code blocks over 16 vertical blanks. Placement profiles from the earlier gray screen exclude this phase.

The Windows `build-diagnostic` run from a fresh output folder completed all eight original stages. Its DOL ran on the Wii target and returned from a loaded PPC overlay. All generated EE objects matched the earlier build. Removing the timestamp from the Wii runner gave matching hashes after forcing the affected object to recompile. Keep the GCC vector calling convention warning on the verification list.
