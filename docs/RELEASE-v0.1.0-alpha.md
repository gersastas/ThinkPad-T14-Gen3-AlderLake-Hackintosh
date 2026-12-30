# v0.1.0-alpha — Tahoe — validated configuration template

First experimental documentation and configuration-template release for the Lenovo ThinkPad T14 Gen 3 Intel (i7-1260P, Iris Xe 8086:46A6, 48 GB RAM, Intel AX211).

## Recorded configuration

- macOS Tahoe 26.7.4, build 25G429; reported OpenCore 1.0.8.
- 26 executable EFI kext entries matched the installed system's bundle versions and Mach-O UUIDs.
- WhateverXe 0.9.0, AMFIAnchor 0.1.2, AppleIntelTGLCompat 0.8.1.
- ForbiddenItlwm 0.8.0, IntelBluetoothFirmware/IntelBTPatcher 2.5.3, BlueToolFixup 2.7.6, SimpleHDA 1.0.3.

## Final boot validation (2026-12-30)

- Fixed OpenCanopy LoadEarly: true to false, and UEFI Output InitialMode: empty to Auto.
- The maintainer ran ocvalidate 1.0.8 on the sanitized configuration and reported `No issues found.`
- The maintainer restored their own SMBIOS in a separate test copy, reported successful boot from a spare USB, and confirmed the previously working hardware features after the test.
- The original working EFI was retained unchanged. This is not a fresh-install test or a claim of complete hardware support.

## Observed working on the maintainer's laptop

- OpenCanopy, Iris Xe display acceleration with Metal 2 reported.
- Internal display and brightness, HDMI, USB-C display output and two displays.
- Wi-Fi, Bluetooth, AirDrop, speakers, wired headset microphone, sleep and wake.

## Known limitations

- Internal microphone and CPU temperature sensors are not functional in the observed setup.
- CPU topology reported as 4 physical / 16 logical while the hardware has 12 physical / 16 logical. One Geekbench 7.1.2 CPU run: 1268 single-core and 4122 multi-core.
- Three Metal workloads failed validation; the overall GPU score is not suitable for comparison.
- Initial-login graphics artifacts were observed earlier; current status is not established.
- Not all hardware features, other models, other macOS versions, or a clean install have been verified.
- Reduced system protections and an additional trusted signing anchor are part of the experimental setup.

## Distribution

This is a documentation and validated sanitized config-template release, not a boot-ready EFI. No third-party compiled EFI, kext, AML or proprietary graphics package is supplied. Obtain dependencies from their original sources, generate unique SMBIOS data locally, and validate and test on a spare USB. Keep a known-good EFI and data backup.

See the repository's installation notes, runtime inventory, screenshots, benchmarks and third-party notices.
