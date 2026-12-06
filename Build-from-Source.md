## Use the release source

The universal installer is versioned separately as **v1.20.1**. Its tagged
[builder source](https://github.com/VALE-SOLUTIONS/SignalScout/tree/v1.20.1/tools/offline-flasher)
packages the existing working firmware without changing its version or bytes.
The firmware build instructions below describe the historical 1.19.0 CYD release.

Start with the **v1.19.0** tag for the firmware currently documented in this wiki. The application source is under `espsoup/`. The shipped RockBase configuration is `firmware/sdkconfig.scout`.

| Input | Release version |
| --- | --- |
| ESP-IDF | 6.0.2 at `7101770dc6db2667b3c477cc31365dd1acd6db4e`, including its recursive submodules. |
| RISC-V GCC | Espressif `esp-15.2.0_20251204`. |
| Rust | 1.100.0 with target `riscv32imac-unknown-none-elf`. |
| Target | `esp32c5` with the NM-CYD-C5 defaults and video probe disabled. |

Activate the ESP-IDF shell with the C5 tools and Cargo on PATH. The pinned build guide includes the complete PowerShell command and the config-copy step. CMake builds the Rust core offline using the committed lockfile. [Tagged source](https://github.com/VALE-SOLUTIONS/SignalScout/tree/v1.17.0) · [Build command](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.19.0/docs/build.md)

## Check the outputs

- `signal_scout.bin` is the factory application.
- `bootloader/bootloader.bin` is the C5 bootloader.
- `partition_table/partition-table.bin` defines the standalone layout.
- Generated `flasher_args.json` records the write settings and addresses.

Build timestamps and image metadata can differ between machines. For release installation, use the published image checksums or the verified offline installer. [Flash layout and checksums](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.19.0/firmware/README.md)

## Run tests and rebuild the installer

Run `tools\test_rust.cmd` in an MSVC Developer Command Prompt with Cargo on PATH. The build guide lists the Python host tests for navigation, log persistence and wallpaper. The validation notes distinguish host tests, replay and physical hardware checks.

The browser installer builder verifies the pinned npm packages and firmware checksums. It can generate the standalone offline HTML file or the hosted online page and firmware assets. [Installer build instructions](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/tools/offline-flasher/README.md) · [Validation and Limitations](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Validation-and-Limitations)
