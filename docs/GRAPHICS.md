# Intel Iris Xe: enabling graphics acceleration and Metal

This is the recorded post-install workflow for the ThinkPad T14 Gen 3 Intel, not a universal graphics patch. It was reproduced from the maintainer's December 2026 terminal transcripts, EFI inventory and runtime reports. The current OS already boots with OpenCore; a fresh OS installation using these instructions has not yet been independently repeated.

[Краткая инструкция по-русски](#краткая-инструкция-по-русски)

## 1. Tested configuration

| Item | Recorded value |
|---|---|
| CPU / GPU | Intel Core i7-1260P / Iris Xe, PCI 8086:46A6 |
| OS | macOS Tahoe 26.7.4 (25G429) |
| OpenCore | 1.0.8 (maintainer-reported) |
| Lilu | 1.7.3 in the final EFI |
| WhateverXe | 0.9.0 |
| AMFIAnchor | 0.1.2, built from source |
| AMFIAnchorInjector | 1.0.0 (bundle metadata) |
| WhateverXe Graphics | 0.4.6 was downloaded for the successful workflow; installed package version not independently confirmed |
| AppleIntelTGLCompat | 0.8.1, observed loaded at runtime; not an EFI kext entry |

Before the graphics work, the GPU was exposed in a basic framebuffer mode with about 7–8 MB VRAM and severe desktop lag. After the work, System Information reported Iris Xe, 1536 MB dynamic VRAM and Metal 2. The desktop, display brightness and multiple display outputs worked on this machine.

**Security and scope:** use a separate test USB and keep an untouched known-good EFI and an OS/data backup. The graphics method changes system trust (the injector authorizes an additional signer) and requires reduced SIP settings. It is not a normal supported Apple configuration. Only install an anchor and package whose source and signer you deliberately trust. This is not a recommendation for a sensitive or production system. Do not disable AMFI globally or install arbitrary modified binaries.

## 2. Obtain the matching components

Acquire files from their upstream projects; this repository does not redistribute these dependencies:

- [Lilu](https://github.com/acidanthera/Lilu/releases)
- [WhateverXe 0.9.0 release](https://github.com/b00t0x/WhateverXe/releases/tag/0.9.0): use the RELEASE kext.
- [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor): obtain the matching build and bundled injector from upstream, or build from source (see section 3).
- [WhateverXe Graphics v0.4.6](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6): obtain the standard installer package, not the automatic-install asset.

Keep the recorded versions together for this experiment. Do not silently replace one component with a newer build or treat this version matrix as validated on a different machine or OS. Refer to [the graphics project's installation instructions](https://github.com/b00t0x/WhateverXe-Graphics) and [WhateverXe's configuration guidance](https://github.com/b00t0x/WhateverXe) for any changed requirements.

## 3. How AMFIAnchor was built on the MacBook Air

The maintainer built the Intel kext on an Apple Silicon Mac running Xcode. A matching upstream release can avoid this build; otherwise follow [AMFIAnchor's build documentation](https://github.com/b00t0x/AMFIAnchor/blob/main/CONTRIBUTING.md).

The exact AMFIAnchor source commit was not recorded in the terminal excerpt, so the following reproduces the build procedure and the recorded dependency revisions, not a bit-for-bit source lock. If the original clone still exists, run `git rev-parse HEAD` in it and pin that revision before rebuilding. A current upstream checkout may have a different version; stop if the resulting version is not the one intended for the test.

On the build Mac, with Xcode and Python 3 installed:

```bash
xcode-select -p

gpu=$(mktemp -d "$HOME/Desktop/T14-METAL-XXXXXX")
mkdir -p "$gpu/deps"

git clone https://github.com/b00t0x/AMFIAnchor.git "$gpu/AMFIAnchor"

lilu_rev=e4748cc081bf060302c7d3c44a643ce1d11b7e1d
sdk_rev=05094e5e88cec7caedbfb35e8449ed0db94bf95b

curl -fL --retry 3 "https://github.com/acidanthera/Lilu/archive/$lilu_rev.zip" -o "$gpu/deps/Lilu.zip"
ditto -x -k "$gpu/deps/Lilu.zip" "$gpu/deps"

curl -fL --retry 3 "https://github.com/acidanthera/MacKernelSDK/archive/$sdk_rev.zip" -o "$gpu/deps/MacKernelSDK.zip"
ditto -x -k "$gpu/deps/MacKernelSDK.zip" "$gpu/deps"

cd "$gpu/AMFIAnchor"
git rev-parse HEAD

python3 tools/build.py \
  --lilu "$gpu/deps/Lilu-$lilu_rev/Lilu" \
  --sdk "$gpu/deps/MacKernelSDK-$sdk_rev"

file build/Release/AMFIAnchor.kext/Contents/MacOS/AMFIAnchor
```

The recorded build returned version 0.1.2 and an x86_64 Mach-O kext. The injector is supplied in the same source tree under `Injectors/AMFIAnchorInjector.kext`. Use the matching injector rather than copying a random trust anchor. Save the dependency revisions, source revision and build manifest privately for reproduction.

## 4. Configure a copy of the EFI

Do this on a separate USB, never directly on the only working EFI. Keep the original personal SMBIOS in the private test copy. The public template in this repository already records the required entries; fill your own SMBIOS and obtain the matching kexts before using it.

Copy the four relevant bundles into `EFI/OC/Kexts`. In OpenCore's Kernel/Add, enable the following entries with their dependencies in this relative order. Other kexts may appear between them if their dependency requirements are fulfilled.

| BundlePath | ExecutablePath |
|---|---|
| Lilu.kext | Contents/MacOS/Lilu |
| AMFIAnchor.kext | Contents/MacOS/AMFIAnchor |
| AMFIAnchorInjector.kext | empty (codeless bundle) |
| WhateverXe.kext | Contents/MacOS/WhateverXe |

Each PlistPath is `Contents/Info.plist`. In the final Tahoe EFI, AMFIAnchor, its injector and WhateverXe are restricted to Darwin 20.0.0–25.99.99. Disable WhateverGreen; do not enable it concurrently with WhateverXe. Do not use an old AMFIPass modification alongside this configuration.

In the NVRAM Add dictionary for GUID `7C436110-AB2A-4BBB-A880-FE41995C9F82`:

- Retain the hardware-specific arguments from your known-good config. Remove the prior `-igfxvesa` framebuffer-only test flag.
- The two graphics-specific arguments used here are `-allow3d -disablegfxfirmware`.
- The recorded graphics workflow used `csr-active-config` of Data type, hex `03080000` (SIP mask 0x803); this lowers protections. It is required by the upstream package and is not a general-purpose SIP recommendation.
- The final template also has NVRAM deletion entries for updated boot arguments and SIP, so existing values can be replaced on boot. Do not reset all NVRAM arbitrarily.

On the tested T14 the iGPU DeviceProperties dictionary was empty: no fake device ID or framebuffer override was needed. SSDT-PNLF was present for brightness. DVMT and panel-specific settings may differ by machine; consult upstream guidance instead of applying extra patches blindly.

Check config syntax and use the matching OpenCore 1.0.8 validator; resolve errors before starting the test USB. Use the firmware boot menu to keep the original EFI available for recovery.

## 5. Boot the ThinkPad, check the anchor, install Graphics

First boot the existing target Tahoe installation with the prepared USB EFI. On the ThinkPad (not on the MacBook Air), run:

```bash
ioreg -r -c AMFIAnchor -l
kmutil showloaded | grep -Ei 'Lilu|AMFIAnchor|WhateverXe'
```

The maintainer saw AMFIAnchor 0.1.2, AnchorReady=1, InstallStatus=1, one loaded anchor and zero rejected anchors. Confirm the loaded provider is the matching trusted injector. Stop if the anchor fails to initialize or the provider is unexpected.

The separate WhateverXe Graphics installer is essential: merely adding WhateverXe.kext to EFI does not install the system-side graphics stack. If an older graphics patch modified the system volume, follow upstream restoration instructions before installing. Use the standard v0.4.6 package obtained from upstream, open it on the **ThinkPad's target macOS**, and follow the installer. Do not install it onto the build Mac or into EFI. The upstream standard package places its payload under /Library and rebuilds the auxiliary kernel collection; it does not modify EFI. The package itself is unsigned/not notarized, even though its graphics payload has the project's signatures. Do not bypass an unexpected trust or installation failure. Review the source and signer before proceeding.

Restart with the same test EFI when installation has completed successfully. If the installer reports an error, stop and inspect /var/log/install.log rather than restarting repeatedly.

## 6. Verify acceleration

On the ThinkPad:

```bash
system_profiler SPDisplaysDataType
kmutil showloaded | grep -Ei 'WhateverXe|AMFIAnchor|AppleIntelTGLCompat'
```

Recorded output (selected fields, personal display identifiers omitted):

```text
Chipset Model: Intel Iris Xe Graphics
Device ID: 0x46a6
VRAM (Dynamic, Max): 1536 MB
Metal Support: Metal 2
```

Confirm normal desktop redraw, internal display brightness, HDMI/USB-C display output, sleep and wake. If only 7–8 MB VRAM appears, do not treat the presence of a GPU name as evidence of acceleration: check the boot args, anchor and Graphics package installation before changing other settings.

Geekbench 7.1.2 reported a Metal device named Intel(R) TGL Unknown. The run recorded 684 with three validation failures (Face Tracking, Super Resolution, Particle Physics); 8 of 11 workload scores were nonzero. This is evidence of partial compute support, not a valid aggregate performance comparison and not proof of full Metal correctness. See [benchmarks](../benchmarks/README.md). Initial-login green artifacts were observed earlier; their latest status is not specifically established.

## 7. Recovery and further work

- If the test EFI does not boot, select the unchanged known-good EFI from the firmware boot menu. Switching EFI alone does not remove system-side installed graphics files.
- To remove the system-side package, follow the matching upstream [WhateverXe Graphics uninstall instructions](https://github.com/b00t0x/WhateverXe-Graphics); retain a system backup in case this is insufficient. Do not delete system kexts manually.
- The successful test used the existing Tahoe installation, not a fresh installation. Support for other macOS versions (including macOS 27), all Alder Lake machines, all video codecs and full Metal compute remains unverified.

## Краткая инструкция по-русски

1. Сохраните рабочую EFI и резервную копию macOS; все изменения выполняйте на отдельной флешке.
2. Возьмите из upstream Lilu, WhateverXe 0.9.0, AMFIAnchor 0.1.2, соответствующий AMFIAnchorInjector и стандартный Graphics 0.4.6. Раздел 3 показывает, как был собран AMFIAnchor на MacBook Air.
3. Добавьте четыре kext в EFI, сохраните порядок зависимостей из раздела 4, отключите WhateverGreen, уберите тестовый -igfxvesa. Два аргумента графики: -allow3d и -disablegfxfirmware. Сверьте настройки SIP и доверенного издателя с разделом 4; это эксперимент с ослабленной защитой, а не штатная конфигурация macOS.
4. Проверьте EFI через ocvalidate соответствующей версии, загрузите уже установленную Tahoe с флешки, проверьте AMFIAnchor через ioreg (раздел 5).
5. Установите именно системный пакет WhateverXe Graphics на ThinkPad, после успешной установки перезагрузитесь с этой EFI.
6. Проверьте system_profiler SPDisplaysDataType: ожидаются Iris Xe, 1536 МБ, Metal 2. Сверьте реальные функции и тесты — часть вычислительных нагрузок Metal на нашем ноутбуке не прошла проверку.

Документация описывает опыт одного ноутбука, не гарантирует полную поддержку Metal или других моделей и версий macOS.
