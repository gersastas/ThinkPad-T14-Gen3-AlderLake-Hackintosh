# Changelog

## v0.1.0-alpha — documentation and configuration-template release (2026-12-30)

- Documented the owner-tested Tahoe setup and its limits.
- Captured exact bundle Info.plist versions and boot settings.
- Removed personal SMBIOS data from the public config template.
- Recorded graphics compute validation failures and known hardware limitations.
- Kept the original booting EFI unchanged. Corrected OpenCanopy LoadEarly to false and UEFI Output InitialMode to Auto.
- Maintainer confirmed zero ocvalidate 1.0.8 errors, successful boot from a separate USB after restoring personal SMBIOS, and normal operation of the previously working features. Fresh-install reproduction remains pending.
- Added the redacted screenshot gallery and Geekbench CPU result.
- Recorded OpenCore 1.0.8 as maintainer-reported and confirmed 26 executable kext versions and Mach-O UUIDs against the sanitized EFI snapshot.
- Identified AppleIntelTGLCompat 0.8.1 as a runtime-only graphics component.
- Added a preliminary license/provenance checklist; no third-party binaries are supplied.
