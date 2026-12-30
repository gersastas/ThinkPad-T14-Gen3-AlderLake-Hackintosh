# Component inventory

Read directly from the maintainer's uploaded EFI on 2026-12-30. These are bundle metadata versions, not verified download tag or cryptographic provenance. The maintainer subsequently reported OpenCore 1.0.8; the RELEASE/DEBUG variant and binary provenance are not confirmed. See [runtime verification](RUNTIME.md) for the matching loaded kexts. 31 Kernel/Add entries, 29 enabled, including plugin entries.

| Bundle | Version (Info.plist) | Enabled | Darwin min | Darwin max |
|---|---|---|---|---|
| Lilu.kext | 1.7.3 | Yes | — | — |
| VirtualSMC.kext | 1.3.9 | Yes | — | — |
| AMFIAnchor.kext | 0.1.2 | Yes | 20.0.0 | 25.99.99 |
| AMFIAnchorInjector.kext | 1.0.0 | Yes | 20.0.0 | 25.99.99 |
| WhateverXe.kext | 0.9.0 | Yes | 20.0.0 | 25.99.99 |
| ECEnabler.kext | 1.0.6 | Yes | — | — |
| CpuTopologyRebuild.kext | 2.0.2 | Yes | — | — |
| NVMeFix.kext | 1.1.4 | Yes | 18.0.0 | — |
| RestrictEvents.kext | 1.1.7 | Yes | — | — |
| SMCBatteryManager.kext | 1.3.9 | Yes | — | — |
| SMCProcessor.kext | 1.3.9 | Yes | — | — |
| USBToolBox.kext | 1.2.0 | Yes | — | — |
| UTBDefault.kext | 1.0 | Yes | — | — |
| VoodooI2C.kext/Contents/PlugIns/VoodooI2CServices.kext | 1 | Yes | — | — |
| VoodooI2C.kext/Contents/PlugIns/VoodooGPIO.kext | 1.2 | Yes | — | — |
| VoodooI2C.kext | 2.9.1 | Yes | — | — |
| VoodooI2C.kext/Contents/PlugIns/VoodooInput.kext | 1.1.7 | Yes | — | — |
| VoodooI2CHID.kext | 1 | Yes | — | — |
| VoodooPS2Controller.kext | 2.3.8 | Yes | — | — |
| VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Keyboard.kext | 2.3.8 | Yes | — | — |
| VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Mouse.kext | 2.3.8 | Yes | — | — |
| VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Trackpad.kext | 2.3.8 | Yes | — | — |
| WhateverGreen.kext | 1.7.2 | No | — | — |
| XHCI-unsupported.kext | 0.9.2 | Yes | — | — |
| IntelMausi.kext | 1.0.8 | Yes | — | — |
| itlwm.kext | 2.3.0 | No | — | — |
| ForbiddenItlwm.kext | 0.8.0 | Yes | 25.0.0 | 25.9.9 |
| IntelBluetoothFirmware.kext | 2.5.3 | Yes | — | — |
| IntelBTPatcher.kext | 2.5.3 | Yes | — | — |
| BlueToolFixup.kext | 2.7.6 | Yes | — | — |
| SimpleHDA.kext | 1.0.3 | Yes | 25.0.0 | 25.9.9 |

## UEFI / ACPI
- UEFI drivers: OpenRuntime.efi, OpenHfsPlus.efi, ResetNvramEntry.efi, OpenCanopy.efi (all enabled).
- Eight enabled ACPI tables: SSDT-ALS0, SSDT-SBUS, SSDT-MCHC, SSDT-PLUG-ALT, SSDT-PNLF, SSDT-RTCAWAC, SSDT-USBX, SSDT-XOSI.
- OpenCanopy: External picker, Acidanthera/GoldenGate, attributes 17, ShowPicker=true, HideAuxiliary=false, Timeout=0. LoadEarly=true (upstream validation concern).
- SecureBootModel=Disabled; csr-active-config=03080000; no edits made to these choices.
- Original boot args: keepsyms=1 debug=0x100 -vi2c-force-polling -allow3d -disablegfxfirmware -btlfxallowanyaddr -shdavd.
- All referenced enabled ACPI files/drivers and all Kernel/Add plist/executable paths were present in the uploaded archive.
- No formal ocvalidate run or new hardware test was performed by the reviewer. See AUDIT.md.
