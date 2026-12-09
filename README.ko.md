<div align="center">

# Insta360StreamPlugin

**Windows용 Unity에서 Insta360 듀얼 어안 H.264/H.265 영상을 저지연으로 실시간 스트리밍하는 네이티브 플러그인**

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square)](#요구-사항)
[![Graphics](https://img.shields.io/badge/Direct3D-12%20%7C%2011-5C2D91?style=flat-square)](#아키텍처)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-8.1%20LGPL-007808?style=flat-square)](#요구-사항)
[![Unity](https://img.shields.io/badge/Unity-6000.0%2B-000000?style=flat-square)](#빠른-시작)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](#라이선스)

[English](README.md) · **한국어**

[주요 기능](#주요-기능) · [아키텍처](#아키텍처) · [빠른 시작](#빠른-시작) · [인스펙터 설정](#인스펙터-설정) · [테스트 및 검증](#테스트-및-검증) · [로드맵](#로드맵)

</div>

---

## 주요 기능

- **하드웨어 디코딩 자동 폴백** — FFmpeg 8.1 기반으로 듀얼 H.264/H.265 스트림을 `D3D12VA`, `CUDA (NVDEC)`, `D3D11VA`, `Software` 순으로 자동 폴백 디코딩합니다.
- **Direct3D 12 제로카피 업로드** — 별도 디코딩 참조 텍스처를 지원하는 환경에서는 `D3D12VA` 직접 복사를, NVIDIA GPU에서는 선택적 `CUDA–D3D12` 연동을 지원합니다. (실행 시 드라이버의 `nvcuda.dll`을 동적 로드하며 빌드에 CUDA Toolkit/NPP가 필요하지 않습니다.)
- **GPU NV12 셰이더 파이프라인** — 원본 해상도 `R8`(Y)과 절반 해상도 `RG16`(UV) 텍스처를 직접 업로드해 하드웨어 NV12 및 소프트웨어 YUV420P 경로에서 `sws_scale`을 생략합니다.
- **색 공간 및 범위 자동 반영** — `FishEyeSkybox.shader`가 스트림에서 보고된 BT.709, BT.601, BT.2020 행렬과 Limited/Full 범위를 적용해 RGB로 변환합니다.
- **안전한 런타임 폴백** — 스트림별 용량 제한 프레임 큐, 해상도 변경 시 텍스처 자동 교체, 복구 불가능한 GPU 복사 오류 시 해당 스트림만 CPU 스테이징으로 전환하는 폴백을 제공합니다.

---

## 아키텍처

```mermaid
flowchart LR
    Cam["Insta360 카메라<br/>(Camera SDK 2.2.4)"] -->|듀얼 H.264 / H.265| Dec["StreamDecoder<br/>(FFmpeg 8.1 HW 폴백)"]
    Dec --> Q["용량 제한 FrameQueue<br/>(전방 / 후방)"]
    Q --> Mode{"D3D12 제로카피?"}
    Mode -- "D3D12VA / CUDA 연동" --> GPU["GPU-to-GPU 직접 복사<br/>(CPU 스테이징 생략)"]
    Mode -- "폴백 / D3D11" --> CPU["CPU 스테이징 업로드"]
    GPU --> Tex["Unity 텍스처<br/>R8 (Y) + RG16 (UV) / RGBA32"]
    CPU --> Tex
    Tex --> Shader["FishEyeSkybox.shader<br/>NV12 → RGB (BT.709 / 601 / 2020)"]
```

### 백엔드 우선순위 및 폴백 규칙

| 모드 / 설정 | 백엔드 시도 순서 |
|---|---|
| `Auto` + D3D12 + `NV12` + `Enable Zero Copy` | `D3D12VA` → `CUDA` → `D3D11VA` → `Software` |
| 그 외 `Auto` 조합 | `CUDA` → `D3D12VA` → `D3D11VA` → `Software` |

- **D3D12VA 직접 복사**에는 별도 디코딩 참조 텍스처 지원이 필요합니다. 어댑터/드라이버가 이를 지원하지 않으면 `Auto` 모드는 다음으로 **CUDA**를 시도합니다.
- **CUDA–D3D12 연동**(`CUDA_INCLUDE_DIR`을 지정해 빌드한 경우)은 같은 GPU의 NVDEC NV12 평면을 CPU 메모리를 거치지 않고 Unity D3D12 텍스처로 복사합니다.
- **스트림별 장애 격리**: 영구적인 GPU 복사 오류가 발생하면 해당 스트림만 재시작 전까지 CPU 업로드로 전환되며, 다른 스트림은 GPU 경로를 유지합니다.

---

## 요구 사항

| 항목 | 버전 / 설명 |
|---|---|
| OS | Windows 10 / 11 (`x64`) |
| 컴파일러 | Visual Studio 2022 C++ 데스크톱 개발 도구 (Direct3D 12 NuGet 패키지 복원 필요) |
| Unity | Unity 6 (`6000.0+`), Direct3D 12(권장) 또는 Direct3D 11 |
| Insta360 Camera SDK | `2.2.4` — `PluginSource/third_party/CameraSDK`에 배치하거나 `INSTA360_SDK_DIR` 지정 |
| FFmpeg | `8.1` LGPL 공유 빌드 (`x64`) — `PluginSource/third_party/ffmpeg`에 배치하거나 `FFMPEG_DIR` 지정 |
| CUDA Driver 헤더 *(선택)* | `cuda.h`가 있는 디렉터리를 `CUDA_INCLUDE_DIR`로 지정 (실행 시 NVIDIA 드라이버의 `nvcuda.dll` 로드, CUDA Toolkit/NPP 불필요) |

---

## 빠른 시작

### 1. 네이티브 플러그인 빌드

```powershell
# (선택) 빌드 시 CUDA-D3D12 제로카피 연동 활성화
$env:CUDA_INCLUDE_DIR = "C:\path\to\cuda\include"

# (선택) 기본 third_party 경로 대신 사용자 경로 지정
$env:INSTA360_SDK_DIR = "C:\path\to\CameraSDK"
$env:FFMPEG_DIR       = "C:\path\to\ffmpeg-8.1-lgpl-shared"
```

`PluginSource/projects/VisualStudio2022/RenderingPlugin.sln`을 열고 **Release | x64**로 빌드합니다.

### 2. Unity 프로젝트에 런타임 DLL 배포

```powershell
.\PluginSource\scripts\deploy_plugins.ps1
```

`RenderingPlugin.dll`, `CameraSDK.dll`, FFmpeg 8.1 공유 DLL이 `UnityProject/Assets/Plugins/x86_64/`로 복사됩니다.

### 3. Unity에서 실행

1. Unity 6에서 `UnityProject`를 열고 `Assets/scene.unity`를 로드합니다.
2. 구체의 렌더러와 `_Insta360Plugin`의 **Skybox Material**에 `InstaSkyboxExquirect.mat`(`Unlit/FishEyeSkybox`)이 연결되어 있는지 확인합니다.
3. Insta360 카메라를 USB로 연결한 뒤 **Play**를 누릅니다.

---

## 인스펙터 설정

[`UnityProject/Assets/insta360.cs`](UnityProject/Assets/insta360.cs)에 노출된 인스펙터 옵션입니다.

| 항목 | 기본값 | 설명 |
|---|---|---|
| `Enable Zero Copy` | `true` | Direct3D 12에서 D3D12VA / CUDA 제로카피 GPU 전송 우선 사용 |
| `Output Format` | `NV12` | `NV12`(GPU 셰이더 변환, `sws_scale` 생략) 또는 `RGBA`(기존 CPU 변환 경로) |
| `Preferred Backend` | `Auto` | `Auto`, `CUDA`, `D3D12VA`, `D3D11VA`, `Software` 중 선택 |
| `Width` / `Height` | `1280` × `1280` | 초기 텍스처 크기 (스트림 해상도 수신 시 자동 재할당) |
| `Video Resolution` | `10` | Camera SDK의 `ins_camera::VideoResolution` 열거형 숫자 값 |
| `Video Bitrate Mbps` | `80` | 목표 비트레이트 (`1`–`2047` Mbps) |
| `Enable Video Save` | `false` | 원본 스트림 녹화 (`Video File Path` 미입력 시 `Application.persistentDataPath` 사용) |

---

## 프로젝트 구조

```text
Insta360StreamPlugin/
├── PluginSource/
│   ├── CMakeLists.txt                  # 네이티브 CMake 테스트 하네스
│   ├── projects/VisualStudio2022/      # RenderingPlugin.sln / .vcxproj
│   ├── scripts/deploy_plugins.ps1      # 빌드된 DLL 및 런타임 의존성 배포 스크립트
│   ├── source/
│   │   ├── Insta360.cpp                # Camera SDK 세션 및 스트림 브리지
│   │   ├── StreamDecoder.h/.cpp        # FFmpeg HW 폴백, D3D12VA 및 CUDA 연동
│   │   ├── FrameQueue.h                # 용량 제한 스트림별 프레임 큐 및 풀
│   │   ├── RenderAPI_D3D12.cpp         # D3D12 제로카피 및 Fence 기반 업로드
│   │   ├── RenderAPI_D3D11.cpp         # D3D11 업로드 백엔드
│   │   ├── RenderingPlugin.cpp         # Unity 네이티브 플러그인 진입점 및 렌더 이벤트
│   │   └── PluginLog.h/.cpp            # 재진입 안전 네이티브 → Unity 로그 콜백
│   └── tests/test_runner.cpp           # 7개 스위트 네이티브 디코더·GPU 리드백 테스트
└── UnityProject/
    └── Assets/
        ├── insta360.cs                 # Unity MonoBehaviour 및 P/Invoke 바인딩
        ├── FishEyeSkybox.shader        # 듀얼 어안 NV12→RGB 및 RGBA 스카이박스 셰이더
        └── scene.unity                 # 듀얼 어안 구체 예제 씬
```

---

## 테스트 및 검증

### 네이티브 테스트 하네스 실행

```powershell
cmake -S PluginSource -B build-tests -A x64
cmake --build build-tests --config Release

# (선택) CUDA-D3D12 연동을 필수 검증 항목으로 지정
$env:INSTA360_TEST_REQUIRE_CUDA_D3D12 = "1"
.\build-tests\Release\Insta360DecoderTests.exe --dll PluginSource\build\x64\Release\RenderingPlugin.dll
```

<details>
<summary><strong>RTX 3080 검증 리포트 (네이티브 7/7 + Unity 6 D3D12)</strong></summary>

**Windows x64 · NVIDIA GeForce RTX 3080 (드라이버 621.01) · FFmpeg 8.1 · Unity 6000.0.81f1 (Direct3D 12)** 기준:

- **네이티브 테스트 (`Insta360DecoderTests.exe`)**: H.264(`1280×1280`, `1440×1440`) 및 HEVC(`1920×1080`)에서 **7/7 스위트 통과**. 듀얼 스트림 CUDA/NVDEC 디코딩, CUDA–D3D12 제로카피 Y·UV 픽셀 리드백(스트림당 3회 제출), CPU 스테이징 NV12 리드백, 한 스트림의 텍스처 형식 오류 시 CPU 폴백 복구와 다른 스트림의 CUDA 유지 동작을 검증했습니다. *(해당 어댑터/드라이버는 D3D12VA 별도 참조 텍스처 조건을 충족하지 않아 설계대로 CUDA로 폴백했습니다.)*
- **Unity 6 에디터 (Direct3D 12)**: C# 및 셰이더 컴파일 오류·경고 `0`건, 네이티브 플러그인(`RenderingPlugin.dll`, `CameraSDK.dll`, FFmpeg 8.1) 로드, 로그 콜백 전달 및 Play Mode 초기화·종료 정리를 확인했습니다.
- **NV12 셰이더 GPU 정합성**: `Unlit/FishEyeSkybox`의 `USE_NV12` vs. `RGBA` 오프스크린 D3D12 렌더링(BT.709 Limited Range) 비교에서 전방(`+Z`)·후방(`-Z`) 방향 일치 및 8비트 양자화 오차 범위 내 색 정합성(**최대 채널 오차 `0.0039` = 1/255**)을 확인했습니다.
- **실물 카메라 검증 예정**: 실물 Insta360 카메라 USB 라이브 스트리밍 및 장시간 처리량은 카메라 연결 후 검증이 필요합니다.

</details>

---

## 로드맵

- [x] 하드웨어 디코더 자동 폴백 체인 (`D3D12VA` / `CUDA` / `D3D11VA` / `Software`)
- [x] Direct3D 12 제로카피 업로드 경로 (`D3D12VA` 및 `CUDA–D3D12` 연동)
- [x] GPU NV12→RGB 셰이더 파이프라인 (`BT.709` / `BT.601` / `BT.2020`, Limited & Full 범위)
- [ ] 렌즈 보정 및 스티칭 메타데이터 연동
- [ ] 자이로 기반 수평·자세 안정화
- [ ] 실시간 오디오 스트림 재생

---

## 라이선스

| 구성 요소 | 라이선스 |
|---|---|
| 프로젝트 소스 코드 | [MIT License](LICENSE) |
| Unity 네이티브 플러그인 예제 코드 | Unity Companion License |
| Insta360 Camera SDK | Insta360 SDK 별도 이용 조건 적용 |
| FFmpeg 공유 라이브러리 | LGPL — DLL 배포 시 라이선스 고지를 유지하고 LGPL 재배포 조건을 준수해야 합니다. |
