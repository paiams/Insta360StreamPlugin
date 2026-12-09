# Insta360StreamPlugin

[English](README.md) | **한국어**

Windows용 Unity에서 Insta360 카메라의 듀얼 어안(Dual-Fisheye) H.264/H.265 영상을 하드웨어 가속 디코딩, D3D12/CUDA 제로카피 텍스처 업로드, GPU NV12→RGB 셰이더 변환 파이프라인으로 실시간 표시하는 플러그인입니다.

---

## 주요 기능

- **하드웨어 디코딩 자동 폴백**: FFmpeg 8.1 기반 `D3D12VA`, `CUDA (NVDEC)`, `D3D11VA`, 소프트웨어 디코딩을 순차 지원합니다.
- **Direct3D 12 제로카피 경로**: 별도 디코딩 참조 텍스처를 지원하는 환경에서는 `D3D12VA` 직접 복사를, NVIDIA GPU에서는 선택적 `CUDA–D3D12` 연동을 통해 CPU 스테이징 없이 Unity 텍스처로 복사합니다. (실행 시 드라이버의 `nvcuda.dll`을 동적 로드하며, 빌드에 CUDA Toolkit과 NPP는 필요하지 않습니다.)
- **NV12 셰이더 파이프라인**: 원본 해상도 `R8`(Y)과 절반 해상도 `RG16`(UV) 텍스처를 그대로 업로드해 하드웨어 NV12 및 소프트웨어 YUV420P 경로에서 `sws_scale` 호출을 제거했습니다.
- **색 공간 및 범위 자동 반영**: `FishEyeSkybox.shader`가 스트림에서 보고된 BT.709 / BT.601 / BT.2020 행렬과 Limited / Full 범위를 적용합니다.
- **안정적인 프레임 처리**: 스트림별 용량 제한 프레임 큐, 해상도 변경 시 텍스처 자동 교체, 복구 불가능한 GPU 복사 오류 시 해당 스트림만 CPU 업로드로 자동 전환하는 폴백을 제공합니다.

---

## 파이프라인 및 아키텍처

```mermaid
flowchart LR
    Cam["Insta360 Camera SDK 2.2.4<br/>(듀얼 H.264 / H.265)"] --> Dec["StreamDecoder (FFmpeg 8.1)<br/>HW 폴백 체인"]
    Dec --> Q["용량 제한 FrameQueue<br/>(전방 / 후방)"]
    Q --> Upload{"D3D12 제로카피?"}
    Upload -- "D3D12VA / CUDA 연동" --> GPU["GPU-to-GPU 직접 복사<br/>(CPU 스테이징 생략)"]
    Upload -- "폴백 / D3D11" --> CPU["CPU 스테이징 업로드"]
    GPU --> Tex["Unity 텍스처<br/>R8 (Y) + RG16 (UV) 또는 RGBA32"]
    CPU --> Tex
    Tex --> Shader["FishEyeSkybox.shader<br/>NV12 → RGB (BT.709/601/2020)"]
```

### 디코더 우선순위 및 제로카피 규칙

| 모드 / 설정 | 백엔드 시도 순서 |
|---|---|
| `Auto` + Direct3D 12 + `NV12` + `Enable Zero Copy` | `D3D12VA` → `CUDA` → `D3D11VA` → `Software` |
| 그 외 `Auto` 조합 | `CUDA` → `D3D12VA` → `D3D11VA` → `Software` |

- **D3D12VA 직접 복사**에는 별도 디코딩 참조 텍스처 지원이 필요합니다. 드라이버/어댑터가 이를 지원하지 않으면 `Auto` 모드는 다음으로 **CUDA**를 시도합니다.
- **CUDA–D3D12 연동**(`CUDA_INCLUDE_DIR`을 지정해 빌드한 경우)은 같은 GPU의 NVDEC에서 디코딩된 NV12 평면을 CPU 메모리를 거치지 않고 Unity D3D12 텍스처로 복사합니다.
- **런타임 안전 폴백**: 조건을 충족하지 않으면 CPU 스테이징 업로드를 사용합니다. 실행 중 영구적인 GPU 복사 오류가 발생하면 해당 스트림만 재시작 전까지 CPU 업로드로 전환되며, 다른 스트림은 기존 GPU 경로를 유지합니다.

### NV12 vs. RGBA 출력

- **NV12 (기본값)**: `R8`(원본 해상도 밝기)과 `RG16`(가로·세로 절반 UV) 텍스처를 업로드하고, `FishEyeSkybox.shader`에서 상하 반전 및 YUV→RGB 색 변환을 수행합니다.
- **RGBA (기존 경로)**: 인스펙터의 **Output Format**에서 `RGBA`를 선택하면 CPU 색 변환과 `RGBA32` 텍스처 경로를 사용합니다.

![Unity 6 Direct3D 12 FishEyeSkybox NV12 렌더링 프리뷰](docs/images/nv12-fisheye-preview.png)
*Unity 6(Direct3D 12, RTX 3080)에서 `USE_NV12`(BT.709 Limited Range)로 렌더링한 `Unlit/FishEyeSkybox` 프리뷰: 전방 반구 `+Z`(좌) 및 전방/후방 경계 블렌드 `+X`(우).*

---

## 빌드 및 실행

### 1. 사전 요구 사항
- Windows 10/11 (x64)
- Visual Studio 2022 (C++ 데스크톱 개발 도구 및 프로젝트의 Direct3D 12 NuGet 패키지 복원)
- [Insta360 Camera SDK 2.2.4](https://www.insta360.com/sdk/home)
- FFmpeg 8.1 LGPL 공유 빌드 (`x64`)
- Unity 6 (Direct3D 12 또는 Direct3D 11)

### 2. 외부 라이브러리 배치

아래 기본 경로에 배치하거나 해당 환경 변수를 지정합니다.

| 라이브러리 | 기본 경로 | 환경 변수 | 비고 |
|---|---|---|---|
| Insta360 Camera SDK 2.2.4 | `PluginSource/third_party/CameraSDK` | `INSTA360_SDK_DIR` | 플러그인 빌드 필수 |
| FFmpeg 8.1 LGPL shared | `PluginSource/third_party/ffmpeg` | `FFMPEG_DIR` | 플러그인 및 테스트 필수 |
| CUDA Driver API (`cuda.h`) | *(선택)* | `CUDA_INCLUDE_DIR` | 빌드 시 CUDA–D3D12 연동 활성화 (`nvcuda.dll` 동적 로드, CUDA Toolkit/NPP 불필요) |

### 3. 네이티브 플러그인 빌드 및 배포

1. `PluginSource/projects/VisualStudio2022/RenderingPlugin.sln`을 열고 **Release | x64**로 빌드합니다.
   - CUDA–D3D12 연동을 포함하려면 빌드 전에 `CUDA_INCLUDE_DIR`을 `cuda.h`가 있는 디렉터리로 지정합니다.
2. 아래 스크립트로 `RenderingPlugin.dll`과 런타임 DLL을 `UnityProject/Assets/Plugins/x86_64/`에 배치합니다.
   ```powershell
   .\PluginSource\scripts\deploy_plugins.ps1
   ```
3. *(선택)* `PluginSource/CMakeLists.txt`로 네이티브 테스트 하네스를 빌드·실행할 수 있습니다.
   - CUDA–D3D12 연동 검증을 필수로 하려면 `INSTA360_TEST_REQUIRE_CUDA_D3D12=1`을 지정합니다.

### 4. Unity 실행

1. Unity 6에서 `UnityProject`를 열고 `Assets/scene.unity`를 로드합니다.
2. 구체의 렌더러와 `_Insta360Plugin` 컴포넌트의 **Skybox Material**에 듀얼 어안 머티리얼(`FishEyeSkybox.shader`)이 연결되어 있는지 확인합니다.
3. 인스펙터에서 스트리밍 옵션을 설정합니다.

| 항목 | 기본값 | 설명 |
|---|---|---|
| `Enable Zero Copy` | `true` | D3D12 환경에서 D3D12VA / CUDA 제로카피 GPU 전송 우선 사용 |
| `Output Format` | `NV12` | `NV12`(GPU 셰이더 변환) 또는 `RGBA`(기존 CPU 변환) |
| `Preferred Backend` | `Auto` | `Auto`, `CUDA`, `D3D12VA`, `D3D11VA`, `Software` 중 선택 |
| `Width` / `Height` | `1280` × `1280` | 초기 텍스처 크기 (스트림 해상도 수신 시 자동 재할당) |
| `Video Resolution` | `10` | Camera SDK의 `ins_camera::VideoResolution` 열거형 숫자 값 |
| `Video Bitrate Mbps` | `80` | 목표 비트레이트 (`1`–`2047` Mbps) |
| `Enable Video Save` | `false` | 원본 스트림 녹화 (`Video File Path` 미입력 시 `Application.persistentDataPath` 사용) |

---

## 검증 결과 (RTX 3080)

**Windows x64 / NVIDIA GeForce RTX 3080 (드라이버 621.01) / FFmpeg 8.1** 환경에서 확인한 결과입니다.

- **네이티브 디코더·연동 테스트 (`Insta360DecoderTests.exe`)**: H.264(`1280×1280`, `1440×1440`) 및 HEVC(`1920×1080`)에서 **7/7 스위트 통과**. 듀얼 스트림 CUDA/NVDEC 디코딩, CUDA–D3D12 제로카피 Y·UV 픽셀 리드백(스트림당 3회 제출), CPU 스테이징 NV12 리드백, 한 스트림의 텍스처 형식 오류 시 CPU 폴백 복구와 다른 스트림의 CUDA 유지 동작을 확인했습니다. *(해당 드라이버/어댑터는 D3D12VA 별도 참조 텍스처 조건을 충족하지 않아 의도대로 CUDA로 폴백했습니다.)*
- **Unity 6 에디터 (6000.0.81f1, Direct3D 12)**: C#([insta360.cs](UnityProject/Assets/insta360.cs)) 및 셰이더([FishEyeSkybox.shader](UnityProject/Assets/FishEyeSkybox.shader)) 컴파일 오류 0건, 네이티브 플러그인(`RenderingPlugin.dll`, `CameraSDK.dll`, FFmpeg 8.1) 로드, 로그 콜백 전달 및 Play Mode 초기화·종료 정리를 확인했습니다.
- **GPU NV12 셰이더 정합성**: `Unlit/FishEyeSkybox`의 `USE_NV12` vs. `RGBA` 오프스크린 D3D12 렌더링(BT.709 Limited Range) 비교에서 전방(`+Z`)·후방(`-Z`) 방향 일치 및 8비트 양자화 오차 범위 내 색 정합성(**최대 채널 오차 `0.0039` = 1/255**)을 확인했습니다.
- **실물 카메라 검증 예정**: 실물 Insta360 카메라 USB 라이브 스트리밍 및 장시간 처리량은 카메라 연결 후 검증이 필요합니다.

---

## 향후 계획

- 렌즈 보정 및 스티칭 메타데이터 연동
- 자이로 기반 수평·자세 안정화
- 실시간 오디오 스트림 재생

---

## 라이선스

- **프로젝트 코드**: MIT 라이선스
- **Unity 예제 코드**: Unity Companion License
- **Insta360 Camera SDK**: Insta360 SDK 별도 이용 조건 적용
- **FFmpeg 공유 빌드**: LGPL — DLL 배포 시 라이선스 고지를 유지하고 LGPL 재배포 조건을 준수해야 합니다.
