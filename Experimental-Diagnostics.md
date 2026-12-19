**Development builds only.** These notes describe work beyond the initial public build. Check the help output of your checkout before using these options. See [Getting started](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Getting-Started) for commands on the public branch.

## Additional build options

Two experimental paths extend the original build. If the EE translator emits only resident units, the linker includes them directly and skips the overlay planner. They must fit in Wii memory. If there are no separate IRX files or IOP captures, the runner starts with an empty IOP table. The first missing instruction stops execution. Games that need proprietary loaders or unsupported services still require additional work.

When `--modules` points to the `runtime-candidates` folder produced by `extract-candidates`, `translate-game` also uses its sibling `candidates.json` to recover the original names of secondary disc ELFs. Eligible EE executables go to eerecomp's `--programs` input for native translation. See `disc_programs` and `excluded_program_candidates` in `translation.json`. Distinct programs that normalize to the same runtime name require an adapter. Support for switching executables through `LoadExecPS2` is experimental.

For a later build, add `--recordings D:\work\run-01` for each matching private export from `wii_probe inspect --output`. Include earlier exports if their code is still needed. The importer checks the disc and recording hashes, merges duplicate files and rejects conflicting captures. It uses IOP snapshots alongside any linked modules. For VU recordings also pass `--vurecomp D:\work\host\vu\vurecomp.exe` built from [tools/vurecomp](https://github.com/Haisom/PS2-to-Wii-Recomp/tree/main/tools/vurecomp). Use a fresh output directory. Older exports without a recording inventory require a new extraction from the preserved probe card or the [individual steps](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build).

The experimental large-disc layout exposes an ISO of 4 GiB or more as consecutive 1 GiB files starting at `game.000`, with a shorter final file when needed. The Wii reads the logical length from `game.p2s`. All files live inside the disposable card. Existing 4 GiB cards retain their original disc offset. Large-card operation still needs a Wii-target run.

## Profiling after startup

Diagnostic builds with profiling enabled count completed block reads and references that switch blocks. A return to the caller counts as a reference. For the first 384 distinct blocks in the recording window, each reuse adds one to the weight of each distinct intervening block. Earlier builds tracked 64, 128 or 256. The trace flags truncation if more blocks are seen. A truncated profile supplies only partial evidence. These weights reveal potential conflicts even on hits. The planner also uses sampled evictions for profiles that start at boot. Weights do not predict the exact number of loads. These counters are sampled while the game thread runs.

The compact trace starts with `overlay_rows N` followed by N records. Each `overlay_row` lists one block ID, then a 32-bit count for each preceding row in order. The host checks row lengths, IDs and count ranges before expanding nonzero weights into `overlay_reuse_pairs`. Older `overlay_pair` traces remain readable. Do not combine the two formats within a checkpoint. Builds with `PS2WII_REUSE_PROFILE=0` omit the matrix.

When startup consumes most of the profiling slots, build with `PS2WII_REUSE_PROFILE=1` and stage with `--reuse-from 224` to start collecting pairs at guest vertical blank 224. Choose the start from the activity trace for the phase under study. Code still loads and executes normally before the start. The optional request takes a number from 1 through 999999. Omit it to profile from boot.

Check `overlay_profile_from`, `overlay_profile_truncated`, `reuse_error` and the number of collected pairs. The delayed profile counts references and reads from its start. The activity samples still cover the entire run. When linking with a delayed profile the planner ignores sparse load and eviction samples because they may precede the requested start. Supply the earlier startup profile as well to preserve evidence from both phases. Require matching unit membership, then compare two placements with the same diagnostic settings.

### Refining an existing placement

Use the same baseline `--profile` arguments and add a separate `--refine-profile` for each later observation when calling `build-overlays`. The Makefile equivalents are `PS2WII_OVERLAY_PROFILES` and `PS2WII_REFINE_PROFILES`. This option needs prior linked sizes and measured pairs in each profile. All inputs must use the same unit grouping.

The planner keeps the baseline bank widths and offsets. It can move a block or swap two blocks that fit. It rejects any change that raises either the conflict count or the size-weighted cost for any supplied window. Review `refinement_windows` in the build report. A lower score needs a Wii-target check before it counts as fewer reads.

- Run `python -m tools.wii_probe compare-loads BEFORE AFTER` on two private exports. Keep the boot inputs, executable and unit grouping fixed. The command checks each shared checkpoint for matching dispatch and disc activity. Inspect mismatches before attributing later differences to placement.
- Run `python -m tools.wii_probe compare-pictures BEFORE AFTER` to compare source pictures across builds. It checks bitmap hashes and compares the first picture separately from the numbered copies. Review changed, missing or additional files, pad transitions and stops. Matching samples cannot establish that every frame or the final video output is correct.
- Timed builds append cumulative millisecond counters to activity records. Elapsed time starts when the overlay runtime is ready. File time includes opening, checking length, invalidating overlapping banks, reading and closing. Preparation time includes CRC verification, zero fill and cache maintenance. The counters measure time on the Wii target, including any interruptions. Older traces have no timing fields.

### Grouping callers and organizing files

On development builds, use `build-overlays --coalesce-reuses N` with measured profiles from a single-unit plan. The Makefile setting is `PS2WII_COALESCE_REUSES`. Only same-module units with direct calls and sufficient observed reuse qualify. The group requires an exclusive bank. Other occupants must fit elsewhere without raising either recorded cost in any window. The link still verifies all final sizes. The report lists the groups it actually created.

Grouping changes the index and invalidates the old profile for future placement of those combined blocks. Record new profiles before refining the grouped package. Use `compare-pictures BEFORE AFTER --regrouped` only when checking the same executable, inputs and unit inventory. This mode requires recent exports with the inventory fingerprint. Keep `compare-loads` limited to identical grouping.

The `--compact-paths` option on `build-diagnostic` or `build-overlays` puts up to 32 short filenames in each folder. The Makefile setting is `PS2WII_COMPACT_PATHS=1`. The full checksum stays in the index. Stage with a matching probe tool. To isolate the effect of a directory change, compare the DOL and every code file, then check that only path fields differ in the index.

### Checking a menu with diagnostic inputs

First capture the screen without any test inputs. Confirm its timing and available actions. Use a disposable card with no personal saves. To reproduce a press, add one or more `--press VBLANK BUTTON DURATION` options to `wii_probe stage`. A synthetic example is `--press 258 down 3 --press 262 cross 1`. The first pulse is active at guest vertical blanks 258 through 260. Vertical blank 261 leaves the synthetic buttons released. Copy numbers can lag these counters.

The host accepts up to eight ordered pulses starting at 1 through 999999, lasting 1 through 60 vertical blanks each. Leave at least one released vertical blank between pulses. The [button names](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Wii-Controls#per-title-controls) refer to normalized inputs before the selected profile remaps them. The strict diagnostic checks the boot argument in the private `BUTTONS.BIN` request. Restage without `--press` to remove it.

The game thread publishes the latest hardware sample after IOP reset, then consumes queued changes at each guest vertical blank. It adds scheduled presses before applying the profile. A disconnected controller still yields a neutral, disconnected pad. Avoid other input during the test. Examine `button_pulses` for scheduled transitions, the selected `primary_source`, connection state and mapped mask. Older reports may lack a source. A guest that polls infrequently can miss a short press. Check `pad_polls` and the pictures around each event. Only a separate hardware test can verify a physical controller.

The [libogc 3.2.1 input library](https://github.com/devkitPro/libogc/blob/v3.2.1/wiiuse/wpad.c#L82) defaults to 300 seconds of inactivity. A staged button request extends this to 1,800 seconds for that diagnostic process. Synthetic presses happen after the library polls input, so they do not reset its idle timer. The longer timeout can keep real accessories awake and use more battery. Runs without scheduled presses leave the default intact.

Check `remote_probes` for channel zero’s initial status and changes, measured in guest vertical blanks and elapsed Wii milliseconds. Status zero means connected. A negative number is a WPAD error. The override is zero if the diagnostic did not request a custom timeout. A Remote can have connected earlier and still be absent when a pulse occurs.

For a staged test in Dolphin, add `--remote-source emulated` to `wii_probe run`. The temporary profile configures Wii Remote 1 without the first-run keyboard and mouse bindings. Use `--remote-source none` with the same staged inputs in a separate run to measure the absent-Remote case. Use the default Wii input settings or a profile with `"primary": "remote"` for both runs so port one stays assigned to the Remote. Export each run before restaging. Check the reported connection state even when the emulated Remote was configured. See [Dolphin’s Wii Remote source settings](https://github.com/dolphin-emu/dolphin/blob/master/Source/Core/Core/Config/WiimoteSettings.cpp) and [input configuration loader](https://github.com/dolphin-emu/dolphin/blob/master/Source/Core/InputCommon/InputConfig.cpp).

In a scheduled test, `pad_polls` records the first port-one SIO2 controller poll (command `0x42`, with room for both button bytes) and subsequent changes in either the result or the request observed at polling time. A `null` mask records a no-device response. Zero records a connected pad with all buttons released. Nonzero masks use pressed bits, matching the bridge before the wire protocol inverts them. Check for a neutral response between presses and use the captures to determine whether the game acted on the input. A report can retain the last 32 connection and poll events combined.

### Audio diagnostics

The current audio queue holds eight blocks of 256 stereo sample frames. The producer flushes whole blocks before the Wii audio transfer can use them. Playback waits for two complete blocks after startup or starvation. The host test exercises channel order, partial writes, overflow and safe reuse while a block is being played.

In a runner with audio diagnostics, `audio_dma` reports cumulative sample frames mixed, nonzero, dropped when full, submitted for output and replaced with silence after starvation (`gaps`). The separate `callbacks` field counts requests for a new block. Older builds have no observation. Counters can change across the time it takes to read them. Submission does not verify audible sound, timing or fidelity.
