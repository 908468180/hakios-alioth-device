# Xiaomi Redmi K40 / POCO F3 (`alioth`)

| | |
| --- | --- |
| Device | Xiaomi Redmi K40 / POCO F3 |
| SoC | Qualcomm Snapdragon 870 (SM8250-AC); `soc.dtsi` |
| State | Port in progress: GPU (A650), touch and CS35L41 drivers adapted to the kernel's drivers/board layout; not yet booted on the phone. |

Nothing in the procedure writes to the phone's storage. It is started with `fastboot boot` and runs
from RAM; a reboot brings Android back. It needs an unlocked bootloader.

## State

Say what was seen on the phone and what was not. "Compiles", "passes the host tests" and "seen working
on the phone" are three different statements: give the date and the Darwin build for the last one.

| What | Feature / boot argument | State |
| --- | --- | --- |
| Boot to the home screen | — | not yet |
| GPU (Adreno 650) | `gpu-a650` / `gpu=1` | driver ported, not verified |
| Touch (FocalTech FTS) | `touch-ft3658u` / `touch=1` | driver ported, not verified |
| Speaker (CS35L41 ×2) | `speaker-cs35l41` | driver ported, not verified |
| CPU frequency | `cpufreq-epss` / `cpufreq=1` | board data in place, not verified |
| Memory vote | `ddr-rpmh` / `ddr=1` | board data in place, not verified |
| Buttons | `buttons-pmic` / `buttons=1` | board data in place, not verified |
| Audio DSP | `adsp` / `adsp=1` | board data in place, not verified |
| Brightness | `display-scan` / `fb_scan=1` | board data in place, not verified |
| Microphone | `mic-wcd938x` / `mic=N` | board data in place, not verified |
| Temperature | `thermal { }` / `thermal=` | not yet |
| Sound, camera, Wi-Fi, haptics | | not yet |

`tools/boards.py status alioth` on the main branch lists every feature with what it still needs.

## Where the values come from

For each section of `board.dts`: the node of the Android device tree, the file of the vendor's kernel
or of Linux, or what was measured on the phone. The device tree itself is never committed.

## What a boot needs besides this package

The UEFI port for the phone, the firmware files taken from the same phone (the GPU's `a650_gmu.bin`,
`a650_sqe.fw`, `a650_zap.*`, the audio DSP's `adsp.mdt` and its parts, the CS35L41's `wmfw`/coeff/cal
bins), and anything that is not published. Say plainly whether somebody else can reproduce the boot
from this package and the main branch alone.

## Notes

- The kernel fork is `908468180/hakios-alioth` (branch `alioth`), forked from `oosexgang/hakios-xnu-kernel`.
- The CS35L41 audio path runs over the tertiary MI2S2 (GPIO 133/135/137), not the AW88261's four-pin TDM;
  `sound.c` wiring for the `umi_speaker_*` interface is not done yet.
- Two boards were probed: one on MIUI 12 (reserved-memory as in `board.dts`), one on HyperOS whose
  reserved-memory is shifted up by 0x5c00000; the GPU zap shader's address is hard-coded for the MIUI 12
  layout (see the kernel's `drivers/board/adreno.c` `ZAP_MEMORY`).
