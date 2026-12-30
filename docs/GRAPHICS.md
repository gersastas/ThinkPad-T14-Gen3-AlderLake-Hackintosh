# Graphics

Intel Iris Xe 8086:46A6. The EFI config contains enabled WhateverXe 0.9.0, Lilu 1.7.3, AMFIAnchor 0.1.2 and AMFIAnchorInjector 1.0.0; WhateverGreen is disabled. No injected iGPU properties are present in DeviceProperties/Add.

The prior successful workflow used the separate WhateverXe Graphics 0.4.6 package (not contained in the supplied EFI, so its currently installed package version is not independently verified). The 2026-12-30 runtime report additionally confirms AppleIntelTGLCompat 0.8.1, absent from EFI Kernel/Add. Upstream [payload source documentation](https://github.com/b00t0x/WhateverXe-Graphics/blob/main/docs/SOURCES.md) identifies this version as the graphics package's provider. The matching package must be installed into the target macOS, not merely copied into EFI. Upstream: https://github.com/b00t0x/WhateverXe and https://github.com/b00t0x/WhateverXe-Graphics.

The owner reported a working internal panel with proper brightness and Metal, multiple displays through HDMI/USB-C and working hotplug. Initially, standalone eDP showed only 8 MB VRAM and no Metal; a later cold boot was reported to work. Do not generalize this result to all models. Previously observed green login artifacts need retesting.

Geekbench detects the compute device as Intel(R) TGL Unknown. Three zero-scored workloads demonstrate incomplete compute correctness, not a lack of all acceleration. See ../benchmarks/README.md. The specific cause has not been established.
