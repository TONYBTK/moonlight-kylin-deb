# Moonlight for 银河麒麟 V10 / 统信 UOS 20

<p align="center">
  <b>中文</b> · <a href="#english">English</a>
</p>

> 面向银河麒麟 V10 / 统信 UOS 20（amd64 / 兆芯平台）的 **Moonlight 串流客户端免编译安装包**，下载即装，无需处理依赖。
>
> Self-contained **Moonlight game-streaming client** for Kylin V10 / UOS 20 (amd64 / Zhaoxin platforms) — download, install, and play. No dependency handling required.

---

## ⬇️ 快速下载 / Quick Download

| 项目 / Item | 内容 / Value |
|---|---|
| **当前版本 / Version** | Moonlight Qt `6.2.0-2kylin` |
| **平台 / Platform** | amd64（含兆芯 ZX-E C-960 硬解支持） |
| **安装包 / Package** | `moonlight-qt_6.2.0-2kylin_amd64.deb`（约 146 MB） |

**[📥 点击下载安装包 / Download the .deb package](https://github.com/TONYBTK/moonlight-kylin-deb/releases/download/v6.2.0-2kylin/moonlight-qt_6.2.0-2kylin_amd64.deb)**

> 也可前往 [Releases 页面](https://github.com/TONYBTK/moonlight-kylin-deb/releases) 查看全部版本与更新说明。
> You can also visit the [Releases page](https://github.com/TONYBTK/moonlight-kylin-deb/releases) for all versions and changelogs.

---

## ✨ 特性 / Features

- **🧩 自包含运行时封装**：内置 Qt6 / FFmpeg / SDL2-SDL3 运行时及 `bubblewrap` 沙盒封装，无需升级系统 glibc；
  Self-contained runtime: bundled Qt6 / FFmpeg / SDL2-SDL3 and `bubblewrap` sandbox — no system glibc upgrade required.
- **🔧 X11 剪贴板闪退修复**：修复部分桌面环境下 SDL3 X11 剪贴板 `XGetAtomName` 返回 `NULL` 引起的 `strlen`/`stpcpy` 闪退问题（`libstrlen_guard.so`）；
  Fixed clipboard crash: guards against SDL3 X11 clipboard `strlen`/`stpcpy` crashes when `XGetAtomName` returns `NULL` (`libstrlen_guard.so`).
- **⚡ 兆芯硬件解码支持**：在银河麒麟 V10 兆芯 ZX-E C-960 平台自动启用宿主机 VA-API 硬件解码（`zx_drv_video.so`）；
  Zhaoxin hardware decoding: auto-enables host VA-API decoding on Kylin V10 with ZX-E C-960 (`zx_drv_video.so`).
- **🛠️ 安装脚本自动适配**：自动配置 `user.max_user_namespaces`（当小于 1000 时）、生成桌面快捷方式，并尝试设置 KySec 校验状态。
  Auto-adapting installer: configures `user.max_user_namespaces` when below 1000, creates desktop shortcuts, and attempts KySec validation setup.

---

## 🚀 安装 / Installation

### 中文

**方法一：终端一键安装**

```bash
wget https://github.com/TONYBTK/moonlight-kylin-deb/releases/download/v6.2.0-2kylin/moonlight-qt_6.2.0-2kylin_amd64.deb
sudo apt update && sudo apt install -y ./moonlight-qt_6.2.0-2kylin_amd64.deb
```

**方法二：浏览器下载后安装**

点击上方 [快速下载](#️-快速下载--quick-download) 链接保存 `.deb` 文件，然后：

```bash
sudo apt install -y ./moonlight-qt_6.2.0-2kylin_amd64.deb
```

或直接在文件管理器中双击 `.deb` 文件，使用系统软件包安装器打开。

> ⚠️ **安全拦截提示**：若银河麒麟 / 统信安全中心拦截未签名 `.deb` 包，请在安全中心或安装弹窗中允许后重试，或按系统提示放行运行。

### English

**Option 1: one-liner in terminal**

```bash
wget https://github.com/TONYBTK/moonlight-kylin-deb/releases/download/v6.2.0-2kylin/moonlight-qt_6.2.0-2kylin_amd64.deb
sudo apt update && sudo apt install -y ./moonlight-qt_6.2.0-2kylin_amd64.deb
```

**Option 2: download then install**

Download the `.deb` via the [Quick Download](#️-快速下载--quick-download) link above, then:

```bash
sudo apt install -y ./moonlight-qt_6.2.0-2kylin_amd64.deb
```

Or simply double-click the `.deb` in your file manager to install with the system package installer.

> ⚠️ **Security notice**: If Kylin / UOS Security Center blocks the unsigned `.deb`, allow it in the Security Center or the install prompt, then retry.

---

## 🖼️ 截图 / Screenshots

<!-- TODO: 在此添加运行截图，例如:
![Moonlight 主界面](screenshots/main.png)
![串流中](screenshots/streaming.png)
-->

<!-- TODO: Add screenshots here, e.g.:
![Moonlight main window](screenshots/main.png)
![Streaming](screenshots/streaming.png)
-->

---

## ❓ 常见问题 / FAQ

<details>
<summary><b>中文</b></summary>

- **Q: 安装时提示依赖错误？** 本包自包含运行时，正常情况下无需额外依赖。若安全中心拦截，请先放行再安装。
- **Q: 支持哪些显卡的硬件解码？** 兆芯 ZX-E C-960 平台自动启用 VA-API 硬解；其他平台请确认宿主机 VA-API 驱动可用。
- **Q: 如何配对主机？** 与官方 Moonlight 相同：确保 GameStream 主机（GeForce Experience / Sunshine）与客户端在同一网络，客户端会自动发现主机。

</details>

<details>
<summary><b>English</b></summary>

- **Q: Dependency errors during install?** The package is self-contained and normally needs no extra dependencies. If the Security Center blocks it, allow it first.
- **Q: Which GPUs get hardware decoding?** VA-API decoding is auto-enabled on Zhaoxin ZX-E C-960; on other platforms ensure host VA-API drivers are available.
- **Q: How do I pair with a host?** Same as official Moonlight: run GameStream host (GeForce Experience / Sunshine) on the same network and it will be auto-discovered.

</details>

---

## 🙏 致谢 / Credits

- [moonlight-stream/moonlight-qt](https://github.com/moonlight-stream/moonlight-qt) — 原项目 / Upstream project
- [moonlight-stream.org](https://moonlight-stream.org)

本仓库的封装与兼容性补丁遵循原项目开源协议 **GPLv3**。
This packaging and its compatibility patches are licensed under the upstream **GPLv3** license.

## 📄 许可证 / License

GPL-3.0 (详见上游项目 / see upstream project)
