# WinDroid OS 3.0

类 Windows 桌面体验的 Linux 系统（Ubuntu 22.04 LTS 基座 · Linux 7.3 内核）· 直接运行 EXE 与 APK。

## 下载文件

- `WinDroid-OS-3.0-amd64.iso` —— 可引导安装镜像（1768620032 字节，建议 4 GB 以上内存）
  - SHA256：`402e59615640556d75f3d9731eb77b84a873aeb52c72c914aa6dbe5d65a8181d`

## 本版更新（3.0 · 新壁纸 · 资源管理器 · 双击直跑 · 静默启动画面）

- 🖼 **非 Windows 风格新壁纸 + 个性化换壁纸**：默认极光雪山壁纸，内置 4 张壁纸（极光雪山 / 海崖黄昏 / 深空流光 / 晨雾竹林），
  桌面右键 / 开始菜单 →「个性化」可换内置壁纸、浏览本地图片、应用后桌面自动刷新并记住设置。
- 📂 **文件资源管理器（此电脑）**：类 Windows 资源管理器的浅色界面（导航窗格 + 面包屑地址栏 + 搜索 + 命令栏 +
  详细信息列表 + 右键菜单），双击 `.exe` / `.apk` 直接运行。
- 🚀 **去掉安装器/启动器入口**：移除“运行 EXE 程序 / 安装 APK 应用 / Android”入口及桌面图标，
  `.exe` 与 `.apk` 注册为系统默认打开方式，双击即用 Wine / Waydroid 直接运行。
- 🌌 **启动画面 + 静默启动**：隐藏 GRUB 菜单、内核 / systemd 启动日志静音，开机直接显示自绘启动画面
  “WinDroid OS 3.0 · 正在启动，请稍候…”，不再滚大串文字；安装到硬盘后同样如此。
- 🎨 欢迎界面换新背景；桌面图标：此电脑、文件资源管理器、Firefox 浏览器、个性化、屏幕分辨率、网络、虚拟按键、驱动管理。
- ✨ 保留：Win 键开始菜单、Win+Tab Flip3D、Alt+Tab 缩略图、Win+E / Win+D、分辨率调节、网络和共享中心、
  Win7 Aero 指针、Firefox ESR 中文版、Wine、Waydroid（LineageOS 18.1）、虚拟按键、驱动管理、图形安装程序。

## 安装

1. VMware / VirtualBox / QEMU 选择 ISO 启动（客户机系统 Ubuntu 64 位；内存 ≥ 4GB）。
   若 VMware 提示“客户机操作系统已禁用 CPU”：去掉“处理器 → 虚拟化 Intel VT-x/EPT”。
2. 进入图形安装程序按向导安装到硬盘（自动分区 + GRUB + 创建用户）；也可点“直接体验”从 ISO 运行。
3. 在装好的系统里，用 `windroid-os_3.0_amd64.deb`（`sudo apt install ./windroid-os_3.0_amd64.deb`）可安装 / 更新桌面组件。
