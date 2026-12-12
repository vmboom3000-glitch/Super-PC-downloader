# Super PC Downloader

<sub>Super PC Downloader is a joke hardware upgrade suite. It doesn't actually download physical CPUs, GPUs, RAM, or hard drives — made for fun and retro-tech nostalgia.</sub>

**Super PC Downloader** is a complete all-in-one console utility bundle that lets you download virtual processors, graphics cards, high-speed memory, and storage drives directly over next-gen (and ultra-legacy) transfer protocols.

Inspired by [daniel071/ramDownloader](https://github.com).

---

## 📦 Included Utilities

| Utility | Executable | Description | Supported Protocols |
| :--- | :--- | :--- | :--- |
| **CPU Downloader** | `DownloadCPU.exe` | Download up to 24 virtual cores, L3 cache, and extreme clock speeds. | `openCPU 3.2` (Stable)<br>`openCPU 4.0 (alpha)` *(50/50 meltdown risk)*<br>`CloudSilicon v3.0` (Legacy) |
| **GPU Downloader** | `DownloadGPU.exe` | Upgrade your VRAM up to 96 GB, unlock Ray-Tracing, or summon the legendary 2016 **3dfx Voodoo 9 7000**. | `openGPU 2.4` (Stable)<br>`openGPU 3.0 (alpha)` *(50/50 artifact risk)*<br>`CloudVRAM v1.9` (Legacy)<br>`AGP-DialUp v0.4` *(1998 56k Modem - Guaranteed Crash)* |
| **Xdisk Downloader** | `Xdisk.exe` | Choose any custom capacity in GB and mount virtual **M.2 SSD**, **SATA SSD**, **IDE HDD**, or **SATA HDD** drives (`X:\`). | `superDisk 8.3.4 (stable)`<br>`backDisk 2.1 (legacy)` *(137 GB LBA barrier & no M.2 support)* |
| **RAM Downloader** | `freeRAM.exe` | Download extra gigabytes of high-speed memory using the CloudRAM protocol. | `CloudRAM v2.0` |

---

## 💻 Supported Platforms & Roadmap

### ✅ Available Now (Windows 64-bit)
- **Windows `amd64` (x86_64)** — `super pc downloader (amd64)` (Windows 7 / 8 / 10 / 11 x64)
- **Windows `arm64` (AArch64)** — `super pc downloader (arm64)` (Windows on ARM / Snapdragon / QEMU ARM64)

### 🚧 Coming Soon (Roadmap)
- [ ] **Windows `x86` (32-bit)** — `super pc downloader (x86)` for legacy 32-bit Windows systems
- [ ] **Linux (`x86_64` & `aarch64`)** — Native ELF binaries with ANSI terminal colors

---

## 🚀 Installation & Usage

1. Download the bundle archive for your CPU architecture (`amd64` or `arm64`) from the **Releases** page.
2. Extract the archive to any folder.
3. Double-click any `.exe` file (`DownloadCPU.exe`, `DownloadGPU.exe`, `Xdisk.exe`, or `freeRAM.exe`) to launch the interactive console wizard.

> **Note:** All Windows binaries are statically linked (`-static`) and require zero external DLLs or runtimes.

---

## 🛠️ Building from Source

All source files are located in the `source.code/` directory.

### Windows `amd64` (MinGW / w64devkit)
```bash
g++ source.code/DownloadCPU.cpp -o DownloadCPU.exe -static
g++ source.code/DownloadGPU.cpp -o DownloadGPU.exe -static
g++ source.code/Xdisk.cpp -o Xdisk.exe -static
g++ source.code/freeRAM.cpp -o freeRAM.exe -static
```

### Windows `arm64` (llvm-mingw)
```bash
aarch64-w64-mingw32-g++ source.code/DownloadCPU.cpp -o DownloadCPU.exe -static
aarch64-w64-mingw32-g++ source.code/DownloadGPU.cpp -o DownloadGPU.exe -static
aarch64-w64-mingw32-g++ source.code/Xdisk.cpp -o Xdisk.exe -static
aarch64-w64-mingw32-g++ source.code/freeRAM.cpp -o freeRAM.exe -static
```

---

## ⚠️ Disclaimer
This software is purely satirical. If `openCPU 4.0 (alpha)`, `openGPU 3.0 (alpha)`, `AGP-DialUp v0.4`, or `backDisk 2.1 (legacy)` triggers a virtual Blue Screen of Death (BSOD), simply press **Enter** to recover your hardware.
