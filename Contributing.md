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

Run `python -m tools.check --cxx g++` to run the same synthetic checks as GitHub Actions. Substitute `clang++` for GCC if needed. The command runs the Python suite, builds and executes the standalone C++20 tests with assertions enabled, and checks an English catalog round trip. It prints a short summary on success and the failed command's output on error. No Wii SDK or game files are needed. Keep all private tests and their outputs off GitHub.

Run `python -m unittest discover -s tests -v` from the repository root with Python 3.10 or newer. These tests use synthetic data. You can work on the parser, placement logic, probe validation or interface translations without supplying a game. See [the build handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build) for native diagnostics.

For a Wii-side report, include the toolchain versions, the step that failed, the last diagnostic counters and a minimal reproduction. Keep raw logs, traces, memory snapshots, media, generated code, exact disc data and personal paths on your own computer. Review attachments before posting.

Keep changes narrow and document the relevant commands and results. Synthetic fixtures should be used where practical for instruction and file-format behavior. If a check depends on proprietary input, describe the fixture structure and expected result without committing that input or its extracted contents.

By submitting a contribution, you agree that your original project changes may be distributed under the MIT License in the repository. Existing third-party material remains under its own license.

## Synthetic verification

`python -m tools.check --cxx clang++` runs all public checks and prints a short summary. Use `g++` to match the [GitHub Actions workflow](https://github.com/Haisom/PS2-to-Wii-Recomp/blob/main/.github/workflows/synthetic.yml). Set the temporary directory outside the checkout. The hosted job has no game inputs and cannot verify a native title run.

Run synthetic checks with `python -m unittest discover -s tests -v`. Compile `tests/overlay_profile.cpp` with a C++20 host compiler and `-I wii-runner/include` to a private scratch directory. Its six references should yield four reads and pair counts of 1, 2 and 2. No disc is needed.

Compile and run `tests/overlay_lookup.cpp` the same way with assertions enabled. It checks duplicate entries, colliding indices, missing units and reuse of a unit number in another module.

Use the same command with `tests/activity.cpp` to check partial reads, zero-length requests and cumulative byte counts beyond 4 GiB.

`tests/trace_history.cpp` exercises chronological order, checkpoint retention, line length and repeated wraparound with a small ring.

Compile `tests/controls.cpp` with `-I wii-input/include`. Its synthetic calibration packet matches `tests/test_input_profile.py`. The [input guide](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Wii-Controls) covers profile settings and limits. Compare runs with matching controller profile hashes.

## Maintaining this wiki

Keep public usage instructions aligned with the default branch. Label experimental results with the build and its limits. When changing a term or milestone, update the glossary, roadmap, current status and compatibility evidence together. Suggest corrections through a [documentation issue](https://github.com/Haisom/PS2-to-Wii-Recomp/issues/new) if you cannot edit these pages.
