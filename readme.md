# CoreFW remap fork for Launchpad Mini mk1

<img src="header.svg" alt="CoreFW header" width="100%">

Custom firmware for the Novation Launchpad Mini mk1 with user-defined button remapping, plus a host tool, button layouts and SWD tools.

This is a modified version of [CoreFW (launchpad-core-firmware)](https://github.com/anthonyhfm/launchpad-core-firmware) by Anthony Hofmeister and contributors. It is not an official CoreFW release. CoreFW supports many Launchpad models; this fork targets only Mini mk1. Changes are maintained by [LouDnl](https://github.com/LouDnl/launchpad-mk1_usbsid), made since November 2026, based on upstream branch `code` at commit `9fdc7bc`.

```sh
git clone https://github.com/LouDnl/launchpad-mk1_usbsid.git
```

> [!NOTE]
> This project does not redistribute official Novation firmware. CoreFW is custom firmware built through reverse engineering and independent reimplementation of the original firmware. This project is not affiliated with Novation.

## Changes in this fork

- Remap mode in firmware:
  - Buttons send a note, CC, program change or a native programmer-mode note, switch banks, or step a channel, program or CC value.
  - Up to 3 banks, stored in internal flash at `0x0800F000` and kept across firmware updates.
  - Configured over SysEx (remap protocol version 3).
  - Selected with pad 14 in setup menu (hold Session, fifth top button, about half a second). Start mode when a stored table exists.
  - Application size is capped at 48 KB to keep remap pages free.
- Mini mk1 only: code, boot animations and build targets for other models are removed, along with unused modules and dependencies. `tools/syxtool.py` keeps only legacy-format products (Mini mk1 and Launchpad S). Rust toolchain is pinned to 1.94.1.
- Host tool `launchpad-remap` in [`tools/remap/`](tools/remap/README.md).
- Button layouts in [`layouts/`](layouts/README.md).
- SWD tools in [`tools/swd/`](tools/swd/README.md).
- Corrected Mini mk1 flashing instructions.

Kept from CoreFW: Performance mode (with FastLED Apollo support), Programmer mode and DAW session control.

## Supported device

Novation Launchpad Mini mk1 (non-RGB, STM32F103C8). No other model is supported.

## Build

Requirements:

- Rust via rustup (version and target come from `rust-toolchain.toml`)
- `arm-none-eabi-objcopy` on `PATH`

```sh
cargo minimk1
```

Output: `build/core-launchpad-mini-mk1.syx`.

## Flashing

Requirements: Python 3 with `mido` and `python-rtmidi`.

```sh
python3 -m pip install mido python-rtmidi
```

On distributions that block system-wide pip installs, prefix flash command with `uv run --with mido --with python-rtmidi` instead.

Enter bootloader mode:

1. Unplug Launchpad from USB.
2. Hold Session, User 1, User 2 and Mixer (four right-most round buttons in top row).
3. While holding them, plug Launchpad back in.

Then flash:

```sh
python3 tools/flash.py --delay-ms 20 build/core-launchpad-mini-mk1.syx
```

Select a port named like "Launchpad Mini MIDI 1" (ALSA client "Launchpad Mini") from a list. Launchpad reboots into new firmware when flashing is complete.

## Host tool and layouts

`launchpad-remap` edits a button mapping in a Tk GUI or a TOML file and uploads it to a device. It can also run a mapping on a host computer through a virtual MIDI port named "Launchpad Remap". It needs Python 3.11 or newer.

![Remap GUI: toggle page](tools/remap/images/gui-switch.png)

![Remap GUI: step button page](tools/remap/images/gui-steps.png)

![Remap GUI: apps page](tools/remap/images/gui-apps.png)

```sh
uv tool install --editable tools/remap
launchpad-remap gui                                     # config editor
launchpad-remap upload -c layouts/usbsid-pico-apps.toml
```

Start GUI without installing:

```sh
uv run --project tools/remap launchpad-remap gui
```

Commands and config format: [`tools/remap/README.md`](tools/remap/README.md).

Included layouts (details in [`layouts/README.md`](layouts/README.md)):

- `launchpad-mini-mk1.toml`: general layout
- `usbsid-pico-apps.toml`: 3 pages for USBSID-Pico
- `usbsid-pico-apps-steps.toml`: same pages with step buttons

## SWD tools

[`tools/swd/`](tools/swd/README.md) holds OpenOCD scripts for use with a CMSIS-DAP probe:

- `lp_swd.sh`: read-only chip identification and flash dump
- `lp_restore.sh`: full 64 KB flash restore from your own backup, dry-run by default

> [!WARNING]
> `lp_restore.sh` is untested on hardware. A full restore overwrites its bootloader, and a failed or wrong write can leave a unit that is recoverable only over SWD. Read [`tools/swd/README.md`](tools/swd/README.md) before use.

## Credits

CoreFW, original base of this fork, is by [Anthony Hofmeister](https://github.com/anthonyhfm) and contributors.

[Kaskobi](https://www.youtube.com/@Kaskobi) - Boot Animations

[mat1jaczyyy](https://github.com/mat1jaczyyy) - The original lpp-performance-cfw for the Launchpad Pro Mk2

[zeph](https://github.com/ZephyrCodesStuff) - Low-level performance optimizations, improving code soundness and maintainability, refactoring

[Aezuro](https://github.com/Aezurolp) - Added rotation and setup button hold feature.

## License

CoreFW is licensed under the [GNU General Public License v3.0](LICENSE) (GPL-3.0-only).

Copyright (C) 2025-2026 Anthony Hofmeister and contributors.

This means that if you modify CoreFW and distribute or publish your modified
version (e.g. as a fork, a public build, or a firmware release), you must:

- release the full corresponding source code of your modified version under
  the GPL-3.0-only license as well,
- retain the original copyright notices and give credit to Anthony
  Hofmeister as the original author,
- clearly mark what you changed.
