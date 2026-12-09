<div align="center">

# Insta360StreamPlugin

**Low-latency dual-fisheye H.264/H.265 live streaming from Insta360 cameras into Unity on Windows**

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square)](#requirements)
[![Graphics](https://img.shields.io/badge/Direct3D-12%20%7C%2011-5C2D91?style=flat-square)](#architecture)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-8.1%20LGPL-007808?style=flat-square)](#requirements)
[![Unity](https://img.shields.io/badge/Unity-6000.0%2B-000000?style=flat-square)](#quick-start)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](#license)

**English** · [한국어](README.ko.md)

[Features](#features) · [Architecture](#architecture) · [Quick Start](#quick-start) · [Configuration](#configuration) · [Testing](#testing--validation) · [Roadmap](#roadmap)

</div>

---

## Features

- **Hardware-Accelerated Decoding with Automatic Fallback** — Decodes dual H.264/H.265 streams via FFmpeg 8.1 across `D3D12VA`, `CUDA (NVDEC)`, `D3D11VA`, and `Software` backends.
- **Direct3D 12 Zero-Copy Uploads** — Supports GPU-to-GPU copies via `D3D12VA` (when separate decode reference textures are supported) and optional `CUDA–D3D12` interop (`nvcuda.dll` loaded dynamically at runtime; no CUDA Toolkit or NPP required).
- **GPU NV12 Shader Pipeline** — Uploads native `R8` (luma) + `RG16` (half-res chroma) textures directly to Unity, bypassing `sws_scale` on hardware NV12 and software YUV420P paths.
- **Color-Space & Range Aware** — `FishEyeSkybox.shader` converts NV12 to RGB using the stream's reported BT.709, BT.601, or BT.2020 matrix and Limited/Full range.
- **Production-Safe Runtime Fallback** — Bounded per-stream queues, dynamic texture reallocation on resolution changes, and automatic per-stream fallback to CPU staging on permanent GPU copy failures.

---

## Architecture

```mermaid
flowchart LR
    Cam["Insta360 Camera<br/>(Camera SDK 2.2.4)"] -->|Dual H.264 / H.265| Dec["StreamDecoder<br/>(FFmpeg 8.1 HW Fallback)"]
    Dec --> Q["Bounded FrameQueue<br/>(Front / Back)"]
    Q --> Mode{"D3D12 Zero Copy?"}
    Mode -- "D3D12VA / CUDA Interop" --> GPU["GPU-to-GPU Copy<br/>(Zero CPU Staging)"]
    Mode -- "Fallback / D3D11" --> CPU["CPU-Staged Upload"]
    GPU --> Tex["Unity Textures<br/>R8 (Y) + RG16 (UV) / RGBA32"]
    CPU --> Tex
    Tex --> Shader["FishEyeSkybox.shader<br/>NV12 → RGB (BT.709 / 601 / 2020)"]
```

### Backend Priority & Fallback Rules

| Mode / Configuration | Backend Resolution Order |
|---|---|
| `Auto` + D3D12 + `NV12` + `Enable Zero Copy` | `D3D12VA` → `CUDA` → `D3D11VA` → `Software` |
| Other `Auto` configurations | `CUDA` → `D3D12VA` → `D3D11VA` → `Software` |

- **D3D12VA direct copy** requires separate decode reference textures. If unsupported by the adapter/driver, `Auto` falls through to **CUDA**.
- **CUDA–D3D12 interop** (enabled at build time via `CUDA_INCLUDE_DIR`) copies NVDEC NV12 planes on the same adapter directly into Unity D3D12 textures without CPU staging.
- **Per-stream fault isolation**: If an unrecoverable GPU copy error occurs, only the affected stream switches to CPU staging until restart while the sibling stream continues on the GPU path.

---

## Requirements

| Component | Version / Notes |
|---|---|
| OS | Windows 10 / 11 (`x64`) |
| Compiler | Visual Studio 2022 with C++ desktop workload (restore the D3D12 NuGet package) |
| Unity | Unity 6 (`6000.0+`), Direct3D 12 (recommended) or Direct3D 11 |
| Insta360 Camera SDK | `2.2.4` — place in `PluginSource/third_party/CameraSDK` or set `INSTA360_SDK_DIR` |
| FFmpeg | `8.1` LGPL shared (`x64`) — place in `PluginSource/third_party/ffmpeg` or set `FFMPEG_DIR` |
| CUDA Driver Header *(optional)* | Directory containing `cuda.h` via `CUDA_INCLUDE_DIR` (runtime loads `nvcuda.dll` from the NVIDIA driver; no CUDA Toolkit/NPP needed) |

---

## Quick Start

### 1. Build the Native Plugin

```powershell
# Optional: enable CUDA-D3D12 zero-copy interop at build time
$env:CUDA_INCLUDE_DIR = "C:\path\to\cuda\include"

# Optional: override default third_party paths
$env:INSTA360_SDK_DIR = "C:\path\to\CameraSDK"
$env:FFMPEG_DIR       = "C:\path\to\ffmpeg-8.1-lgpl-shared"
```

Open `PluginSource/projects/VisualStudio2022/RenderingPlugin.sln` and build **Release | x64**.

### 2. Deploy Runtime Libraries to Unity

```powershell
.\PluginSource\scripts\deploy_plugins.ps1
```

This copies `RenderingPlugin.dll`, `CameraSDK.dll`, and the FFmpeg 8.1 shared DLLs into `UnityProject/Assets/Plugins/x86_64/`.

### 3. Open and Run in Unity

1. Open `UnityProject` in Unity 6 and load `Assets/scene.unity`.
2. Ensure `InstaSkyboxExquirect.mat` (`Unlit/FishEyeSkybox`) is assigned to both the sphere renderer and `_Insta360Plugin`'s **Skybox Material** field.
3. Connect an Insta360 camera via USB and press **Play**.

---

## Configuration

Inspector fields exposed on [`UnityProject/Assets/insta360.cs`](UnityProject/Assets/insta360.cs):

| Property | Default | Description |
|---|---|---|
| `Enable Zero Copy` | `true` | Prefer D3D12VA / CUDA zero-copy GPU transfers on Direct3D 12 |
| `Output Format` | `NV12` | `NV12` (GPU shader conversion, bypasses `sws_scale`) or `RGBA` (legacy CPU path) |
| `Preferred Backend` | `Auto` | `Auto`, `CUDA`, `D3D12VA`, `D3D11VA`, or `Software` |
| `Width` / `Height` | `1280` × `1280` | Initial texture dimensions (auto-resized when decoded dimensions arrive) |
| `Video Resolution` | `10` | Numeric `ins_camera::VideoResolution` enum value from Camera SDK |
| `Video Bitrate Mbps` | `80` | Target bitrate (`1`–`2047` Mbps) |
| `Enable Video Save` | `false` | Record raw stream to disk (`Video File Path` defaults to `Application.persistentDataPath`) |

---

## Project Structure

```text
Insta360StreamPlugin/
├── PluginSource/
│   ├── CMakeLists.txt                  # Native CMake test harness
│   ├── projects/VisualStudio2022/      # RenderingPlugin.sln / .vcxproj
│   ├── scripts/deploy_plugins.ps1      # Copies built DLLs & runtime deps to Unity
│   ├── source/
│   │   ├── Insta360.cpp                # Camera SDK session & stream bridge
│   │   ├── StreamDecoder.h/.cpp        # FFmpeg HW fallback, D3D12VA & CUDA interop
│   │   ├── FrameQueue.h                # Bounded per-stream frame queue & pool
│   │   ├── RenderAPI_D3D12.cpp         # D3D12 zero-copy & fence-tracked uploads
│   │   ├── RenderAPI_D3D11.cpp         # D3D11 upload backend
│   │   ├── RenderingPlugin.cpp         # Unity native plugin entry & render event
│   │   └── PluginLog.h/.cpp            # Re-entrant safe native → Unity log callback
│   └── tests/test_runner.cpp           # 7-suite native decoder & GPU readback tests
└── UnityProject/
    └── Assets/
        ├── insta360.cs                 # Unity MonoBehaviour & P/Invoke bindings
        ├── FishEyeSkybox.shader        # Dual-fisheye NV12→RGB & RGBA skybox shader
        └── scene.unity                 # Sample dual-fisheye sphere scene
```

---

## Testing & Validation

### Running the Native Test Harness

```powershell
cmake -S PluginSource -B build-tests -A x64
cmake --build build-tests --config Release

# Optional: fail if CUDA-D3D12 interop is unavailable
$env:INSTA360_TEST_REQUIRE_CUDA_D3D12 = "1"
.\build-tests\Release\Insta360DecoderTests.exe --dll PluginSource\build\x64\Release\RenderingPlugin.dll
```

<details>
<summary><strong>RTX 3080 Verification Report (Native 7/7 + Unity 6 D3D12)</strong></summary>

Tested on **Windows x64 · NVIDIA GeForce RTX 3080 (driver 621.01) · FFmpeg 8.1 · Unity 6000.0.81f1 (Direct3D 12)**:

- **Native Harness (`Insta360DecoderTests.exe`)**: **7/7 suites passed** across H.264 (`1280×1280`, `1440×1440`) and HEVC (`1920×1080`). Verified dual-stream CUDA/NVDEC decoding, CUDA–D3D12 zero-copy Y/UV pixel readback (3 submissions/stream), CPU-staged NV12 readback, and per-stream CPU fallback recovery while the sibling stream stayed on CUDA interop. *(D3D12VA separate reference texture requirement was not met by this adapter/driver, so `Auto` fell through to CUDA as designed.)*
- **Unity 6 Editor (Direct3D 12)**: Verified clean C# and shader compilation (`0` errors/warnings), native plugin (`RenderingPlugin.dll`, `CameraSDK.dll`, FFmpeg 8.1) loading, log callback routing, and Play Mode startup/cleanup lifecycle.
- **NV12 Shader GPU Parity**: Offscreen D3D12 render comparison (`USE_NV12` vs. `RGBA`, BT.709 Limited Range) confirmed matching Front (`+Z`) and Back (`-Z`) orientation and color accuracy within 8-bit quantization precision (**max channel diff `0.0039` = 1/255**).
- **Pending Hardware Verification**: Sustained throughput and live USB streaming with a physical Insta360 camera remain to be verified with hardware attached.

</details>

---

## Roadmap

- [x] Hardware decoder fallback chain (`D3D12VA` / `CUDA` / `D3D11VA` / `Software`)
- [x] Direct3D 12 zero-copy upload path (`D3D12VA` & `CUDA–D3D12` interop)
- [x] GPU NV12-to-RGB shader pipeline (`BT.709` / `BT.601` / `BT.2020`, Limited & Full range)
- [ ] Lens calibration & stitching metadata integration
- [ ] Gyro-based horizon / orientation stabilization
- [ ] Live audio stream playback

---

## License

| Component | License |
|---|---|
| Project source code | [MIT License](LICENSE) |
| Unity native plugin template code | Unity Companion License |
| Insta360 Camera SDK | Subject to Insta360 SDK terms |
| FFmpeg shared libraries | LGPL — preserve notices and comply with LGPL redistribution terms when shipping DLLs |
