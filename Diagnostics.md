## Reading a diagnostic trace

With `BOOT_DIAGNOSTICS=1`, the private observation file includes the following data from the retained checkpoint.

- `execution_windows` pairs a sample taken every 131,071 outer EE dispatch returns with counts of thread switches, semaphore waits, blocks, signals, wakes and polls. Each pair must have the same dispatch count. The sample identifies the next PC, module offset, return address, active thread, return reason and next scheduled event in guest cycles. A resident address uses base zero. A module that cannot be confirmed is labeled unknown. The last blocking and waking calls need not refer to the same event.
- `draw_samples` records the draw count and textured draw count since the previous source copy. It samples two consecutive copies out of 16 and changes in draw count. The last draw and active display use 8 KiB page numbers and GS pixel formats. A matching page does not establish that a draw changed visible pixels.
- `activity_samples` records cumulative successful overlay loads and bytes, disc transfer counts, received bytes, short reads and last offset every 16 guest vertical blanks. Disc counters track calls reaching the reader through the sector and byte read paths after indexing. The associated EE thread entries count switches into each ID during the interval. Each record includes the current or saved PC and any wait object. The main thread and current thread are included even if never switched in. Discarded trace lines may leave a partial list.
- Inspect `source_picture` and the private bitmap before claiming a recognizable image. A single color or a changing PC cannot establish a successful conversion. Earlier checkpoints may have rolled out of the retained trace.

Run `python -m tools.wii_probe compare-loads BEFORE AFTER` on two private export directories. Use the same game, boot configuration, Wii DOL and chunk membership with different linked overlay indices. The command checks trace hashes and compares only retained frames with matching dispatch counts and disc activity and no short reads. If none match, check the counters at the last shared vertical blank. Matching these counters cannot establish identical game state or a frame rate.

Diagnostics retain the first 32 activity counters as they leave the 256-event ring. This preserves early comparison points when the tests end at different times. Older counters can have no thread details because only the recent events retain thread records.

For a longer diagnostic after collecting a placement profile, pass `PS2WII_REUSE_PROFILE=0` to Make. This skips the pair counters and the large per-checkpoint profile output. Existing profiles still guide linking. The resulting trace retains cumulative load totals in `activity_samples` and marks `overlay_profile_disabled`. It cannot supply a new placement profile. The default remains `1`.

Recent thread samples include entry and return addresses, pending wakes and the count and last caller of system calls since the preceding sample. System calls from handlers can count toward the interrupted thread. `sleep_events` keeps the latest attempt for each sampled target and operation, with its original frame, guest cycle, caller, return address, handler address when present, outcome and pending wake count. The same event can appear in multiple snapshots. A blocked sleep records the provisional return value before rescheduling. Use the action and thread state to determine whether the thread resumed.

Every 16 guest vertical blanks, `semaphores` lists valid semaphore IDs with activity or queued waiters, including the last callers of WaitSema and SignalSema. The per-ID counters cover the interval and can span ID reuse. The thread list also includes workers which never became runnable. Every 32 vertical blanks, `services` includes private IOP thread and SIF reports. A rolling trace may contain only part of a report.

### Graphics completion and private pictures

To reproduce the run 40 capture, use the strict 4 KiB layout with 606 separate native blocks, 209 banks and reuse collection disabled. Stage with `--picture-interval 18 --ee-frames 304`. Allow the diagnostic to reach at least 311 copies. In the export inspect the prompt and its selection marker visually. The observed 1,050-second time limit is specific to one machine and workload. Keep the captures private.

The `finish_samples` entries record cumulative GS FINISH register writes at the given framebuffer copy. They are independent of the game's interrupt callback and any visible change. Use a private snapshot to check the callback's state when investigating a wait.

The default capture is the first source image with any RGB variation. Even a few pixels qualify. To inspect a fade, add `--picture-interval 6` to `wii_probe stage`. The runner preserves `first.bmp` and saves up to 16 more nonuniform pictures separated by at least six framebuffer copies. The interval can range from 1 to 255. In the private export, the number in `frNNNNNN.bmp` is the copy number. Inspect `followup_pictures` for dimensions and digests. Review the images visually before claiming a recognizable screen. Keep every capture outside Git.

### Private EE snapshots

To compare work queues before and after a transition, append `--ee-frames 176 192 208 272` to the `wii_probe stage` command. Choose up to four distinct positive guest vertical blanks divisible by 16 and below one million. Run the generated Wii executable, close Dolphin and use `inspect --summary --output` as usual. Snapshots are disabled by default. Allow 33 MiB each, plus free space for the other recordings. Writing to the test card can alter host timing. Avoid using these runs as performance benchmarks.

The export contains a private `eeNNNNNN.bin` per completed request. Check `ee_snapshots`, `missing_snapshots` and `snapshot_errors` in `observations.json`. Each complete file begins with `EES1`, followed by the frame, thread count and memory length as big-endian 32-bit words. Each thread has 40 big-endian words giving ID, entry, PC, status, wait type, wait object, entry module base, return module base and the low 32 bits of the 32 general registers. The 32 MiB EE memory section begins at `ram_offset` and uses guest byte order. Verify the recorded SHA-256 before reading it. These files may contain game code, assets and saves. Keep them outside Git. They are insufficient to restore execution.

For a private, symbol-bearing XFF2 module from the same build, use the optional offline helper. Supply the target thread and the exact name of a suspected direct call from your local analysis. Omit `--vblank` to use the last retained sample.

```text
python -m tools.xff_trace <observations.json> <module.xff> --thread <id> --callee <symbol> --vblank <sample>
```

The helper matches a named JAL relocation eight bytes before the return address and requires a different thread entry to land on a named function at the same candidate base. It shows every match. The preceding 128 bytes of static calls may include unrelated code. Check the observed module base and actual control flow before changing behavior. Indirect calls, stripped symbols and an incomplete thread list can leave no match. Keep all output private.

When the requested vertical blank has a snapshot, the helper uses the saved registers even if detailed thread activity has expired from the trace. The fields `entry_base_matches` and `ra_base_matches` compare the hypothesis with the dispatcher’s observed module bases. A zero base means resident code or an unresolved address and produces a null result. Neither confirms the match.

REA remains optional. Its [Windows Ghidra integration](https://github.com/morluto/rea/blob/main/docs/providers/windows-ghidra-p0.md) excludes ELF and DOL imports. Its [DOL analysis](https://github.com/morluto/rea/blob/main/docs/ghidra-dol.md) on supported hosts covers the resident MEM1 image and excludes the separate MEM2 code banks. Recheck the [proposed R5900 profile](https://github.com/morluto/rea/pull/5240) before trying it on an EE executable. The converter does not depend on REA.

The loader resolves each unit's module-local block number to a validated table slot during initialization. Its lookup cache stores immutable unit metadata. It always checks bank residency before calling native code. When choosing unequal banks, the planner also tries ordering conflicts by the estimated cost of reloading both blocks per byte of reserved memory. This alternative must reduce the conflict count without increasing the size-weighted penalty. Both scores are estimates. Compare real reads at matched guest checkpoints before claiming a performance change.

[Additional diagnostic options in development](https://github.com/Haisom/PS2-to-Wii-Recomp/wiki/Experimental-Diagnostics)
