
<div align="center">

# Lenovo ThinkPad P53 · OpenCore

**macOS on the hardware you already own.**

![ThinkPad P53](https://img.shields.io/badge/ThinkPad-P53-E2231A?style=flat-square&logo=lenovo&logoColor=white)
![OpenCore](https://img.shields.io/badge/Bootloader-OpenCore-111111?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-15_·_26-007AFF?style=flat-square&logo=apple&logoColor=white)
![Sanitized](https://img.shields.io/badge/Release-Sanitized-238636?style=flat-square)

*A clean, privacy-safe EFI reference for the Lenovo ThinkPad P53.*

</div>

---

## Why this exists

Not everyone can afford a MacBook, and that should not stop anyone from learning.

I built this project for people like me who want to explore macOS, OpenCore, ACPI, kexts, and hardware compatibility using the capable laptop they already own. This configuration is based on my own **Lenovo ThinkPad P53**, cleaned and organized so others can study, adapt, and test it safely.

> This is a hardware-specific starting point, not a universal one-click EFI.

## Choose your EFI

```text
EFI/
├── macOS-15/   → OpenCore EFI for macOS 15
└── macOS-26/   → OpenCore EFI for macOS 26
```

The two versions contain intentional differences. Use only the folder intended for your macOS version. **Do not merge them.**

## Included support

| Area | Components |
|---|---|
| Boot | OpenCore, OpenRuntime, OpenCanopy, HfsPlus |
| Graphics | WhateverGreen, Intel graphics configuration, NVIDIA dGPU disabling |
| Audio | AppleALC |
| Network | IntelMausiEthernet, itlwm |
| Bluetooth | IntelBluetoothFirmware, IntelBTPatcher, BlueToolFixup |
| Power | VirtualSMC, battery and sensor plugins |
| Input | VoodooPS2Controller, BrightnessKeys, YogaSMC |
| Storage & USB | NVMeFix, USBToolBox, UTBMap, card-reader support |
| ACPI | ThinkPad-specific power, display, USB, RTC, and device fixes |

Support can vary with the exact CPU, display, GPU, wireless card, storage, BIOS version, and USB layout of your P53.

## Privacy first

This public release contains **none of my personal identifiers or network credentials**.

Removed before publishing:

- Wi-Fi names and passwords
- System serial number
- MLB
- System UUID
- ROM identity
- Old configuration backups

The included values are intentional placeholders:

```text
SystemSerialNumber = CHANGEME
MLB                = CHANGEME
SystemUUID         = 00000000-0000-0000-0000-000000000000
ROM                = 000000000000
```

Generate your own unique SMBIOS values before normal use. Never copy identifiers from another user, repository, screenshot, or real Mac.

Wi-Fi credentials are also blank. Configure your own network locally and never publish a customized `itlwm.kext` containing a password.

## Quick start

1. Back up your current EFI and important data.
2. Keep a known-good recovery USB available.
3. Choose `macOS-15` or `macOS-26`.
4. Copy the selected EFI to a USB drive.
5. Add your own SMBIOS values to `OC/config.plist`.
6. Review the configuration against your hardware and BIOS settings.
7. Boot and test from USB before touching the internal EFI partition.

> **Never replace a working internal EFI without both a backup and a recovery method.**

## Before you use it

<div align="center">

| 01 | 02 | 03 | 04 |
|:---:|:---:|:---:|:---:|
| **Back up** your current EFI | Choose the correct macOS folder | Add your own SMBIOS | Test from USB first |

</div>

> **Your P53 may not match mine exactly. Review the configuration before moving it to the internal EFI partition.**

---

## Important notice

This repository is an educational and experimental reference created around one ThinkPad P53 configuration. Another P53 may require different settings or patches.

It is not an official Lenovo, Apple, or OpenCore release. I cannot guarantee that it will boot or behave identically on another machine. You are responsible for reviewing the configuration, protecting your data, generating your own identifiers, and testing it safely.

## Credits

Thanks to the OpenCore community and the developers behind the bootloader, documentation, ACPI research, drivers, and kexts that make projects like this possible. Please respect their work, licenses, and official upstream releases.
