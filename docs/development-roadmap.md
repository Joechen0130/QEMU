# Development Roadmap

## Learning path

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

## Recorded milestones

- Installed WSL2 and Ubuntu 24.04.
- Cloned TianoCore EDK2 and built EDK2 BaseTools.
- Installed GCC and firmware development dependencies.
- Built OVMF X64 and booted it using QEMU.
- Developed a first UEFI application and a custom DXE protocol.

The individual lab implementations will be added as they are developed.
