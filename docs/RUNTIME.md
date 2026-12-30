# Runtime verification — 2026-12-30

The maintainer provided a third-party kernel-extension report from the installed Tahoe system and reported OpenCore **1.0.8**. The loader's RELEASE/DEBUG variant is not established. This comparison uses the earlier sanitized EFI snapshot; it does not prove that every boot setting or system file is identical.

- 31 EFI Kernel/Add entries: 29 enabled, 2 disabled.
- 26 executable enabled entries: matching loaded bundle IDs, versions and x86_64 Mach-O UUIDs.
- 3 enabled codeless entries: not independently confirmed by the report.
- 27 third-party executable entries in the runtime report, including one outside the EFI list.

| Bundle path | Version | Runtime status |
|---|---|---|
| `Lilu.kext` | 1.7.3 | Loaded; version and Mach-O UUID match |
| `VirtualSMC.kext` | 1.3.9 | Loaded; version and Mach-O UUID match |
| `AMFIAnchor.kext` | 0.1.2 | Loaded; version and Mach-O UUID match |
| `AMFIAnchorInjector.kext` | 1.0.0 | Enabled, codeless; not independently verified by kmutil |
| `WhateverXe.kext` | 0.9.0 | Loaded; version and Mach-O UUID match |
| `ECEnabler.kext` | 1.0.6 | Loaded; version and Mach-O UUID match |
| `CpuTopologyRebuild.kext` | 2.0.2 | Loaded; version and Mach-O UUID match |
| `NVMeFix.kext` | 1.1.4 | Loaded; version and Mach-O UUID match |
| `RestrictEvents.kext` | 1.1.7 | Loaded; version and Mach-O UUID match |
| `SMCBatteryManager.kext` | 1.3.9 | Loaded; version and Mach-O UUID match |
| `SMCProcessor.kext` | 1.3.9 | Loaded; version and Mach-O UUID match |
| `USBToolBox.kext` | 1.2.0 | Loaded; version and Mach-O UUID match |
| `UTBDefault.kext` | 1.0 | Enabled, codeless; not independently verified by kmutil |
| `VoodooI2C.kext/Contents/PlugIns/VoodooI2CServices.kext` | 1 | Loaded; version and Mach-O UUID match |
| `VoodooI2C.kext/Contents/PlugIns/VoodooGPIO.kext` | 1.2 | Loaded; version and Mach-O UUID match |
| `VoodooI2C.kext` | 2.9.1 | Loaded; version and Mach-O UUID match |
| `VoodooI2C.kext/Contents/PlugIns/VoodooInput.kext` | 1.1.7 | Loaded; version and Mach-O UUID match |
| `VoodooI2CHID.kext` | 1 | Loaded; version and Mach-O UUID match |
| `VoodooPS2Controller.kext` | 2.3.8 | Loaded; version and Mach-O UUID match |
| `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Keyboard.kext` | 2.3.8 | Loaded; version and Mach-O UUID match |
| `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Mouse.kext` | 2.3.8 | Loaded; version and Mach-O UUID match |
| `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Trackpad.kext` | 2.3.8 | Loaded; version and Mach-O UUID match |
| `WhateverGreen.kext` | 1.7.2 | Disabled; not in runtime report |
| `XHCI-unsupported.kext` | 0.9.2 | Enabled, codeless; not independently verified by kmutil |
| `IntelMausi.kext` | 1.0.8 | Loaded; version and Mach-O UUID match |
| `itlwm.kext` | 2.3.0 | Disabled; not in runtime report |
| `ForbiddenItlwm.kext` | 0.8.0 | Loaded; version and Mach-O UUID match |
| `IntelBluetoothFirmware.kext` | 2.5.3 | Loaded; version and Mach-O UUID match |
| `IntelBTPatcher.kext` | 2.5.3 | Loaded; version and Mach-O UUID match |
| `BlueToolFixup.kext` | 2.7.6 | Loaded; version and Mach-O UUID match |
| `SimpleHDA.kext` | 1.0.3 | Loaded; version and Mach-O UUID match |

## Additional system-side graphics component

`org.b00t0x.AppleIntelTGLCompat` **0.8.1** is loaded, but is not a Kernel/Add entry. Upstream [WhateverXe Graphics source documentation](https://github.com/b00t0x/WhateverXe-Graphics/blob/main/docs/SOURCES.md) describes this provider as part of the graphics payload. The recorded prior installer was 0.4.6; its current package receipt and installed file provenance remain to be confirmed.

This is version/UUID matching, not a cryptographic comparison of every installed file, driver functionality, or a fresh-install validation. No raw kernel load addresses or hardware identifiers are published.
