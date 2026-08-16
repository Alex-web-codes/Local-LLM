# Uncensored Local Studio

A self-contained, offline desktop application and GUI for running local AI models: Stable Diffusion (Image Generation), LLMs (Text Chat), Whisper (Speech-to-Text), and Kokoro (Text-to-Speech). Supports hardware acceleration via CUDA, ROCm, Vulkan, Metal, and OpenVINO NPU across Windows, Linux, and macOS.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platforms: Windows | Linux | macOS](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-informational)](https://github.com/Alex-web-codes/Local-LLM)

[Setup & Demo Video](https://youtu.be/yeFvP3SWMak)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture & Workspaces](#architecture--workspaces)
- [Supported Models](#supported-models)
- [Directory Structure](#directory-structure)
- [Quick Start](#quick-start)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS](#macos)
- [Hardware Acceleration & Compatibility](#hardware-acceleration--compatibility)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Building From Source](#building-from-source)
- [License & Credits](#license--credits)

---

## Overview

**Uncensored Local Studio** is a privacy-first, offline workspace that executes generative AI models directly on local hardware without cloud API dependencies, telemetry, or account requirements.

It integrates four local engines into a unified studio interface:

1. **Image Generation (Stable Diffusion)**: Generate images using `.safetensors`, `.gguf`, or `.ckpt` weights via `stable-diffusion.cpp`.
2. **Text Chat (LLMs)**: Chat privately with open-source language models in GGUF format powered by `llama.cpp`.
3. **Speech-to-Text (Whisper)**: Transcribe voice recordings and speech input using `whisper.cpp`.
4. **Text-to-Speech (Kokoro TTS)**: Generate vocal audio output offline using the `Kokoro-82M` ONNX model.

---

## Key Features

- **100% Offline Execution**: Runs entirely on local hardware with zero network calls, cloud logging, or API keys.
- **Portable Architecture**: Bundled Node.js runtime and engine binaries execute without modifying global system environment variables.
- **Automatic Hardware Detection**: Configures CUDA (NVIDIA), ROCm (AMD), Vulkan (Cross-vendor), Metal (macOS), or OpenVINO (Intel NPU) backends based on host hardware.
- **Model Management**: Import local weights via file picker or download model checkpoints directly from Hugging Face URLs.
- **System Telemetry Monitoring**: Real-time tracking of CPU, System RAM, GPU, and VRAM utilization.
- **Local Asset Management**: Automatically saves output images alongside full generation parameters and metadata JSON files.

---

## Architecture & Workspaces

To optimize system memory consumption, text chat and image generation engines run in dedicated, mutually exclusive workspaces:

- **Image Generation Workspace**: Executes a dedicated `stable-diffusion.cpp` backend binary. Model weights are located in `app/models/`.
- **Text Chat Workspace**: Executes a portable `llama.cpp` server backend. GGUF model weights are located in `app/llm-models/`.
- **Speech Engine**: Runs a localized `whisper-cli` process for speech recognition.
- **Audio Output Engine**: Executes server-side `kokoro-js` for offline text-to-speech synthesis.

---

## Supported Models

### Image Generation Models

| Model Type | Supported | Target Directory | Notes |
| :--- | :--- | :--- | :--- |
| Stable Diffusion 1.5 | Yes | `app/models/` | Use `.safetensors` or `.ckpt` files. |
| SDXL Checkpoints | Yes | `app/models/` | Single-file SDXL checkpoints. Requires 8GB+ VRAM. |
| Single-file SD/SDXL GGUF | Limited | `app/models/` | Only complete single-file checkpoints are supported. |
| OpenVINO Image Models | Intel NPU only | `app/openvino-models/` | Download via Model Manager after running OpenVINO setup. |
| CoreML Image Models | Apple Silicon | `app/models/` | Requires macOS Apple Silicon and CoreML setup. |
| Multi-file Workflows (Flux, SD3, Wan) | No | N/A | Multi-file diffusion pipelines requiring separate text encoders are not supported as single-click loads. |

#### Pre-configured Models (Model Manager)

| Name | Filename | Format | Size | Recommended Use |
| :--- | :--- | :--- | :--- | :--- |
| Juggernaut XL v9 Lightning | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | High-detail photorealism. |
| DreamShaper XL Lightning | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | General SDXL rendering and artwork. |
| DreamShaper 8 | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | Low-memory, fast generation. |
| CyberRealistic V8 | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | Realistic SD 1.5 portraits. |
| Rev Animated | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | Illustration and stylized output. |
| LCM DreamShaper OpenVINO | `OpenVINO/LCM_Dreamshaper_v7-fp16-ov` | OpenVINO | 2.7 GB | Intel Core Ultra NPU testing. |

### Text, Speech, and TTS Models

| Engine | Supported Files | Target Directory | Notes |
| :--- | :--- | :--- | :--- |
| Text Chat | GGUF models (`.gguf`) | `app/llm-models/` | Single-file GGUF chat/instruct models. Vision models require matching `mmproj`. |
| Speech Recognition | GGML models (`.bin`) | `app/speech-models/` | Official `whisper.cpp` model files. |
| Text-to-Speech | ONNX manifests & assets | `app/tts-models/` | Configured via built-in Kokoro setup. |

---

## Directory Structure

```text
Uncensored-Local-Studio/
├── windows.bat                # Windows Launcher
├── linux.sh                   # Linux Launcher
├── mac.sh                     # macOS Launcher
├── LICENSE                    # MIT License
├── .gitignore                 # Version control exclusions
├── README.md                  # Project documentation
├── scripts/
│   ├── setup/                 # Platform installers and backend setup scripts
│   ├── reset/                 # Environment repair & cache cleanup scripts
│   ├── server/                # Express server and backend process manager
│   ├── workers/               # Local worker processes
│   ├── build/                 # Source compilation scripts
│   └── config/                # Backend catalog definitions
└── app/
    ├── frontend/              # Web UI source (Vite + React)
    ├── models/                # Image model weights (.safetensors, .gguf, .ckpt)
    ├── llm-models/            # Text model weights (.gguf)
    └── outputs/               # Saved images and metadata
```

---

## Quick Start

### Windows

1. Double-click `windows.bat` in the project root.
   - On initial launch, the script configures portable Node.js runtime and backend binaries.
2. Place `.safetensors` or `.gguf` model files into `app/models/` or `app/llm-models/` (or download via Model Manager in the UI).
3. Access the studio at `http://localhost:1420`.

### Linux

1. Grant execution permissions:
   ```bash
   chmod +x linux.sh
   ```
2. Run launcher:
   ```bash
   ./linux.sh
   ```
   - **NVIDIA GPU**: Select CUDA backend when prompted.
   - **AMD GPU (ROCm)**: Run `./linux.sh --max-perf` for ROCm acceleration.
   - **Intel NPU**: Run `./linux.sh --setup-openvino` for Intel NPU support.
3. Access the studio at `http://localhost:1420`.

### macOS

1. Grant execution permissions:
   ```bash
   chmod +x mac.sh
   ```
2. Run launcher:
   ```bash
   ./mac.sh
   ```
   - Optimized for **Apple Silicon (M1/M2/M3/M4)** using Metal acceleration.
3. Access the studio at `http://localhost:1420`.

---

## Hardware Acceleration & Compatibility

### Windows Matrix

| Vendor | Backend | Acceleration | Notes |
| :--- | :--- | :--- | :--- |
| NVIDIA | CUDA | Hardware | Uses CUDA 12 backend binaries (`sd-cuda.exe`). |
| AMD | Vulkan | Hardware | Uses Vulkan API binaries (`sd-vulkan.exe`). |
| Intel Arc | Vulkan | Hardware | Uses Vulkan API binaries (`sd-vulkan.exe`). |
| CPU Only | Host CPU | Threaded CPU | Fallback multi-threaded CPU execution. |

### Linux Matrix

| Vendor | Backend | Fallback | Notes |
| :--- | :--- | :--- | :--- |
| NVIDIA | CUDA | Vulkan / CPU | Auto-detects driver. Compiles CUDA if needed. |
| AMD | ROCm | Vulkan | Uses ROCm when host drivers are installed. |
| Intel Arc | Vulkan | CPU | Standard Vulkan execution. |
| Intel NPU | OpenVINO | CPU | Requires Intel Linux NPU drivers and Linux Kernel 6.6+. |

### macOS Matrix

| Hardware | Backend | Notes |
| :--- | :--- | :--- |
| Apple Silicon | Metal | Native Apple Silicon GPU acceleration. |

---

## Troubleshooting & FAQ

**Environment Reset**  
Run `scripts/reset/reset.ps1` (Windows) or `scripts/reset/reset.sh` (Linux/macOS) to clear cached build artifacts and repair dependencies without deleting models or generated output files.

**Port Conflicts**  
The web UI runs on port `1420`. The backend process manager binds to port `8080` by default and falls back to an open system port if `8080` is in use.

**Linux GLIBC Mismatch (`GLIBC_2.38 not found`)**  
Prebuilt Linux binaries require `glibc 2.38+` (Ubuntu 24.04+). On older Linux distributions, build the backends from source using the instructions below.

---

## Building From Source

Automated source builds can be initiated using `scripts/build/build_from_source.sh`.

### System Requirements
- C++17 compiler (`g++` / `clang++`), `cmake`, `make` or `ninja`, `git`.
- NVIDIA CUDA Toolkit for CUDA build.
- Vulkan SDK & `glslc` for Vulkan build.
- Apple Command Line Tools / Xcode for Metal build.

### Build Steps

```bash
# 1. Clone upstream repository
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. Configure target backend
# CPU
cmake .. -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# CUDA
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. Compile
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. Copy binary to project folder
cp bin/sd /path/to/Uncensored-Local-Studio/app/backend/linux/<backend>/sd-vulkan
```

---

## License & Credits

- **License**: Released under the [MIT License](LICENSE).
- **Maintainer**: Alex M
- **Original Author**: Tech Jarves
- **Bundled Engines**: Incorporates [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) (MIT License), [llama.cpp](https://github.com/ggerganov/llama.cpp) (MIT License), and [whisper.cpp](https://github.com/ggerganov/whisper.cpp) (MIT License).
