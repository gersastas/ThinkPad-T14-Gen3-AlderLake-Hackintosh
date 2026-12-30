# Installation / reproduction notes (draft)

This is a reproduction checklist, not a validated clean-install guide. The maintainer validated the corrected sanitized template with ocvalidate 1.0.8, then successfully booted the existing Tahoe installation from a separate USB after restoring their own SMBIOS. A fresh installation from this repository remains untested.

1. Back up all user data, the known-good EFI and any system-side graphics installer. Keep a bootable recovery USB.
2. Record the exact firmware settings, OpenCore build and macOS installer build (OpenCore 1.0.8 reported; RELEASE/DEBUG variant not confirmed). See BIOS.md and COMPONENTS.md; do not guess disk identifiers.
3. Prepare a spare USB with the Tahoe installer and the correct matching OpenCore release. Copy matching BOOTx64.efi, OpenCore.efi, UEFI drivers, AMLs and kexts to the appropriate EFI paths. This repository does not include compiled third-party components or AMLs; acquire them from their original sources and validate the configuration paths and versions. Do not replace a known-good setup with a mixture of different releases.
4. Copy config/config.template.plist to EFI/OC/config.plist on the test USB. Using a configuration editor compatible with the installed OpenCore version, generate your own unique SMBIOS data for MacBookPro16,2 (SystemSerialNumber, SystemUUID, MLB, ROM). Never copy another device's identifiers or commit yours. The template intentionally blanks the three strings and sets ROM to six zero bytes.
5. Validate with the ocvalidate version matching your OpenCore binaries. The corrected template has OpenCanopy LoadEarly=false and UEFI Output InitialMode=Auto; the maintainer reported no issues with ocvalidate 1.0.8 and a successful USB boot. Resolve any validation errors before attempting to boot.
6. Install only to a specifically selected target disk. Do not format an existing work disk or overwrite the original EFI. The previously successful install used the internal NVMe, but a fresh-install reproduction is still pending.
7. Install the matching WhateverXe Graphics package (0.4.6 was used in the previous successful workflow) per upstream documentation, on the intended Intel test installation, not the host MacBook Air. The package is outside EFI and not supplied here. Follow upstream trust and system protection guidance; use a test system and avoid personal secrets on reduced-security configurations.
8. Verify boot, displays, Metal, Wi-Fi, Bluetooth, sound, sleep, USB and power management; test without relying on personal Apple accounts. See benchmarks and known issues.
9. Only after repeatable testing migrate the verified EFI to the internal ESP. Keep the former EFI on a separate USB.

Local validation commands (replace paths):
    
    plutil -lint /path/to/EFI/OC/config.plist
    /path/to/matching/ocvalidate /path/to/EFI/OC/config.plist
    system_profiler SPDisplaysDataType
    sysctl hw.physicalcpu hw.logicalcpu machdep.xcpm.mode
    kmutil showloaded

Before publishing logs, remove UUIDs, serials, MAC addresses and other personal identifiers.
