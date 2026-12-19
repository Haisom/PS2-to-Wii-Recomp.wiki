Use [the developer handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Developer-Handoff) for the current blocker and [the compatibility report](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility) for tested results. [The roadmap](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Roadmap) tracks the remaining work. Native code execution has been observed in both resident code and a loaded overlay. A playable title remains unverified.

Contributors can work on the [experimental converter](https://github.com/Haisom/PS2-to-Wii-Recomp) at any development stage. Keep game data and all generated code, binaries, cards and traces outside Git. Share reproducible methods and measured results only.

## Reproduce a diagnostic build

Use the repository root and a fresh private directory for all outputs. The commands below assume a working host C++20 compiler and CMake, Python 3.10+, devkitPPC and libogc. Set DEVKITPRO, DEVKITPPC and PATH for the chosen installation. Use forward slashes and paths without spaces for Make variables. This example uses a single-configuration CMake generator. Adapt the host executable location for other generators.

For a fresh Windows build, the [combined command](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Getting-Started#building-a-native-diagnostic-on-windows) automates the stages below after building eerecomp. To run them individually, first follow the intake and IRX steps in [Getting started](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Getting-Started#individual-conversion-stages), then generate the resident EE units and overlay plan from the matching disc.

~~~powershell
$work = 'D:/work'
$rt = './third_party/ps2-native-recomp/runtime'
cmake -S tools/eerecomp -B "$work/host" -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build "$work/host"
python ps2wii.py scaffold D:/authorized-input/disc.iso --output "$work/title"
python ps2wii.py translate-game "$work/title/assets/game.elf" --recompiler "$work/host/eerecomp.exe" --modules "$work/runtime-inputs/runtime-candidates" --output "$work/ee"
python ps2wii.py compile-ppc "$work/ee/generated" --runtime-include "$rt/include" --compiler "$env:DEVKITPPC/bin/powerpc-eabi-g++.exe" --optimization Os --jobs 4 --output "$work/ee-objects"
python ps2wii.py plan-overlays "$work/ee/generated" "$work/ee-objects" --slot-bytes 2097152 --output "$work/plan"
$env:PS2WII_GENERATED = "$work/ee/generated"
$env:PS2WII_GAME_OBJECTS = "$work/ee-objects"
$env:PS2WII_OVERLAY_PLAN = "$work/plan"
$env:PS2WII_IOP_GENERATED = "$work/iop-generated"
$env:PS2WII_BUILD_ROOT = "$work/wii-build"
$env:CXX = 'powerpc-eabi-g++'
& "$env:DEVKITPRO/msys2/usr/bin/make.exe" -j4 -f wii-runner/Makefile STRICT_AOT=1 CODE_OVERLAYS=1 BOOT_DIAGNOSTICS=1
~~~

Check each exit code. The combined command has completed a fresh build from the ISO in this workspace. A separate clean checkout still needs verification. Changing a shared header or compiler configuration may require regenerating inputs. Never combine objects or traces from different source revisions without checking provenance. The experimental `--units-per-chunk 1` option can be passed to `build-diagnostic` or `plan-overlays` to put each generated unit in a separate code block. It changes the plan and requires new profiles.

Run the [isolated probe](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Getting-Started#testing-a-generated-wii-diagnostic) and export a new report before restaging. Missing IOP paths may be supplied as additional PS2WIOP1 inputs after the linker directory and before a fresh output path. Keep the linked folder in the list for module placement. A new code variant requires a new native build. If a VU program is encountered, generate its strict native table and set PS2WII_VU_GENERATED. Never skip an unsupported path to force progress.

The 2 MiB planning limit is an experiment for this input. The default plan uses eight equal banks inside the existing 17 MiB reservation. When earlier traces show unresolved conflicts, the planner tries unequal sizes and keeps the lower conflict score. Each unequal bank accommodates its largest assigned block plus 32 KiB of estimated linker overhead, rounded up to 4 KiB. Actual linked extents including BSS must fit. See `bank_sizes` in the package's build-report.json for the selected layout. A single unit larger than the planning limit requires a larger limit and a new plan. The earlier single-bank plan used 16777216. Compare otherwise matching builds before making a performance claim.

The version 2 index appends a big-endian 32-bit bank offset to each 176-byte chunk record. Entry offsets stay relative to the start of their own block. The loader still reads version 1 as a single bank at offset zero. It invalidates overlapping blocks before writing, checks the CRC and synchronizes the caches before dispatch. It restores a suspended caller before returning, even if an earlier nested call evicted that code.

For repeatable placement experiments, run the first build without profiles. Save each probe with `inspect --summary --output` and a fresh output directory. To use sampling data from prior runs of the same title and plan, set the variable below before repeating the Make command and staging the resulting package.

~~~powershell
$env:PS2WII_OVERLAY_PROFILES = "$work/run-01/observations.json $work/run-02/observations.json"
~~~

Use one or more space-separated paths without embedded spaces. Remove the variable for a fresh unprofiled build. The layout check matches ordered chunk membership. It cannot establish that two discs have identical content. Use the recorded disc and boot hashes for that check. Load indices are sampled and the retained trace is a ring, so a missing marker is inconclusive. Compare the staged index hashes as well as the DOL hashes because a relink can change bank placement without modifying the DOL.

For private VU captures, build tools/vurecomp with CMake. Run the resulting vurecomp executable with the exported vu1-recordings folder or a dash, a new output folder, optional --vu0-dir followed by the vu0-recordings folder, and --strict-aot. Supply the output folder to Make, never the raw recording folder. Code generation alone is insufficient to verify execution.

Use a runner built with [PR #10](https://github.com/Haisom/PS2-to-Wii-Recomp/pull/10) or later. Earlier builds rejected the literal `.bin` suffix on valid recording names. Check for `vu0_recording_saved` or `vu1_recording_saved` and verify the exported file before compiling it. The normal diagnostic waits after a stop. Press HOME on hardware or allow the isolated host test to reach its time limit. The recording format comes from [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp) by Samir Nuri, exoteric33 and contributors.

Diagnostic builds also report completed block reads and references that switch blocks. A return to the caller counts as a reference. For the first 256 distinct blocks, each reuse adds one to the weight of each distinct intervening block. Earlier builds tracked 64 or 128. The trace flags truncation if more blocks are seen. These weights reveal potential conflicts even on hits. The planner combines them with sampled evictions, then tries cheaper placements. Reported weights do not predict the exact number of loads. These counters are sampled while the game thread runs.

## Reproducing profile-guided grouping

The default EE translation spans 16 KiB per unit. With a newly built host tool, pass `--ee-unit-kib 4` or `--ee-unit-kib 8` to `translate-game` to try finer splits before recompiling the objects. The command checks each resident and relocatable unit's address, source file, entry table and switch cases. It also checks directly emitted calls against the destination unit and entry. See `ee_dispatch` in `translation.json`. Indirect calls and runtime behavior still require native tests. Distinct unit widths require their own source, object, plan, profile and build directories.

Start with a single-unit plan from `plan-overlays --units-per-chunk 1`. Link, stage and run that plan using the commands above. Save the matching observations as `$work/single/observations.json`. Use the same sources and object files to make a fresh grouped plan.

~~~powershell
python ps2wii.py plan-overlays "$work/ee/generated" "$work/ee-objects" --slot-bytes 2097152 --group-profile "$work/single/observations.json" --min-reuses 10000 --output "$work/grouped"
if ($LASTEXITCODE) { throw "Grouping failed" }
$env:PS2WII_OVERLAY_PLAN = "$work/grouped"
$env:PS2WII_OVERLAY_PROFILES = "$work/grouped/placement-hint.json"
$env:PS2WII_BUILD_ROOT = "$work/grouped-build"
& "$env:DEVKITPRO/msys2/usr/bin/make.exe" -j3 -f wii-runner/Makefile STRICT_AOT=1 CODE_OVERLAYS=1 BOOT_DIAGNOSTICS=1
~~~

The placement hint projects single-unit measurements onto the new groups. Gather a new trace to measure actual behavior. `inspect` selects the latest complete checkpoint across the two alternating trace files. Keep all profiles and game-derived outputs outside Git.

To try a new placement without changing the grouping, keep the original plan and set `PS2WII_OVERLAY_PROFILES` to the matching `observations.json`. Rebuild in a separate output directory. The export includes `overlay_memory_bytes` in index order, including zero-fill space. Older profiles omit this field and use the original 32 KiB allowance per block. For matching measurements the planner also tries the larger of the estimated and observed sizes plus 1 KiB, rounded up to 256 bytes. It accepts this alternative only if it improves the conflict score without increasing the size-weighted penalty. The linker checks every new extent before publishing the index. If a new link outgrows a bank, collect a fresh profile from an unprofiled build.

[Read the resulting trace](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Diagnostics#reading-a-diagnostic-trace)
