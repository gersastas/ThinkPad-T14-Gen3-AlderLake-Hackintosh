# Static EFI audit — 2026-12-30

Source archive SHA-256: 0ce1a66b294aa9205a6f3c7d3ddd69ae68181b5800680cf6865a25977c016a18.

- Original archive integrity passed ZIP CRC validation (344 entries).
- All four OC configuration files contained populated personal SMBIOS identifiers (SystemSerialNumber, SystemUUID, MLB, ROM).
- A private sanitized copy retains the active config only. Three identifier strings are empty, ROM is six zero bytes; alternate/old configs and AppleDouble/macOS metadata were removed. All remaining binary content is byte-identical.
- The sanitized active config is semantically identical to the original except for those four fields. The template is not boot-ready. The original archive is unchanged.
- ZIP scan checked retained contents against original active IDs (common raw, textual/UTF-16 and ROM hex forms); no exact matches remained.
- 31 Kernel/Add entries (29 enabled), 4 enabled UEFI drivers and 8 enabled ACPI tables; all referenced paths exist.
- Resources include three variants and Font/Image/Label directories.
- OpenCanopy LoadEarly=true conflicts with upstream validator documentation (https://github.com/acidanthera/OpenCorePkg/blob/master/Utilities/ocvalidate/README.md). Preserved as observed, no boot-critical changes made. Try false separately and validate with the exact matching build.
- No matching ocvalidate executable was available in the review environment. Actual OpenCore executable version and release/debug variant remain unconfirmed. Confirm from your running installation and release archive.
- Security is reduced in the original profile (SecureBootModel Disabled, custom SIP policy). This is an experimental setup.
- No license files included. Binary redistribution is not cleared. The public starter contains only docs/config template; private sanitized EFI remains for the owner.
- No live boot test, clean-install reproduction, driver compatibility certification or exhaustive privacy/security audit was performed.

## EFI binary checksums (original / retained unchanged)
| Path | SHA-256 |
|---|---|
| EFI/BOOT/BOOTx64.efi | d0163dfbe5d2ea46aececd7d7349acfa5b75dfed2993e8489816f3dda71914c8 |
| EFI/OC/OpenCore.efi | 9ef21f9d846a992c030fa5858736a6d9efa70a3b4ad88b8d747338bb457b14d4 |
| EFI/OC/Drivers/ResetNvramEntry.efi | 3c34cd3a6cdfbbaf9c548c59058e9537dbd527f8e9b82261153386e49329879d |
| EFI/OC/Drivers/OpenHfsPlus.efi | ebc5d139ecfae078dcd618e72e7b2e229de5d60cca3d5edfef995e2f43b7ed31 |
| EFI/OC/Drivers/OpenRuntime.efi | c67be56660047237360df5eb7f080a2b13129d68e829bee9ad0230e45d516be8 |
| EFI/OC/Drivers/OpenCanopy.efi | a92af4a7f6bbafb30abe0605a02d8746cafd7aa3006cf5fbc0b0ee9e795da879 |

## Follow-up — 2026-12-30

- The maintainer ran the OpenCore 1.0.8 validator on the public template, initially receiving two UEFI errors. OpenCanopy LoadEarly was changed to false and Output InitialMode was set to Auto. A repeat validation reported no issues.
- The maintainer reported a successful boot from a spare USB with their personal SMBIOS restored and confirmed operation of the previously working features. No fresh install was performed.
- The public template retains empty identifier strings and a six-byte zero ROM. The original private EFI is not distributed. The exact OpenCore release/debug build and rights to redistribute all third-party binaries remain unverified.
