# Insta360StreamPlugin

**English** | [한국어](README.ko.md)

Stream dual-fisheye H.264/H.265 video from an Insta360 camera into Unity on Windows with hardware-accelerated decoding, D3D12/CUDA zero-copy texture uploads, and GPU NV12-to-RGB shader conversion.

---

## Features

- **Hardware-accelerated decoding with automatic fallback**: `D3D12VA`, `CUDA (NVDEC)`, `D3D11VA`, and software decoding via FFmpeg 8.1.
- **Zero-copy GPU texture path (Direct3D 12)**: Direct GPU copy for D3D12VA (when separate decode reference textures are supported) and optional CUDA–D3D12 interop (`nvcuda.dll` loaded dynamically at runtime; no CUDA Toolkit or NPP required to build).
- **NV12 shader pipeline**: Uploads full-resolution `R8` luma and half-resolution `RG16` interleaved chroma directly to Unity, bypassing `sws_scale` on hardware NV12 and software YUV420P paths.
- **Color-space & range aware**: `FishEyeSkybox.shader` applies the stream's reported BT.709, BT.601, or BT.2020 matrix and Limited/Full range.
- **Resilient frame delivery**: Bounded per-stream frame queues, dynamic texture resizing on resolution changes, and automatic per-stream fallback to CPU staging on permanent GPU copy failures.

---

## Pipeline & Architecture

```mermaid
flowchart LR
    Cam["Insta360 Camera SDK 2.2.4<br/>(Dual H.264 / H.265)"] --> Dec["StreamDecoder (FFmpeg 8.1)<br/>HW Fallback Chain"]
    Dec --> Q["Bounded FrameQueue<br/>(Front / Back)"]
    Q --> Upload{"D3D12 Zero Copy?"}
    Upload -- "D3D12VA / CUDA Interop" --> GPU["GPU-to-GPU Copy<br/>(No CPU Staging)"]
    Upload -- "Fallback / D3D11" --> CPU["CPU-Staged Upload"]
    GPU --> Tex["Unity Textures<br/>R8 (Y) + RG16 (UV) or RGBA32"]
    CPU --> Tex
    Tex --> Shader["FishEyeSkybox.shader<br/>NV12 → RGB (BT.709/601/2020)"]
```

### Decoder Priority & Zero-Copy Rules

| Mode / Configuration | Backend Priority |
|---|---|
| `Auto` + Direct3D 12 + `NV12` + `Enable Zero Copy` | `D3D12VA` → `CUDA` → `D3D11VA` → `Software` |
| Other `Auto` configurations | `CUDA` → `D3D12VA` → `D3D11VA` → `Software` |

- **D3D12VA direct copy** requires separate decode reference textures. If unsupported by the driver/adapter, `Auto` falls through to **CUDA**.
- **CUDA–D3D12 interop** (when built with `CUDA_INCLUDE_DIR`) copies NV12 planes decoded by NVDEC on the same adapter directly into Unity D3D12 textures without CPU staging.
- **Fallback safety**: Unsupported configurations use CPU-staged uploads. If a permanent GPU copy error occurs at runtime, the affected stream automatically switches to CPU staging until restart while the other stream stays unaffected.

### NV12 vs. RGBA Output

- **NV12 (Default)**: Uploads `R8` (full-resolution Y) and `RG16` (half-resolution UV). `FishEyeSkybox.shader` vertically flips the image and converts YUV to RGB using the reported color matrix and range.
- **RGBA (Legacy)**: Select `RGBA` under **Output Format** in the Inspector to use CPU color conversion and `RGBA32` textures.

![Unity 6 Direct3D 12 FishEyeSkybox NV12 Preview](docs/images/nv12-fisheye-preview.png)
*Dual-fisheye `Unlit/FishEyeSkybox` rendered in Unity 6 (Direct3D 12, RTX 3080) with `USE_NV12` (BT.709 Limited Range): Front hemisphere `+Z` (left) and Front/Back seam blend `+X` (right).*

---

## Build & Setup

### 1. Prerequisites
- Windows 10/11 (x64)
- Visual Studio 2022 with C++ desktop workload (restore the project's Direct3D 12 NuGet package)
- [Insta360 Camera SDK 2.2.4](https://www.insta360.com/sdk/home)
- FFmpeg 8.1 LGPL shared build (`x64`)
- Unity 6 (Direct3D 12 or Direct3D 11)

### 2. Third-Party Dependencies

Place dependencies in the default directories or set the corresponding environment variables:

| Dependency | Default Path | Environment Variable | Notes |
|---|---|---|---|
| Insta360 Camera SDK 2.2.4 | `PluginSource/third_party/CameraSDK` | `INSTA360_SDK_DIR` | Required for plugin build |
| FFmpeg 8.1 LGPL shared | `PluginSource/third_party/ffmpeg` | `FFMPEG_DIR` | Required for plugin & tests |
| CUDA Driver API (`cuda.h`) | *(optional)* | `CUDA_INCLUDE_DIR` | Enables CUDA–D3D12 interop at build time (`nvcuda.dll` loaded at runtime; no CUDA Toolkit/NPP needed) |

### 3. Build & Deploy Native Plugin

1. Open `PluginSource/projects/VisualStudio2022/RenderingPlugin.sln` and build **Release | x64**.
   - To enable CUDA–D3D12 interop, set `CUDA_INCLUDE_DIR` to the directory containing `cuda.h` before building.
2. Deploy `RenderingPlugin.dll` and runtime DLLs into `UnityProject/Assets/Plugins/x86_64/`:
   ```powershell
   .\PluginSource\scripts\deploy_plugins.ps1
   ```
3. *(Optional)* Build and run the native CMake test harness (`PluginSource/CMakeLists.txt`):
   - Set `INSTA360_TEST_REQUIRE_CUDA_D3D12=1` to require CUDA–D3D12 interop coverage during test execution.

### 4. Run in Unity

1. Open `UnityProject` in Unity 6 and load `Assets/scene.unity`.
2. Verify the dual-fisheye material (`FishEyeSkybox.shader`) is assigned to both the sphere renderer and the `insta360` component's **Skybox Material** field.
3. Configure the Inspector properties on `_Insta360Plugin`:

| Property | Default | Description |
|---|---|---|
| `Enable Zero Copy` | `true` | Prefer D3D12VA / CUDA zero-copy GPU texture transfers on D3D12 |
| `Output Format` | `NV12` | `NV12` (GPU shader conversion) or `RGBA` (legacy CPU conversion) |
| `Preferred Backend` | `Auto` | `Auto`, `CUDA`, `D3D12VA`, `D3D11VA`, or `Software` |
| `Width` / `Height` | `1280` × `1280` | Initial texture dimensions (auto-resized when stream dimensions arrive) |
| `Video Resolution` | `10` | Numeric `ins_camera::VideoResolution` enum value from Camera SDK |
| `Video Bitrate Mbps` | `80` | Target stream bitrate (`1`–`2047` Mbps) |
| `Enable Video Save` | `false` | Record raw stream to disk (`Video File Path` defaults to `Application.persistentDataPath`) |

---

## Validation Summary (RTX 3080)

Tested on **Windows x64 / NVIDIA GeForce RTX 3080 (driver 621.01) / FFmpeg 8.1**:

- **Native Decoder & Interop Harness (`Insta360DecoderTests.exe`)**: **7/7 suites passed** across H.264 (`1280×1280`, `1440×1440`) and HEVC (`1920×1080`). Verified CUDA/NVDEC dual-stream decoding, CUDA–D3D12 zero-copy Y/UV pixel readback (3 submissions per stream), CPU-staged NV12 readback, and per-stream CPU fallback recovery while the sibling stream maintained CUDA interop. *(D3D12VA separate reference texture requirement was not met by this adapter/driver, so `Auto` fell through to CUDA as designed.)*
- **Unity 6 Editor (6000.0.81f1, Direct3D 12)**: Verified clean C# (`insta360.cs`) and shader (`FishEyeSkybox.shader`) compilation, native plugin (`RenderingPlugin.dll`, `CameraSDK.dll`, FFmpeg 8.1) loading, log callback routing, and Play Mode startup/cleanup lifecycle.
- **GPU NV12 Shader Parity**: Offscreen D3D12 render verification of `Unlit/FishEyeSkybox` (`USE_NV12` vs. `RGBA`, BT.709 Limited Range) confirmed matching Front (`+Z`) and Back (`-Z`) orientation and color accuracy within 8-bit quantization precision (**max channel diff `0.0039` = 1/255**).
- **Pending Physical Camera Verification**: Sustained live throughput and end-to-end USB live streaming from a physical Insta360 camera remain to be verified with hardware attached.

---

## Roadmap

- Lens calibration and stitching metadata integration
- Gyro-based horizon / orientation stabilization
- Live audio stream playback

---

## Licenses

- **Project code**: MIT License
- **Unity sample code**: Unity Companion License
- **Insta360 Camera SDK**: Subject to Insta360 SDK license terms
- **FFmpeg shared build**: LGPL — preserve notices and comply with LGPL redistribution terms when shipping DLLs
