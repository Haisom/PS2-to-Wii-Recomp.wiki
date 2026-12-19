**Suspect a security issue?** Follow the [security policy](https://github.com/Haisom/PS2-to-Wii-Recomp/security/policy) and [report it privately](https://github.com/Haisom/PS2-to-Wii-Recomp/security/advisories/new). Keep sensitive details out of public issues and pull requests.

Contributions to the converter software are welcome. Start with a focused issue or pull request describing the code path, format, or Wii service being changed and the evidence used to check it.

The project is **vibe coded**. We welcome fully human-written code, AI-assisted work and a mix of both. Using AI is optional. Whichever tools you use, explain the change, review the code you submit and say which checks you ran and what remains unverified.

The [glossary](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Glossary) explains our terminology. When introducing a term in public documentation, add a short definition using the spelling people will see in the tool or report.

## Project rules

- Keep the shared converter reusable. Put confirmed title-specific behavior in explicit adapters or profiles.
- The final game execution path must use translated Wii PowerPC code. Do not add a PS2 interpreter or emulator as a conversion fallback.
- Do not commit game images, BIOS, NAND, extracted game data, generated game-specific C++ or binaries, save files, screenshots, or logs containing proprietary data.
- Keep user-provided inputs and conversion outputs outside the repository.
- Preserve third-party notices and identify new dependencies and their licenses.
- Distinguish static translation, successful compilation, Wii-target boot, and playable conversion. Report exactly what was checked.
- Do not claim graphics or frame-rate improvements without measurements.
- Converter interface text must be localizable. Do not place translations or game-provided text in conversion inputs or generated game data.

## Changes and checks

For pull requests, run the [synthetic checks](#synthetic-verification) that cover your change. Report what passed and what you could not verify. See [the build handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build) for native diagnostics.

For a Wii-side report, include the toolchain versions, the step that failed, the last diagnostic counters and a minimal reproduction. Keep raw logs, traces, memory snapshots, media, generated code, exact disc data and personal paths on your own computer. Review attachments before posting.

Keep changes narrow and document the relevant commands and results. Synthetic fixtures should be used where practical for instruction and file-format behavior. If a check depends on proprietary input, describe the fixture structure and expected result without committing that input or its extracted contents.

By submitting a contribution, you agree that your original project changes may be distributed under the MIT License in the repository. Existing third-party material remains under its own license.

## Synthetic verification

[PS2-to-Wii verification](https://github.com/Haisom/PS2-to-Wii-Recomp/actions/workflows/synthetic.yml) runs two independent checks on pull requests and pushes to main. Both must pass before merging. Open the failed job to see the test name and error output.

Run these commands from the repository root on current main. Use Python 3.10 or newer and a temporary directory outside the checkout. Use a C++20 compiler and standard library with `std::format` support, such as GCC 13 on Ubuntu 24.04. For the Python cases alone, run `python -m unittest discover -s tests -v`. Both use synthetic data and work without a disc or Wii SDK.

| Required check | What it verifies | Run locally |
| --- | --- | --- |
| **Disc intake and converter pipeline** | The CLI chooses the PS2 boot file, validates the load plan and extracts an unchanged executable. Invalid inputs leave no workspace. The [EE test](https://github.com/Haisom/PS2-to-Wii-Recomp/pull/12) builds the main PS2 processor translator, recompiles a synthetic boot executable and runs both branch paths, checking 64-bit arithmetic, delay slots and returns. Other cases cover module placement, controller profiles and translation catalogs. | `python -m tools.check --suite converter --cxx g++` |
| **Compiled IOP code and Wii runtime (host)** | The host runs C++ generated for the PS2 input/output processor and checks both branch paths, delay slots and return. The job also checks runtime helpers and sends synthetic transfers through the VIF decoder on big-endian PowerPC Linux. | `python -m tools.check --suite runtime --cxx g++` followed by `bash tests/check_powerpc.sh` on Ubuntu |

Run both host suites once with `python -m tools.check --cxx g++`. Substitute `clang++` if needed. The combined host command also works on the first source preview. Individual suite selection arrived in [PR #11](https://github.com/Haisom/PS2-to-Wii-Recomp/pull/11).

### PowerPC byte-order check

GitHub runs the [PowerPC check](https://github.com/Haisom/PS2-to-Wii-Recomp/pull/17) automatically. Local reproduction on Ubuntu 24.04 uses the packages `g++-powerpc-linux-gnu` and `qemu-user`. Run `bash tests/check_powerpc.sh` from the repository root. The [fixture](https://github.com/Haisom/PS2-to-Wii-Recomp/blob/main/tests/fixtures/dma_vif.cpp) extends [Haisom's DMA example](https://github.com/Haisom/PS2-to-Wii-Recomp/pull/3) and links the production VIF decoder from [Samir Nuri and contributors](https://github.com/exoteric33/ps2-native-recomp).

When diagnosing failures, preserve the original PS2 bytes across transfers. Decode scalar fields once, at the point of use. The test checks signed and unsigned packed values, split commands, vector uploads and the bytes reaching the graphics interface. QEMU runs the synthetic PowerPC Linux program. The Wii executable has no dependency on QEMU. This test does not execute an entire DMA chain or the Wii graphics hardware.

### Investigating a failure

- For a Python failure, use the name printed in the log to isolate the case. For example, run `python -m unittest discover -s tests -p test_disc_intake.py -v` for disc intake.
- For the converter, the last EE step distinguishes building and translating from compiling and running the generated code. For a runtime failure, look for the last `Compile and run` line. The runtime command generates the IOP source, links the test and enables assertions. The [EE harness](https://github.com/Haisom/PS2-to-Wii-Recomp/blob/main/tests/fixtures/ee_execution.cpp) and [IOP harness](https://github.com/Haisom/PS2-to-Wii-Recomp/blob/main/tests/iop_execution.cpp) use runtime declarations from Samir Nuri and the [ps2-native-recomp contributors](https://github.com/exoteric33/ps2-native-recomp).
- For profile mismatches, compare the synthetic calibration packets in `tests/controls.cpp` and `tests/test_input_profile.py`. The [input guide](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Wii-Controls) covers profile settings and limits.

Passing these checks establishes behavior on the development computer. Build orchestration cases use stand-ins for the Wii toolchain. Native Wii execution, gameplay, physical controls and performance each need separate evidence.

## Maintaining this wiki

Keep public usage instructions aligned with the default branch. Label experimental results with the build and its limits. When changing a term or milestone, update the glossary, roadmap, current status and compatibility evidence together. Suggest corrections through a [documentation issue](https://github.com/Haisom/PS2-to-Wii-Recomp/issues/new) if you cannot edit these pages.
