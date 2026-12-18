Start with the public [source](https://github.com/Haisom/PS2-to-Wii-Recomp). To work without a game, run `python -m tools.check --cxx g++` from the checkout with Python 3.10 or newer and a C++20 compiler. The [contribution guide](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Contributing) explains these checks.

## Build and use

The command-line frontend requires Python 3.10 or later. The host recompiler requires a C++20 compiler and CMake. Wii PowerPC objects require devkitPPC and libogc.

### Building a native diagnostic on Windows

Build the host recompiler as described in the [handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build#reproduce-a-diagnostic-build). Use a new private output path without spaces, outside any Git checkout. The input ISO can have spaces.

~~~powershell
python ps2wii.py build-diagnostic "D:\authorized-input\disc.iso" --recompiler D:\work\host\eerecomp.exe --devkitpro C:\devkitPro --output D:\work\diagnostic --jobs 4
~~~

The command extracts the boot ELF and candidate modules, translates EE and IOP code, compiles PowerPC objects, plans code banks and invokes the strict Wii build. Check `build-state.json` and the individual step logs. Use `--runtime-bin` if the host recompiler needs a DLL directory. This path currently requires discoverable IRX modules. It cannot automatically supply proprietary loaders, missing VU programs or unsupported services.

If the command succeeds, use the output's `wii-build` subfolder with the probe below. The command never launches Dolphin, publishes anything or marks a title playable.

Both `build-diagnostic` and `translate-game` accept `--ee-unit-kib 4`, `8` or `16`. The default remains 16 KiB of PS2 address space per translated unit. Smaller units are experimental. They can reduce the amount of unused code loaded alongside frequently called functions, but add calls across unit boundaries. Rebuild the host recompiler before using the smaller sizes. Use a new output directory and collect new placement profiles after changing the unit size. The separate `--units-per-chunk` setting groups compiled units into loadable blocks.

### Individual conversion stages

```powershell
python .\ps2wii.py inspect "D:\authorized-input\disc.iso"
python .\ps2wii.py extract-candidates "D:\authorized-input\disc.iso" --output "D:\work\runtime-inputs"
python .\tools\ioprecomp\inspect_irx.py "D:\work\runtime-inputs"
```

For supported IRX modules, link the candidates together and generate native IOP source from the linked image. The linker records relocated entry points and code pointers in the same folder. Pass the **folder** to preserve those roots and module placements.

~~~powershell
python .\tools\ioprecomp\link_irx.py "D:\work\runtime-inputs\runtime-candidates" --output "D:\work\linked"
python .\tools\ioprecomp\ioprecomp.py --strict-aot "D:\work\linked" "D:\work\iop-generated"
~~~

See [the native build guide](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build) for the additional inputs required to link a diagnostic DOL. [COMPATIBILITY.md](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Compatibility) records the scope of each test. All outputs belong outside the source checkout.

### Testing a generated Wii diagnostic

Use an empty **new path** for a disposable 4 GiB card. The ISO and native package must fit together. This tool never accepts a physical SD device as the destination. Keep the private workspace on a volume with space for the card and logs. Use the same authorized source for the build and ISO.

~~~powershell
python -m tools.wii_probe init D:\work\probe D:\authorized-input\disc.iso
python -m tools.wii_probe stage D:\work\probe D:\work\wii-build
python -m tools.wii_probe run D:\work\probe D:\work\wii-build --dolphin D:\Dolphin\Dolphin.exe --seconds 90
python -m tools.wii_probe inspect D:\work\probe --summary --output D:\work\run-01
~~~

Initialize once. Each **stage resets the scratch filesystem and discards previous traces and recordings**. Export them first to a new private folder. Staging checks overlay sizes and CRCs, reads back each new file by SHA-256, and reuses the verified disc extent. Add `--verify-disc` to recheck it. The optional run command opens only the generated Wii DOL with a temporary profile, disables folder sync and stop prompts, and closes its own process at the time limit. A timeout or a runner boot marker alone cannot establish a successful conversion.

Use `python -m tools.wii_probe compare-loads D:\work\run-01 D:\work\run-02` to compare two different bank placements for the same diagnostic executable. It reports cumulative code loads and bytes at matching guest checkpoints. See [the handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Diagnostics#reading-a-diagnostic-trace) for the comparison requirements.

Add `--input-profile PATH` to the stage command to select [per-title Wii controls](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Wii-Controls#per-title-controls). Profile selection, sensor observations and verified gameplay are separate checks.

The report separates a display request from a successful copy to the Wii framebuffer. A single-color image still counts as a copy. Diagnostic builds attempt to save the first source image with different RGB values as `first.bmp`. Add `--picture-interval 18` to the stage command to [capture later pictures](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Diagnostics#graphics-completion-and-private-pictures). Check them visually before drawing conclusions about rendering. Keep images, execution traces, recordings and build outputs private. See the [build handoff](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Native-Build) for using a matching report to guide code placement.

Only use software and files you are authorized to examine. This repository contains no game images, BIOS, NAND, extracted game data, or generated game-specific binaries. Keep those files and all conversion outputs outside the repository.
