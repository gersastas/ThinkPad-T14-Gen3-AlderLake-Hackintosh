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
| SimpleHDA | https://github.com/laobamac/SimpleHDA (retain the exact version's bundled licenses and backend notices) |
| XHCI-unsupported and SSDT AML tables | Confirm exact source and authorship from original build before redistribution |

The supplied EFI did not include LICENSE/COPYING/NOTICE text files. Complete a per-component, exact-version review before redistributing binaries: retain all required notices, source and accompanying material as applicable. WhateverXe states BSD-3-Clause; ForbiddenItlwm describes GPL-2.0 and separate notices for embedded firmware/code. WhateverXe Graphics states that its packaging-tool terms do not extend to Apple/Intel-derived binaries. Link to official upstream distribution rather than reposting that payload. Do not apply a new blanket license to third-party software.

## Preliminary upstream license review (2026-12-30)

The following repository-level notices were checked. This is not clearance of the exact installed binaries or every embedded dependency. No compiled driver or installer is included in this alpha; use the corresponding upstream distribution and retain applicable notices.

| Upstream | Observed license or notice | Reference |
|---|---|---|
| OpenCorePkg | BSD-3-Clause-style notice and disclaimer | [LICENSE.txt](https://github.com/acidanthera/OpenCorePkg/blob/master/LICENSE.txt) |
| VirtualSMC | BSD-3-Clause (repository) | [repository](https://github.com/acidanthera/VirtualSMC) |
| WhateverXe | BSD-3-Clause (repository); AppleIntelTGLCompat source has BSD-2-Clause notices | [WEX](https://github.com/b00t0x/WhateverXe), [Graphics third-party notices](https://github.com/b00t0x/WhateverXe-Graphics/blob/main/THIRD_PARTY.md) |
| WhateverXe Graphics | Packaging-tool terms do not cover Apple/Intel-derived graphics payloads; do not redistribute the package here | [Third-party notices](https://github.com/b00t0x/WhateverXe-Graphics/blob/main/THIRD_PARTY.md) |
| ForbiddenItlwm | GPL-2.0 Wi-Fi driver, separate OpenBSD, BTLEAdvFixup and Intel firmware notices | [License section](https://github.com/retropineaple/ForbiddenItlwm#license) |
| IntelBluetoothFirmware / IntelBTPatcher | GPL-3.0 repository; separate firmware license | [repository and firmware notice](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) |
| BrcmPatchRAM / BlueToolFixup | GPL-2.0 repository; verify exact component and version | [repository](https://github.com/acidanthera/BrcmPatchRAM) |
| SimpleHDA | Multiple backend notices and licenses are provided with upstream packages | [repository](https://github.com/laobamac/SimpleHDA) |

Check the exact releases, full license trees and provenance of all other entries in [COMPONENTS.md](docs/COMPONENTS.md), the ACPI sources, OpenCanopy resources, and embedded firmware before distributing binaries. Open-source repository labels do not automatically authorize unrelated proprietary payloads.
