# Xcode 27 System Info

Snapshot taken 2026-12-15 (GMT) on the local machine used for the Xcode 27 check.

## OS

| Field | Value |
|---|---|
| Product | macOS |
| Version | 27.2 |
| Build | 26B123 |
| Kernel | Darwin 27.2.0 (arm64) |
| Architecture | arm64 |

Source: `sw_vers`, `uname -m`

## RAM

| Field | Value |
|---|---|
| Memory | 14 GB |
| Exact bytes (`hw.memsize`) | 15032385536 bytes |
| Exact size | 14.00 GiB (15.03 GB) |

Source: `sysctl -n hw.memsize`, `system_profiler SPHardwareDataType`

## CPU / GPU (VPU)

| Field | Value |
|---|---|
| Machine | Apple Virtual Machine 1 (`VirtualMac2,1`) |
| Chip / CPU | Apple M4 Pro (Virtual) |
| Total cores | 6 |
| GPU / VPU | AppleParavirtGPU — paravirtualized GPU (`paravirtualizedgraphics,gpu`) |
| Metal plugin | AppleParavirtGPUMetalIOGPUFamily |

Notes:

- `system_profiler SPDisplaysDataType` returned no discrete display adapter entry for this VM.
- `ioreg` reports `AppleParavirtGPU` with Metal plugin `AppleParavirtGPUMetalIOGPUFamily`.
- No separate VPU device was reported; the GPU above is the paravirtualized graphics device.

Source: `system_profiler SPHardwareDataType`, `ioreg`

## Xcode

Selected developer directory: `/Applications/Xcode_27.app/Contents/Developer`

| Install | Version | Build |
|---|---|---|
| `/Applications/Xcode_27.app` (selected) | Xcode 27.0 | 27A266a |
| `/Applications/Xcode.app` | Xcode 27.0 | 27A266a |
| `/Applications/Xcode_27.1.app` | Xcode 27.1 | 27A9275 |
| `/Applications/Xcode_27.2.app` | Xcode 27.2 | 27B52 |

Source: `xcodebuild -version`, `xcode-select -p`

## Toolchain (selected Xcode 27.0)

| Tool | Version |
|---|---|
| Apple Swift | 6.4 (swiftlang-6.4.0.34.1, clang-2100.3.34.1) |
| Swift target | arm64-apple-macosx27.2.0 |
| Apple clang | 21.0.0 (clang-2100.3.34.2) |
| clang target | arm64-apple-darwin27.2.0 |

Source: `swift --version`, `clang --version`

## Commands used

```sh
sw_vers
uname -a && uname -m
sysctl -n hw.memsize
sysctl -n machdep.cpu.brand_string
system_profiler SPHardwareDataType
system_profiler SPDisplaysDataType
xcodebuild -version
xcode-select -p
swift --version
clang --version
```
