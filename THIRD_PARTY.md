# Third-party credits and redistribution checklist

This project integrates and tests existing upstream software; it is not the author of the listed drivers. This starter archive includes documentation and a sanitized configuration template only, no compiled EFI/kext/AML files or Apple graphics binaries.

| Component / project | Upstream |
|---|---|
| OpenCore, OpenCanopy, OpenRuntime, ResetNvramEntry, OpenHfsPlus | https://github.com/acidanthera/OpenCorePkg |
| Picker resources | https://github.com/acidanthera/OcBinaryData |
| Lilu, VirtualSMC (incl. SMC plugins), WhateverGreen, NVMeFix, RestrictEvents, IntelMausi, VoodooPS2Controller | https://github.com/acidanthera |
| WhateverXe | https://github.com/b00t0x/WhateverXe |
| WhateverXe Graphics (external system package) | https://github.com/b00t0x/WhateverXe-Graphics |
| AMFIAnchor / injector | https://github.com/b00t0x/AMFIAnchor |
| CpuTopologyRebuild | https://github.com/b00t0x/CpuTopologyRebuild |
| ECEnabler | https://github.com/1Revenger1/ECEnabler |
| USBToolBox / UTBDefault | https://github.com/USBToolBox/kext |
| VoodooI2C / VoodooI2CHID | https://github.com/VoodooI2C/VoodooI2C |
| itlwm / IntelBluetoothFirmware / IntelBTPatcher | https://github.com/OpenIntelWireless |
| ForbiddenItlwm | https://github.com/retropineaple/ForbiddenItlwm |
| BlueToolFixup | https://github.com/acidanthera/BrcmPatchRAM |
| SimpleHDA | cn.laobamac.SimpleHDA (confirm exact upstream and embedded Voodoo notices before redistribution) |
| XHCI-unsupported and SSDT AML tables | Confirm exact source and authorship from original build before redistribution |

The supplied EFI did not include LICENSE/COPYING/NOTICE text files. Complete a per-component, exact-version review before redistributing binaries: retain all required notices, source and accompanying material as applicable. WhateverXe states BSD-3-Clause; ForbiddenItlwm describes GPL-2.0 and separate notices for embedded firmware/code. WhateverXe Graphics states that its packaging-tool terms do not extend to Apple/Intel-derived binaries. Link to official upstream distribution rather than reposting that payload. Do not apply a new blanket license to third-party software.
