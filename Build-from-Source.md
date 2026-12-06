## Use the current release source

Firmware and universal installer **1.21.0** use the current personal-build feature
baseline without embedded custom wallpaper. Check out [v1.21.0](https://github.com/VALE-SOLUTIONS/SignalScout/tree/v1.21.0)
and follow its [build guide](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.21.0/docs/build.md).

| Tool | Version |
| --- | --- |
| ESP-IDF | 6.0.2 at `7101770dc6db2667b3c477cc31365dd1acd6db4e` |
| RISC-V GCC | Espressif `esp-15.2.0_20251204` |
| Rust | 1.100.0, target `riscv32imac-unknown-none-elf` |
| Device target | ESP32-C5 |

Each [firmware package](https://github.com/VALE-SOLUTIONS/SignalScout/tree/v1.21.0/firmware)
records its exact source reference, SDK configuration and binary checksums.
Use the package's own configuration when reproducing it. The current firmware
source reference is `4e7736698b999d5f7c0f8f48bd6df47bd7cf8115`.

## Source folder on main

Current `main` uses [`firmware-src/`](https://github.com/VALE-SOLUTIONS/SignalScout/tree/main/firmware-src) for the editable firmware source. [`firmware/`](https://github.com/VALE-SOLUTIONS/SignalScout/tree/main/firmware) contains prebuilt downloads. Use the [current main build guide](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/build.md) when building the latest checkout. The pinned v1.21.0 source above retains `espsoup/`; its build guide and screenshot provenance correctly keep that historical path.

When updating an older checkout, choose a fresh build directory so CMake does not reuse its cached `espsoup/` source path. Copy your saved SDK configuration into the new build directory if needed.

## Check the outputs

Display-board builds produce `signal_scout.bin`, `bootloader/bootloader.bin` and
`partition_table/partition-table.bin`. Headless also produces
`ota_data_initial.bin`. Use that build's `flasher_args.json`; never substitute
another board's app or layout.

The release packages contain no embedded private image files. Optional SD
wallpapers remain available. Build timestamps can change binary hashes; use the
published checksums to identify the exact distributed image.

## Release and installer checks

The [installer guide](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.21.0/tools/offline-flasher/README.md)
explains the guarded publishing workflow, online/offline browser suite,
deployment-permission preflight and post-deployment download verification.
Keep historical release downloads intact and publish new versions for updates.

The user requested Stable (user-reported) labels for the personal-build line.
CI success does not assert a new hardware RF test. Headless remains experimental.
