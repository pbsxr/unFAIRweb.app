# Build baseline (not yet validated)

Chromium 150.0.7871.46; ungoogled-chromium-macos tag 150.0.7871.46-1.1.
Target: Intel x86_64, macOS 12.0. Local Clang 22.1.8 smoke test passed with SDK 13.1. Upstream minimum SDK 15; official branded SDK 26.5. Separate SDK integration and linker/tool compatibility remain open.

Candidate GN settings (not a complete or tested args.gn):

```gn
target_cpu = "x64"
mac_deployment_target = "12.0"
mac_min_system_version = "12.0"
use_system_xcode = true
is_chrome_branded = false
clang_base_path = "/opt/local/libexec/llvm-22"
clang_use_chrome_plugins = false
```

Do not lower SDK checks merely to bypass configuration. Do not publish SDKs or toolchain binaries. Review codec settings before distribution.
