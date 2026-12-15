# Cornerstone GPU

![Cornerstone GPU](assets/banner.png)

A GPU memory (VRAM) meter for the Omarchy status bar, with a list of the programs
using the most VRAM and a one-click Game / Godot Mode.

## Screenshots

<img src="assets/screenshots/panel.png" alt="The Cornerstone GPU panel showing AMD VRAM use, Game / Godot Mode and the top VRAM holders" width="350">

The panel on the author's desktop: VRAM use, Game / Godot mode and the biggest VRAM holders.

Taken on the author's Omarchy desktop with real data.

## What it does

- **Bar pill**: the VRAM in use as a percentage. It turns amber at 80% and red at 90%.
  Left click opens the panel. Right click toggles Game / Godot Mode.
- **Panel**: used and total VRAM, GPU temperature and load, and the programs holding
  the most VRAM. Per-program VRAM is shown for AMD and NVIDIA.
- **Game / Godot Mode**: stops the background services that use the GPU and pauses
  LAN Mouse, then starts them again when you turn it off. Only services that are
  installed and running are touched. If none are present, the mode still turns on and
  says so.

## Supported GPUs

| GPU | How the VRAM is read | Needs |
|---|---|---|
| AMD (amdgpu) | DRM sysfs (`mem_info_vram_used`) and `/proc/*/fdinfo` for each program | nothing extra |
| NVIDIA | `nvidia-smi` | the NVIDIA driver's `nvidia-smi` on the PATH |
| Unified memory (Apple Silicon with Asahi, Intel) | no VRAM figure; the pill shows "Unified memory" and the GPU name | nothing extra |

## Install

Needs an Omarchy shell with plugin support, and `python3`.

```sh
omarchy plugin add https://github.com/KushBeaverTTV/cornerstone-gpu.git --enable
```

Then check the pill appears on the bar. If it does not, see Troubleshooting.

## Configure

There is no settings page yet. Game Mode works out what to pause from what is running:

- `cornerstone-stt-qwen` and `cornerstone-stt-gpu` (user services, optional). If you
  run local speech models on the GPU, these are unloaded in Game Mode and started
  again afterwards. If you do not have them, that part is skipped.
- `lan-mouse` (user service, optional). Paused in Game Mode when it is running.

The panel's Game Mode label lists only the actions that apply to your machine.

## Troubleshooting

- **The pill says "Unified memory" and shows no VRAM.** Expected on Apple Silicon and
  Intel GPUs, which do not report a VRAM figure here.
- **An NVIDIA card shows no numbers.** Run `nvidia-smi` in a terminal. If that fails,
  the driver is not loaded and this plugin cannot read the card either.
- **Game Mode says "No local GPU STT was running".** Nothing it could pause was active.
  That is not an error.

## Tests

```sh
node tests/run.js
```

The tests cover parsing and formatting only. They do not read a real GPU.

## Where this came from

Part of the Cornerstone set of Omarchy shell plugins by Kush Beaver Productionz. The
VRAM readings come from the AMD DRM interface and `nvidia-smi`, as described above.

## Not finished

- Not tested on Intel or Apple Silicon hardware.
- Game Mode has no per-service choice yet. It acts on the services listed above.

## Licence

MIT. See [LICENSE](LICENSE).
