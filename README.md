# WinDroid OS 3.0

WinDroid OS 是一个 **类 Windows 桌面体验的 Linux 系统**（Ubuntu 22.04 LTS 基座 + Linux 7.3 内核），
开箱即用：既能直接运行 Windows 的 **.exe**，又能原生运行 Android 的 **.apk**（Waydroid，真容器不是模拟器），
内置 **Firefox 浏览器**、**开始菜单（Win 键唤起）**、**Flip3D (Win+Tab)**、**Alt+Tab 缩略图切换**、
**文件资源管理器**、**个性化（换壁纸）**、**分辨率调节**、**网络和共享中心**、**虚拟按键**与**驱动管理**。

> 本仓库只发布 **ISO 镜像**（见右侧 Releases），不上传系统源码。

## 下载

前往 [Releases](../../releases) 下载：

| 文件 | 说明 |
| --- | --- |
| `WinDroid-OS-3.0-amd64.iso` | 可引导安装镜像（约 1.7 GB），写入 U 盘或直接在 VMware / VirtualBox / QEMU 中启动 |

校验（可选）：`certutil -hashfile WinDroid-OS-3.0-amd64.iso SHA256`
（本版 ISO SHA256：`bbea7cd44dd057c2709afe8f4e9b693fefb4611111a984ef026ed030a8b77e02`）

## 3.0 更新亮点

- 🟦 **全新自研开始按钮图标**：任务栏开始按钮与欢迎界面左上角不再使用微软四色窗旗 / 四格窗标，换成 WinDroid 自研的 **W 徽标**（玻璃圆球 + 白色 W 字母 / 圆环 W），和微软完全无关。

- 🖼 **全新非 Windows 风格壁纸 + 个性化换壁纸**：默认改为极光雪山（另有海崖黄昏、深空流光、晨雾竹林），
  桌面右键 / 开始菜单 →「个性化」可选内置壁纸、浏览本地图片、一键应用，桌面约 2 秒内自动刷新并记住选择。
- 📂 **文件资源管理器（此电脑）**：类 Windows 资源管理器的浅色界面——后退/前进/向上、面包屑地址栏、搜索框、
  命令栏（新建文件夹 / 复制 / 剪切 / 粘贴 / 删除 / 重命名 / 属性）、左侧导航（桌面 / 文档 / 此电脑 / 磁盘 / 光盘）、
  四列详细信息列表、右键菜单；双击 `.exe` 直接运行、双击 `.apk` 直接安装运行。
- 🚀 **双击即运行，去掉启动器/安装器入口**：开始菜单、桌面、控制面板中不再有“运行 EXE 程序 / 安装 APK 应用 / Android”
  这类入口，`.exe` 与 `.apk` 已注册为系统默认打开方式，双击即可直接用 Wine / Waydroid 运行。
- 🌌 **开机启动画面 + 静默启动**：GRUB 菜单隐藏、内核与 systemd 日志静音，开机直接显示自绘启动画面
  “WinDroid OS 3.0 · 正在启动，请稍候…”，不再滚一大串启动文字；同时内置硬盘安装后的系统也一样静默。
- 🎨 **桌面更耐看**：欢迎界面换新背景，桌面图标精简为：此电脑、文件资源管理器、Firefox 浏览器、个性化、
  屏幕分辨率、网络、虚拟按键、驱动管理。
- 🧩 **保留 2.0 全部能力**：Win 键唤起开始菜单、Win+Tab Flip3D、Alt+Tab 缩略图切换、Win+E / Win+D、
  屏幕分辨率调节、网络和共享中心、Win7 Aero 指针、Firefox ESR、Wine、Waydroid / LineageOS 18.1、
  虚拟按键面板、驱动管理（Mesa OpenGL/Vulkan + Intel/AMD/NVIDIA 开源驱动 + 虚拟显卡驱动）、图形安装程序。

## 关于“用 Win7 镜像和安卓镜像来改”

Windows 7 是闭源的，既不轻量（4GB+、老内核）也无法原生运行 APK；因此本系统没有直接拿 Win7 镜像改，
而是 **Linux 基座 + 类 Windows 桌面体验 + 开源 Android 镜像（LineageOS 18.1，Waydroid 原生运行 APK）**。
这样既有 Windows 的经典操作逻辑，又保留 Linux 的稳定与 EXE/APK 双兼容。

## 启动与安装

1. **VMware**：新建虚拟机 → 选择“安装程序光盘映像文件”指向 ISO → 客户机系统选 **Ubuntu 64 位** →
   内存 ≥ 4 GB → 开启虚拟机。
   若提示“客户机操作系统已禁用 CPU”，把虚拟机 **处理器 → 虚拟化 Intel VT-x/EPT** 去掉，或把兼容性设为 10.x 以下。
2. **VirtualBox**：类型 Linux / 版本 Ubuntu (64-bit)。
3. **QEMU**：直接 `-cdrom WinDroid-OS-3.0-amd64.iso -boot d`。
4. 启动后进入图形安装程序，按向导安装到硬盘（自动分区 + GRUB + 创建用户）；也可点“直接体验”从 ISO 运行完整桌面。

## 系统信息

- 基座：Ubuntu 22.04.5 LTS（amd64）
- 内核：Linux 7.3（x86-64，含 Binder 支持 Waydroid）
- 桌面：Xorg + Openbox（主题 Win7Aero）+ 自研 PyQt5 桌面外壳
- 浏览器：Firefox ESR（zh-CN）
- 兼容层：Wine（EXE）、Waydroid / LineageOS 18.1（APK）
- 光标：Win7Aero 原版指针 + 置顶指针叠加层 + 全驱动 Xorg 软件光标

## 已知说明

- 首次运行 Wine 程序 / Waydroid APK 需要几十秒到一两分钟（初始化前缀 / 容器）。
- 虚拟机体验 3D 加速请开启 3D 图形加速并分配足够显存；纯软件模拟下任何桌面的动画都会慢。
- Windows 的 `.inf/.sys` 显卡驱动无法在 Linux 内核加载；本系统用 Linux 内核驱动 + Mesa/Vulkan 使用显卡，Wine 通过 OpenGL/Vulkan 调用 GPU。
- 本仓库只存放 ISO 镜像与发布说明；另有 `windroid-os_3.0_amd64.deb` 安装包可在已安装的系统内直接安装桌面组件（`sudo apt install ./windroid-os_3.0_amd64.deb`），不随仓库上传。
