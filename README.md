# WinDroid OS 1.0

WinDroid OS 是一个 **Windows 10 风格桌面的 Linux 系统**（基于 Ubuntu 22.04 LTS，Linux 7.3 内核），
开箱即用：既能运行 Windows 的 **.exe**，又能原生运行 Android 的 **.apk**，内置 **Firefox 浏览器**、
**Win10 风格开始菜单**、**虚拟按键**与**驱动管理**。

> 本仓库只发布 **ISO 镜像**（见右侧 Releases），不上传系统源码。

## 下载

前往 [Releases](../../releases) 下载：

| 文件 | 说明 |
| --- | --- |
| `WinDroid-OS-1.0-amd64.iso` | 可引导安装镜像（约 1.7 GB），写入 U 盘或直接在 VMware / VirtualBox / QEMU 中启动 |

校验（可选）：`certutil -hashfile WinDroid-OS-1.0-amd64.iso SHA256`
（本版 ISO SHA256：`8732ee6b0151bce9f6a5b7bcb180db3f5419bc3ed5c29b23eae24970ca1917a3`）

## 内置能力

- **欢迎界面**：开机进入桌面前显示全屏欢迎页（模糊壁纸背景、WinDroid 标志、大时钟日期、
  中央头像 “欢迎 / 正在准备你的桌面…”、底部功能标签），点击或按 Enter 立即进入，约 4.5 秒自动进入。
- **Win10 风格桌面**：底部任务栏（开始按钮 / 搜索框 / 固定应用 / 窗口按钮 / 虚拟按键 / 时间）、
  磁贴开始菜单（左侧“所有应用”列表 + 右侧大、小磁贴 + 电源菜单）、操作中心（快速操作 + 关机 / 重启）。
- **桌面图标与右键菜单**：此电脑、Firefox 浏览器、虚拟按键、驱动管理、使用说明.txt，
  右键可新建 / 运行 EXE / 安装 APK / 打开终端。
- **鼠标光标双保险（Win7 Aero 原生指针）**：
  1. 导入 Windows 7 Aero 原版 13 个 `.cur / .ani` 指针（箭头、忙碌、文本、手型、移动、缩放、帮助、禁止等）
     转换为 Xcursor 主题 `Win7Aero`（32px）；
  2. 指针叠加层：直接用 Win7 Aero 原版箭头位图绘制一个 32×32、置顶、鼠标穿透的指针窗口，
     每 15ms 跟随鼠标位置并在鼠标移动 / 静止时持续置顶（开始菜单、提示框、窗口之上），
     即使虚拟机完全不显示硬件光标也能看到白箭头；安装程序和桌面 Shell 均已启用；
  3. 全驱动软件光标：Xorg 配置对所有显卡驱动（VMware / modesetting / fbdev / vesa / Intel / AMD / NVIDIA）
     统一关闭 HWcursor、启用 SWcursor，由 X 服务器直接绘制光标（不依赖 VMware 硬件光标）。
- **内置浏览器**：Firefox ESR 中文版，已做开箱默认设置。
- **运行 EXE**：Wine，双击 `.exe` 或在开始菜单选择“运行 EXE 程序…”。
- **运行 APK**：Waydroid（原生 Android 11 容器，**不是模拟器**），双击 `.apk` 安装运行；
  “Android 应用界面”可打开完整 Android 窗口。
- **虚拟按键**：任务栏右侧键盘图标一键开关，置顶半透明面板，向当前窗口注入
  WASD / 方向键 / 回车 / 空格 / Esc / Tab，可用鼠标拖动。
- **驱动**：集成 Intel / AMD / NVIDIA 开源内核驱动、Mesa OpenGL、Mesa Vulkan（Intel / AMD / lavapipe）
  以及 VMware / VirtualBox / QEMU / Hyper-V 等虚拟显卡驱动；桌面或开始菜单的 **驱动管理** 可查看显卡与驱动状态，
  检测到 NVIDIA 显卡时可一键安装 NVIDIA 官方驱动（`nvidia-driver-535`，需联网）。
- **关于 Windows 显卡驱动**：Windows 的 `.inf / .sys` 驱动无法在 Linux 内核中加载。WinDroid 以
  Linux 内核驱动 + Mesa/Vulkan 使用显卡硬件加速，Wine 运行 EXE 时通过 OpenGL / Vulkan 调用 GPU；
  NVIDIA 显卡可用官方 Linux 驱动获得对等性能。

## 启动与安装

1. **VMware**：新建虚拟机 → 选择“安装程序光盘映像文件”指向 ISO → 客户机系统选 **Ubuntu 64 位** →
   内存 ≥ 4 GB、显存勾选“加速 3D 图形” → 开启虚拟机。
   若提示“客户机操作系统已禁用 CPU”，把虚拟机 **处理器 → 虚拟化 Intel VT-x/EPT** 去掉，或把兼容性设为 10.x 以下。
   （ISO 也带 `nomodeset` 安全图形模式菜单项，老核显 / HD2500 可直接选它。）
2. **VirtualBox**：类型 Linux / 版本 Ubuntu (64-bit)，启用 3D 加速，EFI 可选。
3. 启动后进入图形安装程序，按向导安装到硬盘（自动分区 + GRUB + 创建用户）；
   也可以点“直接体验”不安装，从 ISO 运行完整桌面（会先显示欢迎界面再进入桌面）。

## 系统信息

- 基座：Ubuntu 22.04.5 LTS（amd64）
- 内核：Linux 7.3（x86-64，带 Binder 驱动支持 Waydroid）
- 桌面：Xorg + Openbox + 自研 Win10 风格 Shell（PyQt5）
- 浏览器：Firefox ESR 153（zh-CN）
- 兼容层：Wine（EXE）、Waydroid / LineageOS 18.1（APK）
- 光标：Win7Aero 原版指针（32px）+ 桌面指针叠加层 + 全驱动 Xorg 软件光标

## 已知说明

- Waydroid、Wine 首次启动需要几十秒到一两分钟（初始化容器 / Wine 前缀）。
- 在虚拟机中体验 3D 加速请开启虚拟机的 3D 图形加速并分配足够显存。
- ISO 内置的“从本地硬盘启动”菜单项可在安装完成后直接从硬盘启动系统。
- 本仓库只存放 ISO 镜像与发布说明；另有 `windroid-os_1.0_amd64.deb` 安装包可用于在系统内直接安装桌面组件，不随仓库上传。
