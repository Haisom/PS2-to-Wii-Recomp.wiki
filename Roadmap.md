This checklist tracks public code and local research. See [current status](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Current-Status) for the distinction. A source translation or link does not pass a milestone that requires a running native Wii game.

Use the [plain-English glossary](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Glossary) to look up abbreviations, build stages and evidence terms.

## Tracking progress

Each numbered section has a [GitHub milestone](https://github.com/Haisom/PS2-to-Wii-Recomp/milestones). Choose the milestone whose verification criteria best match your change. GitHub counts closed issues and pull requests in its progress bars. Use the checklists here to see which engineering requirements still need evidence.

| Roadmap sections | Related work on GitHub |
| --- | --- |
| Contributor workflow and inputs | [0. Collaboration](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/1) · [1. Disc and executable intake](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/2) |
| Translation and execution | [2. Native translation](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/3) · [3. Wii runtime and loading](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/4) |
| Devices and gameplay | [4. Input profiles](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/5) · [5. First native conversion](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/6) |
| Further work | [6. Performance and graphics](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/7) · [7. Localization](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/8) · [8. Broader compatibility](https://github.com/Haisom/PS2-to-Wii-Recomp/milestone/9) |

See [research credits](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/References#comparative-research) for the authors and sources behind the proposed work. Cite original authors and contributors when documenting a design and preserve upstream notices when adapting code.

### When to add saves, mods, cheats and achievements

These features are planned. Keep the unmodified native game playable offline. Each row starts when its prerequisite works for the title being tested.

| Start when | Next work | Why here |
| --- | --- | --- |
| The converter can identify the exact release | [Record identity and file layout](#game-identity) | Save importers, mods and cheat tables must select the right revision. |
| The game can write and reload a fresh Wii save | [Import PS2 progress](#ps2-save-conversion) | A working save gives us a reference and a recovery path. |
| The native game launches reliably from a stable SD or USB location | [Add a Wii Menu forwarder channel and loader cover art](#wii-menu-forwarder-channels-and-loader-cover-art) | A channel needs a dependable launch target. Artwork and save import can progress independently. |
| Native gameplay, storage and the launch format are repeatable | [Verify full RiftWii mod compatibility](#riftwii-mod-compatibility) | Compare each pack against a clean launch with separate saves. |
| Game state can be read consistently across loads and restarts | [Build complete cheat tables](#per-game-cheat-tables) and [test RetroAchievements](#retroachievements) | Both need reliable state locations. Test achievements without cheats. Neither feature has to wait for the other to be complete. |

## 0. Repository safety and collaboration — Partial

- [x] Keep user images, firmware, extracts, and generated game outputs outside the repository.
- [x] Include project license, contribution rules, third-party notices, and ignore rules.
- [x] Create the public GitHub repository.
- [x] Open the software project to experimental contributions before playable conversion.
- [x] Explain the project’s development process, contributor options and terminology in a [glossary](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Glossary).
- [x] Verify a clean public clone, run synthetic checks and rebuild the Wii diagnostic runtime using private generated inputs.
- [x] Publish a [versioned source preview](https://github.com/Haisom/PS2-to-Wii-Recomp/releases/tag/v0.1.0-alpha.1) from a revision with passing synthetic checks.
- [x] Automate public Python, C++20 and converter catalog checks for main-branch pushes and pull requests. [First hosted run](https://github.com/Haisom/PS2-to-Wii-Recomp/actions/runs/50173362683) passed.
- [x] Require [separate converter and compiled runtime checks](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Contributing#synthetic-verification) before merging. [Both passed on main](https://github.com/Haisom/PS2-to-Wii-Recomp/actions/runs/50491113560).
- [x] Publish a [security policy](https://github.com/Haisom/PS2-to-Wii-Recomp/security/policy), enable private reports, scan C++, Python and GitHub Actions with CodeQL, and check pinned Actions dependencies with [Dependabot](https://github.com/Haisom/PS2-to-Wii-Recomp/blob/main/.github/dependabot.yml).
- [ ] Document a complete reproducible contributor build from a fresh checkout.

### AI agent repository map (deferred)

- [ ] Revisit the map once the converter has a reproducible build and the core directories, entry points and test commands have stayed consistent across successive releases. Until then, use the [developer handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Developer-Handoff), source search and existing tests.
- [ ] At that point, trial a short, optional index linking each topic to its source files, key functions and tests. Compare it with targeted searches on unfamiliar tasks. Measure time, tokens and correctness. Adopt it only if it helps contributors and their agents enough to justify maintenance.
- [ ] If adopted, check references in the existing GitHub Actions workflow and link the index from `AI_CONTEXT.md`. Keep private inputs and generated game data out of the index.

## 1. Disc and executable intake — Partial

- [x] Inspect selected raw-sector ISO-9660 images and resolve SYSTEM.CNF BOOT/BOOT2.
- [x] Validate supported 32-bit little-endian PS2 ELF files.
- [x] Inventory and extract common ELF, XFF, and IRX candidates with hashes.
- [ ] Cover proprietary, embedded, encrypted, and dynamically generated loaders.
- [ ] Verify intake across multiple independent input sets.

### Game identity

- [ ] Record the source serial, region, revision and local fingerprint. Give each conversion a stable Wii identity. Track the converter build and active mod profile separately so updating the converter does not orphan saves.
- [ ] Preserve a mapping from source files to converted resources. Identify which files can be replaced at launch and which changes require recompilation. Test two releases of a synthetic title and reject mismatched inputs.

## 2. Native code translation — Partial

- [x] [Compile and run synthetic EE and IOP code on the host](https://github.com/Haisom/PS2-to-Wii-Recomp/actions/runs/50492229414) with both branch outcomes checked. Wii execution needs separate verification.
- [x] Capture a missing VU1 program in a private Wii diagnostic, translate it in strict mode and verify the program table in a new PowerPC build.
- [ ] Confirm execution of both newly translated vector paths on the Wii target and record the next verified scene or failure.
- [x] Generate EE C++ for the initial authorized source ELF and three XFF candidates.
- [x] Link seven Wii PPC overlay chunks containing 153 EE unit entries.
- [x] Compile 44,373 IOP entries from 11 linked IRXs and check the instruction table against historical captures.
- [x] Detect changed/uncompiled IOP code at runtime and capture a valid snapshot at 0x000256A0.
- [x] Observe calls into several statically linked EE PPC AOT entries in a Wii-target run.
- [x] Trace a loaded generated EE PPC unit returning through the native overlay loader.
- [x] Check EE translation at 4, 8 and 16 KiB and verify generated direct calls and entry tables.
- [x] Build and run the 4 KiB translation on the same Wii target and record memory traffic.
- [ ] Check the cause of differences in disc and dispatch counters across EE translation sizes.
- [ ] Check calls, jumps and returns across translated units, including delay slots and jumps that discard the return address. Use synthetic loops to verify that jumps keep a constant call depth. See [psxrecomp’s jump tests](https://github.com/marinocg/psxrecomp/blob/develop/tests/unit/control_flow_jump_semantics_test.cpp).
- [ ] When an indirect call reaches missing code, report the caller address, source register and destination. Use the [psxrecomp discovery pipeline](https://github.com/marinocg/psxrecomp/blob/develop/docs/architecture/pipeline.md#L55-L69) to compare how each pass finds possible callbacks. Require a verified native target before execution.
- [ ] Cover dynamic EE, IOP, and VU code and report unsupported paths.
- [ ] Compare translated behavior against repeatable instruction-level traces.

## 3. Wii runtime and loading — Partial

- [x] Build a diagnostic Wii PowerPC DOL with STRICT_AOT=1.
- [x] Build a strict diagnostic from the ISO in one command in a fresh output directory, then run that specific executable and verify a native overlay return.
- [x] Run the DOL as a Wii target; runner trace reached boot_complete.
- [x] Make native translation mandatory in the Wii Makefile and verify rejection of STRICT_AOT=0.
- [x] Verify one generated PPC unit with a synthetic fixture; it does not verify game code or gameplay.
- [x] Replace unsupported libogc pthread-specific storage with a 32-slot LWP-handle ThreadLocal path; repeated thread lifetimes remain unverified.
- [x] Trace the sustained semaphore wait and correct the destination of asynchronous FILEIO completions.
- [x] Verify a display request and a 640×448 source copy to the Wii framebuffer.
- [x] Trace scheduler activity and distinguish draw targets from displayed pages during the solid-color frames.
- [x] Count code reloads, disc reads and scheduled threads at fixed guest vertical blank intervals. Reject comparisons when dispatch totals or disc activity differ.
- [x] Trace main thread sleep and wake requests and measure system call activity during uniform frames.
- [x] Separate semaphore traffic from blocking and correlate a sleeping worker with a candidate XFF2 call site using a second thread entry.
- [x] Verify the inferred module location at runtime and trace the worker's outstanding requests around the last resource reads.
- [x] Verify native graphics completion delivery and resumption of stage loading.
- [x] Identify the graphics completion wait after disc reads stop. Correct byte order in the Wii transfer path.
- [x] Identify the first nonuniform picture. Run 37 captured only three nonblack pixels during startup.
- [x] Identify the first recognizable interface in a private Wii-target capture. Run 39 showed a memory-card prompt with scrambled letters.
- [x] Verify readable prompt text in the Wii runner’s source image after correcting GS memory byte order in run 40.
- [x] Distinguish scheduled button presses from pad output during a private run. Both presses in run 41 occurred with the primary device disconnected.
- [x] Verify nonzero pad responses with a connected Remote during scheduled input. Run 42 used an extended idle timeout.
- [x] Verify a change of selection and an input-driven transition using the controller bridge. Run 42 advanced to the opening title card.
- [x] Verify the transition with input latched at guest VBlank. Run 43 showed the opening card and recorded audio DMA activity with frequent gaps.
- [ ] Advance beyond the opening card, reduce audio underruns and check audible output against a reference.
- [ ] Verify a representative gameplay loop.
- [x] Verify a generated code overlay returned on the Wii target.
- [x] Test eight independently reusable code banks inside the 17 MiB reservation, collecting traces of nested loads and bank reuse.
- [x] Use a matching earlier trace to guide placement of blocks missed by static call analysis.
- [x] Collect reuse across hits and restored callers. Check the linked extent of every block in a ten-bank layout and verify every entry offset before staging.
- [x] Add a delayed start for reuse profiling and check that earlier references consume no recording slots in a synthetic test.
- [x] Compare two placements using an opening profile. The [matched comparison](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#code-placement-during-the-opening) ends at vertical blank 320. The profile was truncated.
- [x] Record an untruncated profile during the opening. Run 46 tracked 344 distinct blocks.
- [x] Compare the page-based renderer against the previous Wii build. All 11 sampled source pictures matched in [runs 46 and 47](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#opening-graphics-and-code-placement).
- [x] Reduce reloads between guest vertical blanks 352 and 368. [Run 48](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#opening-graphics-and-code-placement) measured 1,056 loads, down from 2,374.
- [x] [Time file operations and code preparation separately](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#timing-native-code-loads). Test grouping frequent callers and shortening file paths on the Wii target.
- [ ] Investigate repeat reads, measure frame costs outside the loader, and verify the next scene after the publisher card.
- [x] Compare the optimized Wii framebuffer converter against the original output bytes on synthetic and private source frames on the host.
- [ ] Measure the cost of display conversion on the Wii target and verify video output on hardware.
- [x] Check cached native unit lookup across modules and colliding indices. Exercise it in a 43-bank Wii-target run.
- [x] Verify the effect of profile-guided placement on 4 KiB native code loads at 11 matching checkpoints.
- [x] Reuse measured sizes from a prior link. Check all 606 extents and verify a single load per observed block over the tested interval.
- [ ] Measure actual reloads for the 45-bank layout at matching guest checkpoints.
- [ ] Exercise inter-chunk calls and verify suspended callers resume after restoring their chunk.
- [ ] Verify IOP module placement/order against live loading.
- [ ] Complete kernel, DMA, timers, interrupts, memory-card, disc, SIF, and related services.
- [ ] Give each title an isolated Wii save location. Verify new saves, multiple slots, overwrite, full storage, interrupted writes, recovery and a cold restart before importing existing progress. Keep a recoverable last good copy.
- [ ] Complete Wii-native graphics, audio, storage, and timing paths.
- [ ] When testing USB startup on hardware, compare [RiftWii’s drive detection deadlines](https://github.com/KakarottoCake/Riftwii/blob/main/docs/USB_SCAN.md). Check absent, slow and ready devices. Bound startup retries separately from reading a large file and report the failed step.

## 4. Wii devices — Prototype only

- [x] Compile per-title controller profiles, bind them to the boot argument and test mapping with synthetic readings.
- [x] Check Nunchuk and Classic Controller button separation against installed Wii headers at compile time.
- [ ] During hardware testing, compare [RiftWii’s controller and per-game settings](https://github.com/KakarottoCake/Riftwii). Verify profile selection, disconnect, reconnect and fallback controls with each supported device. Record which combinations work on hardware.
- [ ] Verify Wii Remote, Nunchuk, Classic Controller, and GameCube profiles in converted gameplay.
- [ ] Verify Wii Remote IR pointer aiming with the Sensor Bar. Check alignment, sensitivity and what happens when the pointer leaves the screen.
- [ ] Verify MotionPlus gyro input and per-title mapping.
- [ ] Verify Zapper-style trigger controls.
- [ ] Verify Balance Board support where applicable.
- [ ] Keep traditional controls where practical and record each tested mapping.

## 5. First end-to-end native conversion — Not achieved

- [ ] Build a complete Wii PPC executable from an authorized user-supplied PS2 input.
- [ ] Show all executed PS2 paths are translated native PPC with no interpreter/emulator fallback.
- [ ] Run a representative gameplay loop as a Wii title.
- [ ] Check core graphics, audio, saves, input, and stability.
- [x] Keep a [per-title compatibility report](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility) with build hashes and observed limits.
- [ ] Document a reproducible gameplay check with the exact input profile and limitations.

### PS2 save conversion

- [ ] Read a user-owned PS2 memory-card image or exported save without changing it. Match the title, region and revision to the recompiled Wii game. Explain unsupported formats and mismatches before writing anything.
- [ ] Convert the selected progress into a Wii save the matching recompiled game can load. Preserve slots, settings and progress. Handle title-specific formats and integrity fields through adapters where necessary. Import into a new slot or isolated copy and offer rollback.
- [ ] Load the imported save on Wii, check known progress and inventory, play forward, save again, power down and reload. Verify the source and existing Wii saves are unchanged. Test corrupt input, interrupted import and wrong-title rejection with synthetic fixtures in CI. Keep real saves private.

### Wii Menu forwarder channels and loader cover art

Offer an optional **forwarder channel** for each recompiled game once its title identity, launch path and storage layout are stable. The channel starts the matching native Wii executable on SD or USB. The player can still launch the game directly. See [the FCE Ultra GX contributors’ explanation of a forwarder](https://github.com/dborth/fceugx/blob/master/README.md#about-the-forwarder-channel).

- [ ] **Wii Menu icon.** Show a per-game animated channel icon (`icon.bin`) in the Wii Menu grid. Verify the title, legibility and animation loop at thumbnail size.
- [ ] **Channel banner and sound.** When the player selects the channel, show a larger animated banner (`banner.bin`) and play a short game music cue or sound effect (`sound.bin`). Preview the animation and audio together. Test repeat selection, mute, missing audio, localized names, 4:3 and 16:9. See [WiiBrew’s banner format reference](https://wiibrew.org/wiki/Opening.bnr).
- [ ] **Loader cover art.** Export a separate cover for compatible loaders, including [RiftWii](#riftwii-mod-compatibility). Check naming, dimensions, title matching and display in each supported view. Use original fallback artwork and a silent preview when local media is unavailable. Keep user-supplied or game-derived artwork, music and effects private.
- [ ] **Optional WAD packaging.** Offer a [WAD](https://wiibrew.org/wiki/WAD_files) containing the forwarder and channel presentation. Keep the recompiled game on external storage. Check channel ID collisions, missing or wrong media, executable updates and removal without changing saves or other channels.
- [ ] **Release checks.** Validate the package, artwork, animation and audio with synthetic fixtures. Reject malformed resources and preview in an isolated Wii Menu environment before hardware testing. A [bad banner can prevent Wii Menu startup](https://wii.hacks.guide/bricks). Require a recovery plan for hardware tests. Verify boot, selection, launch, return and removal on a real Wii before marking channel support complete.

## 6. Performance and graphics — Diagnostic measurements only

- [ ] Measure a baseline for each end-to-end supported title.
- [ ] Measure draw time, blending, framebuffer copies and readbacks on representative scenes. Compare repeated passes with candidate Wii GX implementations and check both image fidelity and frame times.
- [ ] Profile the Wii build for feasible frame pacing or graphics improvements.
- [ ] Measure each change and record compatibility effects.

The PS2 graphics chip’s quoted 48 GB/s combines framebuffer and texture traffic inside the chip. [Sony’s breakdown](https://lukasz.dk/files/PS2Optimisations.pdf#page=22) separates those paths. The [Wii memory map](https://wiibrew.org/wiki/Memory_map) distinguishes the embedded framebuffer from main memory. Dividing an internal graphics peak by a main-memory rate cannot predict the cost of a scene. The current software rasterizer also spends CPU time on individual pixels.

## 7. Converter localization — Main CLI available

- [x] Extract main CLI help, progress and status messages independently of game data.
- [x] Build and validate a provider-neutral JSON catalog, including named formatting fields.
- [x] Document optional flat JSON exchange with community translation services.
- [x] Test English fallback and new catalogs between CLI invocations. Running commands retain their current messages.
- [ ] Expand coverage to detailed errors and helper utilities. Verify a real community service round trip.
- [ ] When adding live language changes, compare [RiftWii’s translation lookup](https://github.com/KakarottoCake/Riftwii/blob/main/wii/core/i18n.cpp#L92-L100). Check placeholders, missing translations and invalid updates. Keep the last valid catalog active if a replacement fails.

## 8. Broader compatibility — Long-term goal

- [ ] Expand the shared core across varied executable and module layouts.
- [ ] Exercise the experimental resident-only build and a disc with a second executable. Confirm program switches invalidate the preceding translation.
- [ ] Confirm split-disc access across part boundaries on a Wii target and compare data with the authorized source.
- [ ] Exercise the private recording import with a matching disc and confirm execution reaches the newly compiled IOP or VU entry.
- [ ] Add optional title adapters only where formats or behavior require them.
- [ ] Track save import, RiftWii features, cheat coverage and achievements separately for each title, region, revision and tested build. Publish only reproducible results, known gaps and credits. Keep game files, generated code, save data and credentials private.

### RiftWii mod compatibility

**Target full compatibility with RiftWii’s mod features.** Start from [KakarottoCake and contributors’ RiftWii guide](https://github.com/KakarottoCake/Riftwii/blob/v2612-629/docs/GUIDE.md) and [release 2612-629](https://github.com/KakarottoCake/Riftwii/releases/tag/v2612-629). Track changes in later releases. For every documented mod feature, record the upstream version, test pack, observed behavior and result on Wii. Keep unsupported or untested features visible until resolved.

- [ ] **Launch first.** Verify that RiftWii discovers, identifies and launches the generated Wii title from supported media. Confirm its game ID and file layout select the intended packs. If the current homebrew launch format cannot expose the required features, identify the packaging or loader work needed before claiming compatibility.
- [ ] **Packs and options.** Match Riivolution XML and folder layout, custom pack directories, relative and absolute roots, game and revision filters, file and folder replacements, patch options, defaults, multiple packs, ordering and conflicts. Test SD and USB, missing files and safe rollback. Keep original files read-only.
- [ ] **Profiles and saves.** Check pack toggles, remembered choices, named Home tiles, pack artwork, shared settings, separate save locations and starting from a copy of an existing save. Switch profiles, cold boot and disable all mods. Confirm the unmodified game and original progress still load.
- [ ] **Code mods and cheats.** Account for RiftWii’s code builds, Gecko/GCT support, virtual SD images and interactions with cheats. Verify target addresses and code layout for each converted build. Changes to translated PS2 instructions require native recompilation. Report unsupported operations explicitly.
- [ ] **Verify parity.** Test the same compatible pack through RiftWii and the converter’s integration on real Wii hardware. Compare selected options, loaded assets, behavior and saves. Include large packs and low-memory conditions. Existing packs for a different Wii executable may require a per-title port. Record those gaps separately from loader feature support.

### Per-game cheat tables

- [ ] Establish a stable way to locate each supported value across code loads, new saves, imported saves and restarts. Distinguish PS2 addresses from addresses in the generated Wii build. Reject tables for another revision.
- [ ] Provide a complete, versioned table for each supported game. Inventory known cheats by release with names, effects, allowed values, dependencies, conflicts, reversibility, save risks, original authors and source permissions. Mark missing or unverified entries explicitly.
- [ ] Keep cheats off by default. Verify each entry alone and in compatible combinations on a separate save. Test toggling, restoring values, relaunch and interaction with RiftWii profiles. Never claim a table is complete until the documented inventory is tested.

### RetroAchievements

- [ ] After repeatable gameplay and reliable saves, use [Wheels56 and contributors’ RA-WiiFi](https://github.com/Wheels56/RA-WiiFi) as a Wii integration reference. Credit [odelot’s wii-ra-adapter](https://github.com/odelot/wii-ra-adapter) and the [RetroAchievements team’s rcheevos](https://github.com/RetroAchievements/rcheevos). RA-WiiFi currently describes a softcore-only prototype. Confirm the accepted game identity, achievement set, client and submission rules with RetroAchievements for converted titles.
- [ ] Map the original game state needed by each achievement to the translated runtime. First test offline with synthetic one-frame events, repeated events, reloads and disconnects. Compare [RA-WiiFi’s timing limitations](https://github.com/Wheels56/RA-WiiFi#known-issues). Check that reconnecting cannot duplicate awards or interrupt play.
- [ ] Verify an eligible unlock end to end on Wii before listing a title as supported. Keep submissions off for cheats, unverified mods and unapproved sessions. Check imported progress against service rules. Keep offline gameplay and saves independent of sign-in. Track hardcore support separately and require explicit service approval.

## Current blockers

See [the first menu transition](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility#first-menu-transition) and [next actions](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Developer-Handoff#resume-here). The native diagnostic responded to scheduled buttons. A gameplay loop and physical controls remain unverified.

## Comparative research

### Optional REA research and contributions

- [x] Review [Reverse Engineer Anything](https://github.com/morluto/rea) for local PS2 and Wii analysis. Keep the converter independent of REA.
- [ ] Recheck [PS2 Emotion Engine support](https://github.com/morluto/rea/issues/6746) and [the proposed Ghidra profile](https://github.com/morluto/rea/pull/5240). Verify the R5900 processor selection, ELF flags and delay slots on synthetic inputs before relying on the results.
- [ ] Check [Windows Ghidra support](https://github.com/morluto/rea/blob/main/docs/providers/windows-ghidra-p0.md) and [Wii DOL import limits](https://github.com/morluto/rea/blob/main/docs/ghidra-dol.md) again when those features change. Test resident MEM1 code separately from dynamically loaded MEM2 banks. A DOL alone lacks those bank contents.
- [ ] After the first recognizable picture, check existing tests and coordinate with maintainers on an uncovered case. Favor small synthetic R5900 or Wii address-range fixtures with explicit expected results. Keep game binaries, symbols, captures and generated code private.

### Paired releases

A future paired study can compare asset inventories, equivalent scenes and controller behavior in authorized releases on both platforms. Keep the source copies and extracts external. A commercial port does not establish a general mapping between PS2 and Wii instructions.
