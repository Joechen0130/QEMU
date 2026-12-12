# Development Environment Setup

## Environment

The development environment recorded for this project is:

- Windows 11 host with WSL2
- Ubuntu 24.04
- TianoCore EDK2
- GCC 13.3.0 and EDK2 BaseTools
- OVMF X64 running under QEMU
- Visual Studio Code

The EDK2 source is tracked as the `edk2` Git submodule. After cloning this project, initialize it and its dependencies with:

```bash
git submodule update --init --recursive
```

## Build OVMF

From the project root:

```bash
cd edk2
. edksetup.sh
build -a X64 -t GCC -p OvmfPkg/OvmfPkgX64.dsc
```

The firmware build output is located in `edk2/Build/OvmfX64/DEBUG_GCC/FV/`.

The QEMU launch command is recorded in [`../build_cmd.txt`](../build_cmd.txt). It expects a writable OVMF variable store at `vars/OVMF_VARS.fd`. This machine-specific runtime file is intentionally ignored by Git; create or copy it locally before launching QEMU.
