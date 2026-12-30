<h1 align="center">
  refugiOS - 你的数字庇护所与生存资料库
</h1>

<p align="center">
  <a href="README.md"><strong>🇪🇸 Leer en Español</strong></a> ·
  <a href="README.en.md"><strong>🇬🇧🇺🇸 Read this in English</strong></a>
</p>

<p align="center">
  <img src="media/logo/refugiOS.png" alt="refugiOS logo" width="200"><br />
  <img src="https://img.shields.io/badge/Status-Development-green.svg" alt="Project Status">
  <img src="https://img.shields.io/badge/Version-0.29-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/Paradigm-Offline_First-orange.svg" alt="Offline First">
  <img src="https://img.shields.io/badge/AI-Llamafile_(Local)-purple.svg" alt="Offline AI">
  <img src="https://img.shields.io/badge/Raspberry_Pi-Certified-red.svg" alt="Raspberry Pi">
</p>

> [!WARNING]
> **项目状态：** refugiOS 目前处于**首个 Beta 版本**。项目仍在积极开发中，还有许多工作要做：修复缺陷，以及实现路线图中详述的功能。

> [!IMPORTANT]
> **refugiOS 不是普通的 Linux 发行版。** 它不会安装到你的硬盘上，也不会替换你的操作系统。它是一个从 U 盘启动、完全自主运行的可移植系统，不会在宿主机上安装任何东西。你只需要一个 16 GB 或更大的 U 盘。

> [!NOTE]
> **关于语言：** 本文档由中文社区翻译。系统界面与官方详细文档目前仅提供西班牙语和英语；文档链接指向英文版。

## 什么是 refugiOS？

**refugiOS** 是一个可移植操作系统，专为在没有互联网的情况下使用而设计，适用于紧急状况或个人数字韧性需求。它装在一个 U 盘里，能在任何 64 位 PC（同时支持现代 UEFI 与传统 BIOS 双启动）或树莓派上启动，随身携带完整版维基百科、全球离线地图、私有本地 AI、加密的个人文件保险库以及生存指南——全部运行时不依赖任何服务器或云服务。

理念很简单：**今天在家准备好，断网时拿出来用。**

→ 完整介绍与使用体验见[愿景与用户体验](doc/Vision-and-User-Experience-EN.md)。

---

## 快速开始：下载预构建镜像

获得 refugiOS 最简单的方式是下载现成的镜像，写入 U 盘，然后启动：

### 1. 下载镜像

| 语言 | 下载 | 大小 |
| :--- | :--- | :--- |
| 🇬🇧🇺🇸 **英语** | [refugios-base-16G-en.img.zip](https://refugios.ganso.org/refugios-base-16G-en.img.zip) | 压缩后 2.9 GB（解压后 16 GB） |
| 🇪🇸 **西班牙语** | [refugios-base-16G-es.img.zip](https://refugios.ganso.org/refugios-base-16G-es.img.zip) | 压缩后 2.9 GB（解压后 16 GB） |

> **镜像最后更新：2026 年 10 月 25 日**（版本 0.27）。如果你在此日期之前下载过镜像，请重新下载，以获得全部缺陷修复、更新器、离线翻译器和新的知识库。

写入之前请先解压 `.zip`：Windows 上右键 → *全部解压缩*；Linux 或 macOS 上执行 `unzip refugios-base-16G-en.img.zip`。你会得到要写入 U 盘的 `.img` 文件。

> [!TIP]
> **确认下载完整。** 文件有好几个 GB，在不稳定的网络下可能被截断，而唯一的症状就是 U 盘无法启动。请把 [SHA256SUMS.txt](https://refugios.ganso.org/SHA256SUMS.txt) 下载到与 `.zip` 相同的目录，并在写入前校验：
>
> ```bash
> sha256sum --ignore-missing -c SHA256SUMS.txt   # Linux
> shasum -a 256 --ignore-missing -c SHA256SUMS.txt   # macOS
> ```
>
> Windows 上可在 PowerShell 执行：`Get-FileHash refugios-base-16G-en.img.zip -Algorithm SHA256`，再把结果与文件中对应行比对。结果必须显示 `OK` 或逐字一致；如果对不上，请重新下载 `.zip`。

你需要一个**至少 16 GB** 的 U 盘。首次启动时，系统分区会自动扩展到 U 盘的完整容量。

> [!NOTE]
> **为什么不提供完全预配置好的镜像？**
> 提供一个包含所有可能内容（带图片的完整维基百科、多个本地 AI 模型、世界地图等）的即用镜像，将需要超过 150 GB 的下载文件。因此官方分发的是**轻量的基础镜像**。它必须在有网络、非紧急的受控环境中进行配置。这样才能保证在真正的紧急状况来临时，你的设备里恰好装着真正需要的信息和资源。

### 2. 把镜像写入 U 盘

**Windows** —— 使用 [Rufus](https://rufus.ie/) 或 [balenaEtcher](https://etcher.balena.io/)：
1. 打开 Rufus，选择你的 U 盘和下载好的 `.img` 文件。
2. 确认分区方案为 **GPT**，目标系统为 **UEFI**。
3. 点击 **开始** 并等待完成。

**Linux** —— 用 `dd` 命令：
```bash
# 先用 lsblk 确认 /dev/sdX 就是你的 U 盘！
sudo dd if=refugios-base-16G-en.img of=/dev/sdX bs=4M status=progress conv=fsync
```

**macOS** —— 用 [balenaEtcher](https://etcher.balena.io/) 或 `dd`：
```bash
sudo dd if=refugios-base-16G-en.img of=/dev/diskN bs=4M
```

### 3. 从 U 盘启动

1. 把 U 盘接到任意 PC 上并开机。
2. 启动时按 **F12**、**F8** 或 **Esc**，选择 U 盘作为启动设备。
3. 系统会直接进入 XFCE 桌面，用户名为 `refugios`（无密码）。

### 4. 完成安装

> [!IMPORTANT]
> **整个初始配置（包括运行这个向导）必须在紧急状况发生之前、在有网络的受控环境中完成。** 所有步骤完成并确认系统正常后，你的设备才能 100% 离线运行。

桌面上有一个 **"Complete refugiOS installation"** 图标。双击它，按提示联网，向导会根据 U 盘的容量下载并安装全部内容。

也可以在终端里运行：
```bash
curl -fsSL https://raw.githubusercontent.com/Ganso/refugiOS/main/install.sh | bash
```

> [!TIP]
> 物理载体（U 盘、SSD、转接器）的选择会影响 refugiOS 的性能与寿命。购买前请先看[安装介质选择指南](doc/Choosing-Installation-Media-EN.md)。

---

## 其他安装方式

预构建镜像是最快、最简单的方式，但如果你需要，也可以用以下方式部署 refugiOS：

<details>
<summary><strong>💻 在 Xubuntu Live USB 上安装 refugiOS</strong></summary>

如果你希望以 Xubuntu ISO 为基础，可以制作一个带持久化的 live USB，再在上面安装 refugiOS。这种方式提供了另一种「不可变系统 + 持久化层」的双层方案。（说明：官方预构建镜像本身已原生支持 UEFI 与 Legacy BIOS）。

1. 下载 [Xubuntu Minimal](https://xubuntu.org/)，用 [Rufus](https://rufus.ie/) 或 [mkusb](https://help.ubuntu.com/community/mkusb) 制作持久化 U 盘。
2. 从该 U 盘启动并运行安装脚本：
   ```bash
   sudo apt install curl -y
   curl -fsSL https://raw.githubusercontent.com/Ganso/refugiOS/main/install.sh | bash
   ```

完整步骤见 **[Xubuntu 安装指南](doc/Xubuntu-Installation-EN.md)**。

</details>

<details>
<summary><strong>🍓 在树莓派上安装 refugiOS</strong></summary>

refugiOS 可在 Raspberry Pi 3B+ 及以上型号、配合 Raspberry Pi OS 使用：

1. 用 Raspberry Pi Imager 安装 [Raspberry Pi OS（64 位）](https://www.raspberrypi.com/documentation/computers/getting-started.html#raspberry-pi-imager)。
2. 启动后运行：
   ```bash
   sudo apt install curl -y
   curl -fsSL https://raw.githubusercontent.com/Ganso/refugiOS/main/install.sh | bash
   ```

安装器会识别 ARM 架构并自动调整全部配置。详见 **[树莓派安装指南](doc/Raspberry-Pi-Installation-EN.md)**。

</details>

<details>
<summary><strong>🛠️ 自己构建系统镜像</strong></summary>

如果你需要对基础镜像有完全控制，或者想批量制作多个相同的设备，可以用 Debian Trixie + XFCE 从零生成镜像：

```bash
sudo bash scripts/build_refugios.sh 16G
```

完整细节见 **[系统镜像构建指南](doc/System-Image-Build-EN.md)**。

</details>

---

## 在虚拟机里试用

如果你想在写入 U 盘之前先试用 refugiOS，可以用 QEMU 或 VirtualBox 启动任意镜像（预构建或自建的）：x86 架构（PC 与 Xubuntu）都可以；树莓派需要真实硬件。

```bash
# 用 QEMU 并开启 KVM 加速（Linux）
sudo qemu-system-x86_64 -enable-kvm -m 4G \
  -bios /usr/share/ovmf/OVMF.fd \
  -drive file=refugios-base-16G-en.img,format=raw
```

QEMU、VirtualBox 以及测试 Xubuntu 镜像的完整方法见 **[虚拟化指南](doc/Virtualization-Guide-EN.md)**。

---

## 主要功能

*   **⚡ 任意 PC 都能启动：** 插上 U 盘、开机，你的数字庇护所即可使用。宿主机上不安装任何东西。
*   **🍓 原生树莓派支持：** 在 Raspberry Pi 3B+ 上通过认证安装。
*   **📚 通用离线知识库：** 维基百科、医学百科、应急与生存指南、维修手册、能源、词典与书籍，按类别组织。
*   **🤖 私有 AI：** 完全本地运行、无需联网的助手。
*   **🗺️ 地图与 GPS 导航：** 用 Organic Maps 提供全球离线地图，安装器已内置最常用国家的地图。
*   **离线翻译器：** 基于 Firefox 神经模型，支持 40 多种语言。
*   **安全更新：** 一个图标即可更新书籍、地图、AI 与应用程序；在新版本通过验证之前不会删除旧版本。
*   **离线自检：** 一个图标即可在你需要之前检查书籍、AI、地图与保险库是否完整无损。
*   **🔒 加密文件保险库：** 专业级 LUKS 加密，保护敏感文档。
*   **🌐 适应你的语言：** 系统会自动配置为英语或西班牙语。

当前项目状态见 **[模块与路线图](doc/Modules-and-Roadmap-EN.md)**。

### 演示视频

<p align="center">
  <a href="https://www.youtube.com/watch?v=ZsVwWdWbtng">
    <img src="https://img.youtube.com/vi/ZsVwWdWbtng/maxresdefault.jpg" alt="refugiOS in action" width="800">
  </a>
  <br>
  <em>refugiOS 在 Ryzen 5500 上运行，从一块普通 3.2 版 U 盘启动</em>
</p>

---

## 详细文档

### 基础
*   **[愿景与用户体验](doc/Vision-and-User-Experience-EN.md)：** refugiOS 是什么，以及使用时可以期待什么。
*   **[方案对比](doc/Comparison-of-Solutions-EN.md)：** 为什么 refugiOS 与其他替代方案不同。
*   **[系统架构](doc/System-Architecture-EN.md)：** 关于 Linux 基础与性能的技术细节。

### 安装与配置
*   **[选择安装介质](doc/Choosing-Installation-Media-EN.md)：** 按预算决定买哪种 U 盘或 SSD。
*   **[虚拟化指南](doc/Virtualization-Guide-EN.md)：** 如何在虚拟机上测试 refugiOS（QEMU、VirtualBox）。
*   **[Xubuntu 安装](doc/Xubuntu-Installation-EN.md)：** 在 Xubuntu Live USB 上的替代安装方式。
*   **[树莓派安装](doc/Raspberry-Pi-Installation-EN.md)：** 树莓派专用指南。
*   **[系统镜像构建](doc/System-Image-Build-EN.md)：** 如何从零生成你自己的镜像。
*   **[兼容性列表](doc/Compatibility-EN.md)：** 经认证的发行版与硬件。

### 使用与维护
*   **[安全保险库](doc/Security-Vaults-EN.md)：** 个人文件加密如何运作。
*   **[设备克隆](doc/Cloning-Units-EN.md)：** 如何制作 U 盘的完全副本。
*   **[模块与路线图](doc/Modules-and-Roadmap-EN.md)：** 已可用与计划中的模块。

---

## 版本历史

### [0.29] - 2026-11-09

#### 修复
- **AI 助手直接给出回答，而不是卡在推理上：** 推理引擎默认启动时关闭推理。最小模型会把整个上下文耗在推理上、从不给出答案，无 GPU 的电脑上基础模型则要花数分钟；现在每个模型都能在数秒内作答。
- **更新器会同步刷新启动器：** *Update refugiOS* 也会替换已安装的脚本（AI、Kiwix、地图、保险库、自检）；若下载失败则保留旧版本。

### [0.28] - 2026-11-01

#### 移除
- **目录中移除 WikEM：** WikEM 的 ZIM 文件并未发布在 Kiwix 服务器上（上游抓取程序暂停），移除后避免了安装报错。WikiMed 与战地医学手册保留。

#### 修复
- **"找不到 ZIM 组件"提示：** 澄清了 `i18n.py` 中的字符串（"Could not find any published edition for..."），去掉了令人困惑的 "tracker" 措辞。

### [0.27] - 2026-10-25

#### 新增
- **集成更新器（*Update refugiOS*）：** 联网检查并以原子方式下载新版书籍、llamafile 引擎、AI 模型与地图区域；只有在新的内容完全校验通过后才会替换旧版本。
- **离线神经翻译器（LocalTranslate）：** 基于本地神经模型的独立、私密文本翻译，支持 40 多种语言。
- **分类知识库：** 面向健康/医学、生存/应急、实用指南/维修、书籍/文化的精选合集，入口在桌面上的 *Biblioteca refugiOS* 文件夹。
- **离线完整性自检（*Check refugiOS*）：** 离线诊断脚本，用加密校验和验证已安装的书籍、AI 模型、地图与保险库是否健康。
- **可验证下载：** Metalink 多镜像与 BitTorrent 下载，并带 SHA-256 完整性校验。

#### 修复
- **树莓派上的 Flatpak 支持：** 在 ARM64 上没有原生 APT 包时，通过 Flatpak 让 Organic Maps 与 LocalTranslate 可用。
- **移除 `light-locker`：** 消除无密码自动登录用户因空闲而被锁屏的意外情况。
- **空间估算修订：** 用真实磁盘镜像的实测数据替换原先的估算。

→ 完整细节见 [CHANGELOG.md](CHANGELOG.md)。

### [0.26] - 2026-09-10

#### 修复
- **干净的通用的启动：** 从基础镜像中移除专有 DKMS 模块——它们会导致虚拟机和非 NVIDIA 硬件停在 `Loading initial ramdisk`。
- **预装安装器工具：** 基础镜像内置 `dialog`、`aria2`、`jq`、`rsync` 等，避免离线启动安装器时失败。
- **按内存调整 AI 预设：** 内存不足 6 GB 的机器上，自动推荐会被限制为最小模型。

#### 新增
- **辅助安装 NVIDIA 驱动：** 交互式硬件检测，可选安装专有驱动以启用 CUDA 加速。

→ 完整细节见 [CHANGELOG.md](CHANGELOG.md)。

<details>
<summary><b>更早版本</b></summary>

### [0.25] - 2026-07-30
- 官方网站与下载：[https://refugios.ganso.org](https://refugios.ganso.org)。

### [0.24] - 2026-07-29
- 修复首次启动时分区自动扩展服务链接，并引入 `tests/verify_image.sh`。

### [0.23] - 2026-07-28
- 新增 [`media/`](media/README.md) 目录，包含截图与 `doc/` 下的测试文档。

### [0.22] - 2026-07-28
- 脚本关键重构：LUKS 口令确认、下载断点续传、开发者模式修复，以及自动化测试套件。

### [0.21] - 2026-06-30
- dialog 的 latin-1 清理（`sanitize_for_dialog`）与脚本可用性检查。

</details>

→ 完整版本历史见 [CHANGELOG.md](CHANGELOG.md)。

---

## 媒体素材

**[media/](media/README.md)** 目录汇集了项目的全部图形素材：

*   **[Logo](media/logo/)**：PNG、矢量 PDF 与 Illustrator 源文件，以及安装器使用的桌面壁纸。由 [Felipe Monge "PlayOnRetro"](https://x.com/PlayOnRetro) 设计；使用时请署名。
*   **[截图](media/screenshots/README.md)** —— 四十张主要应用的实际运行截图，西班牙语与英语两版，均取自真实系统。

---

## Star History

<a href="https://www.star-history.com/?repos=ganso%2Frefugios&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ganso/refugios&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ganso/refugios&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ganso/refugios&type=date&legend=top-left" />
 </picture>
</a>

---

## 致谢与来源

特别感谢 [Felipe Monge "PlayOnRetro"](https://x.com/PlayOnRetro) 设计 logo。

refugiOS 得以实现，离不开以下优秀开源项目的工作：
*   [Debian](https://www.debian.org/) 与 [Xubuntu](https://xubuntu.org/) 提供的操作系统基础。
*   [Raspberry Pi Foundation](https://www.raspberrypi.com/) 提供的硬件与 ARM 软件生态。
*   [Kiwix](https://www.kiwix.org/) 与 [Wikimedia Foundation](https://wikimediafoundation.org/) 提供的离线获取通用知识的能力。
*   [Mozilla Ocho](https://github.com/Mozilla-Ocho/llamafile) 提供的 Llamafile 推理引擎。
*   [HuggingFace](https://huggingface.co/) 与 [unsloth](https://huggingface.co/unsloth) 提供的优化后 AI 模型量化。
*   **Qwen3**（Alibaba-Qwen：0.6B、8B、14B）与 **Gemma-4**（Google：E4B、26B-A4B）语言模型。
*   [Organic Maps](https://organicmaps.app/) 与 [OpenStreetMap](https://www.openstreetmap.org/) 贡献者的离线地图。
*   [Aria2](https://aria2.github.io/) 的高效下载。
*   [Flatpak](https://flatpak.org/) 与 [Flathub](https://flathub.org/) 的现代应用分发。
*   [Cryptsetup / LUKS](https://gitlab.com/cryptsetup/cryptsetup) 的个人数据安全与加密。

---
*(refugiOS 是一个面向数字韧性的开源倡议。目前处于 Beta 阶段，我们正在寻找协作者来推进文档国际化，并按照[路线图](doc/Modules-and-Roadmap-EN.md)打磨用户体验。)*
