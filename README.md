# WinDroid OS 1.0

WinDroid OS 是一个 **Windows 10 风格桌面的 Linux 系统**（基于 Ubuntu 22.04 LTS，Linux 7.3 内核），开箱即用：既能运行 Windows 的 **.exe**，又能原生运行 Android 的 **.apk**，内置 **Firefox 浏览器**、**Win10 风格磁贴开始菜单**、**虚拟按键**与**驱动管理**。

> 本仓库只发布 **ISO 镜像**（见 Releases），不上传系统源码。

## 下载

前往 [Releases](../../releases) 下载：

| 文件 | 大小 | SHA256 |
| --- | --- | --- |
| `WinDroid-OS-1.0-amd64.iso` | 1.76 GB | `dff329b5649af5e347e1848e0997ed36b1fc860496998f6d969d9595ba334aae` |

校验（Windows）：`certutil -hashfile WinDroid-OS-1.0-amd64.iso SHA256`

## 内置能力

- **Win10 风格桌面**：底部任务栏（开始按钮 / 搜索框 / 固定应用 / 窗口按钮 / 虚拟按键 / 时间）、磁贴开始菜单（左侧“所有应用”列表 + 右侧大、小磁贴 + 电源菜单）、操作中心（快速操作 + 关机 / 重启）、桌面图标与右键菜单（新建 / 运行 EXE / 安装 APK / 终端）。
- **内置浏览器**：Firefox ESR 153 中文版，已做开箱默认设置。
- **运行 EXE**：Wine，双击 `.exe` 或在开始菜单选择“运行 EXE 程序…”。
- **运行 APK**：Waydroid（原生 Android 11 容器，**不是模拟器**），双击 `.apk` 安装运行；“Android 应用界面”可打开完整 Android 窗口。
- **虚拟按键**：任务栏右侧键盘图标一键开关，置顶半透明面板，向当前窗口注入 WASD / 方向键 / 回车 / 空格 / Esc / Tab，可用鼠标拖动。
- **驱动**：集成 Intel / AMD / NVIDIA 开源内核驱动、Mesa OpenGL、Mesa Vulkan（Intel / AMD / lavapipe）以及 VMware / VirtualBox / QEMU / Hyper-V 等虚拟显卡驱动；开始菜单 → **驱动管理** 可查看显卡与驱动状态，检测到 NVIDIA 显卡时可一键安装 NVIDIA 官方驱动（`nvidia-driver-535`，需联网）。
- **关于 Windows 显卡驱动**：Windows 的 `.inf / .sys` 驱动无法在 Linux 内核中加载。WinDroid 以 Linux 内核驱动 + Mesa/Vulkan 使用显卡硬件加速，Wine 运行 EXE 时通过 OpenGL / Vulkan 调用 GPU；NVIDIA 显卡可用官方 Linux 驱动获得对等性能。
- **鼠标指针修复**：默认光标主题切换为 whiteglass（完整 cursors 集），并设置 `XCURSOR_THEME` / `XCURSOR_SIZE` / Xresources。

## 启动与安装

1. **VMware**：新建虚拟机 → 选择“安装程序光盘映像文件”指向 ISO → 客户机系统选 **Ubuntu 64 位** → 内存 ≥ 4 GB、显存勾选“加速 3D 图形” → 开启虚拟机。若提示“客户机操作系统已禁用 CPU”：去掉“处理器 → 虚拟化 Intel VT-x/EPT”，或把兼容性设为 10.x 以下；也可在启动菜单选 `nomodeset` 安全图形模式。
2. **VirtualBox**：类型 Linux / 版本 Ubuntu (64-bit)，启用 3D 加速。
3. 启动后进入图形安装程序，按向导安装到硬盘（自动分区 + GRUB + 创建用户）；也可以点“暂不安装，直接体验 WinDroid 桌面”从 ISO 运行完整桌面。

## 系统信息

- 基座：Ubuntu 22.04.5 LTS（amd64）
- 内核：Linux 7.3（x86-64，带 Binder 驱动支持 Waydroid）
- 桌面：Xorg + Openbox + 自研 Win10 风格 Shell（PyQt5）
- 浏览器：Firefox ESR 153（zh-CN）
- 兼容层：Wine（EXE）、Waydroid / LineageOS 18.1（APK）

## 已知说明

- Waydroid、Wine 首次启动需要几十秒到一两分钟（初始化容器 / Wine 前缀）。
- 在虚拟机中体验 3D 加速请开启虚拟机的 3D 图形加速并分配足够显存。
- ISO 内置的“从本地硬盘启动”菜单项可在安装完成后直接从硬盘启动系统。
