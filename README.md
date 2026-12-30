# ThinkPad T14 Gen 3 — Alder Lake Hackintosh

A hardware compatibility and OpenCore configuration research project for macOS Tahoe on a Lenovo ThinkPad T14 Gen 3 (Intel).

**Status: experimental / tested on one machine.** Recorded on 2026-12-30. The maintainer reports a successful boot from a spare USB using the corrected OpenCore 1.0.8 configuration with their own SMBIOS restored; this repository contains a sanitized configuration template and documentation, not a ready-to-boot binary distribution. Do not use the template unchanged.

[Русская версия](README_RU.md) · [Installation](docs/INSTALLATION.md) · [Graphics](docs/GRAPHICS.md) · [Component inventory](docs/COMPONENTS.md) · [Benchmarks](benchmarks/README.md) · [Known issues](docs/TROUBLESHOOTING.md)

## Screenshots

![macOS Tahoe desktop on ThinkPad T14 Gen 3](screenshots/01-desktop.png)

[About this Mac](screenshots/02-about-this-mac.png) · [Iris Xe / Metal 2 and displays](screenshots/03-graphics-and-displays.png) · [Bluetooth](screenshots/04-bluetooth.png) · [Wi-Fi](screenshots/05-wifi.png) · [Geekbench CPU](screenshots/06-geekbench-cpu.png)

See the [full screenshot gallery](screenshots/README.md) for captions and test limitations. Personal identifiers have been masked.

## Hardware

| Component | Tested machine |
|---|---|
| Model | ThinkPad T14 Gen 3 Intel, 21AJA06YCD |
| CPU | Intel Core i7-1260P (4 P-cores + 8 E-cores; 16 threads) |
| iGPU | Intel Iris Xe, PCI 8086:46A6 |
| RAM | 48 GB DDR4-3200 |
| Storage | Apacer AS2280P4U 2 TB NVMe |
| Wi-Fi / Bluetooth | Intel AX211; Bluetooth USB 8087:0033 |
| Ethernet | Intel I219-V (PCI 8086:1A1F) |
| OS | macOS Tahoe 26.7.4 (25G429) |
| SMBIOS | MacBookPro16,2 |

## Compatibility

| Feature | Status on this specific machine |
|---|---|
| Boot / OpenCanopy | Working; corrected profile boot-tested from spare USB |
| Intel Iris Xe / Metal 2 (1536 MB reported) | Working, with compute correctness limitations |
| Internal eDP, brightness, HDMI, USB-C DisplayPort, two displays | Working, including cold boot without external display in the latest reported test |
| Wi-Fi via ForbiddenItlwm, Bluetooth and AirDrop | Working, maintainer-reported |
| Internal speakers, wired headphones and wired headset mic | Working via SimpleHDA / embedded Voodoo backend |
| Internal microphone | Not working |
| Display sleep / system sleep / lid / wake | Working in reported tests |
| CPU topology | Partial: 16 logical processors, 4 physical reported with current CpuTopologyRebuild |
| CPU temperature sensors | Not available in observed SMC tools |
| Initial login green artifacts | Previously observed; latest status not verified |
| Camera, fingerprint, wired Ethernet, hardware video codecs | Not fully verified |

## Important limitations

- Metal is not fully validated: Geekbench 7.1.2 GPU scored 684; 8 of 11 workloads have nonzero scores and 3 failed. The total is not a valid performance comparison.
- The current configuration reduces system protections (SIP-related flags and SecureBootModel disabled); it is a test configuration, not a secure production recommendation.
- Do not assume support for other ThinkPad variants, other macOS releases, or every hardware feature.
- Back up your data and original EFI; first boot changes from a spare USB drive.

## Credits

This is an integration and testing project, not a claim of authorship of upstream drivers. See [third-party credits](THIRD_PARTY.md). No Apple graphics binary or third-party compiled driver is distributed in this starter repository. Download dependencies from their upstream sources and review their respective terms.

## Reproducing the setup

Use the [installation notes](docs/INSTALLATION.md). The supplied config template deliberately has no usable personal SMBIOS identity. The maintainer confirmed OpenCore 1.0.8; its release/debug variant remains unverified. The corrected public template passed the matching ocvalidate 1.0.8 check with no issues on the maintainer’s machine. See [release notes](docs/RELEASE-v0.1.0-alpha.md) and [runtime verification](docs/RUNTIME.md).
