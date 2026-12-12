# EDK2 UEFI Development Lab

A personal UEFI firmware development and learning project based on TianoCore EDK2. This repository records the development environment, firmware build process, hands-on learning roadmap, and technical notes.

## Development environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Linux environment | WSL2, Ubuntu 24.04 |
| Firmware framework | TianoCore EDK2 |
| Compiler | GCC 13.3.0 |
| Build system | EDK2 BaseTools |
| Firmware platform | OVMF X64 |
| Emulator | QEMU |
| IDE | Visual Studio Code |

EDK2 is included as a Git submodule at [`edk2/`](./edk2/).

## Project goals

- Understand UEFI architecture and boot flow.
- Learn the EDK2 build system and package structure.
- Develop UEFI applications and DXE drivers.
- Understand UEFI protocols, the handle database, and events.
- Explore PCIe, ACPI, and SMBIOS firmware interfaces.
- Practice firmware debugging using QEMU and OVMF.

## Build OVMF

Initialize the EDK2 submodule if needed, then build OVMF:

```bash
git submodule update --init --recursive
cd edk2
. edksetup.sh
build -a X64 -t GCC -p OvmfPkg/OvmfPkgX64.dsc
```

Build output is under:

```text
edk2/Build/OvmfX64/DEBUG_GCC/FV/
```

See [`build_cmd.txt`](./build_cmd.txt) for the QEMU launch command. The OVMF variable store under `vars/` is local runtime state and is intentionally not tracked.

## Learning roadmap

| Level | Topic | Key concepts |
|---|---|---|
| 01 | Hello World | UEFI application |
| 02 | UEFI Variables | `GetVariable` / `SetVariable` |
| 03 | UEFI Protocol | Install / Locate Protocol |
| 04 | Timer Event | `CreateEvent` / `SetTimer` |
| 05 | PCI Enumeration | `EFI_PCI_IO_PROTOCOL` |
| 06 | ACPI Table Viewer | RSDP / XSDT / DSDT |
| 07 | SMBIOS Viewer | SMBIOS structures |
| 08 | Driver Binding | Supported / Start / Stop |

The current milestone record and roadmap are in [`docs/`](./docs/).

## Disclaimer

This project uses QEMU and OVMF for learning and experimentation. It does not fully emulate real AMD EPYC hardware, AGESA, physical DRAM ECC behavior, hardware RAS injection, or BMC/IPMI interactions.
# QEMU
