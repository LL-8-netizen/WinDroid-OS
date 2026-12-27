# WinDroid OS 2.0 Seven

Win7 Aero 风格桌面的轻量 Linux 系统（Ubuntu 22.04 LTS 基座 · Linux 7.3 内核）· 原生运行 EXE 与 APK。

## 下载文件

- `WinDroid-OS-2.0-amd64.iso` —— 可引导安装镜像（1764698112 字节，建议 4 GB 以上内存）
  - SHA256：`9226d239e9b77d26958d73a49a99affc9229b503b201b42eb239aa2c679df7dd`

## 本版更新（2.0 Seven · 修复网络 · Win7 体验）

- 🌐 **修复开机没网络**：清掉构建环境残留的内网 DNS，改为公共 DNS（223.5.5.5 / 114.114.114.114 / 8.8.8.8），
  网卡保持 systemd-networkd DHCP 自动获取；新增「网络和共享中心」（网卡 / IP / 网关 / DNS 一览，
  一键重新获取 IP、修复 DNS、网络测试）。
- 🪟 **Win7 Aero 风格全面重做**：Win7 蓝白光束 + 四色窗标壁纸；玻璃任务栏 + 圆球四色旗开始按钮；
  Win7 两栏开始菜单（白色程序列表 + 搜索框 / 玻璃蓝右栏：头像、文档、计算机、控制面板、关机 ▸）；
  Openbox 浅蓝玻璃标题栏主题 Win7Aero；新托盘网络图标（断网红叉 / 联网正常）。
- 🎴 **Win+Tab Flip3D**：三维透视卡片堆叠切换窗口（Tab / 方向键选择，松开 Win 或 Enter 确认，Esc 取消）。
- 🗂 **Alt+Tab 缩略图切换**：真实窗口截图卡片网格 + 图标 + 标题，选中框随 Tab 移动，松开 Alt 确认。
- ⌨ **Win 键唤起开始菜单**（再按关闭）；Win+E 文件管理器；Win+D 显示桌面。
  全部由 X11 热键守护（被动抓键 + 切换期间主动抓键盘）处理，响应及时、不丢键。
- 🖥 **屏幕分辨率调节**：新增「屏幕分辨率」对话框（列出 xrandr 所有模式，双击 / 应用即切换），
  任务栏、桌面、壁纸自动适应新分辨率。
- ⚡ **更轻更流畅**：指针叠加层刷新降频（30ms），轻量 Xorg + Openbox + PyQt5 外壳。
- 🖱 **Win7 Aero 原版光标**：Xcursor 主题 + 置顶穿透指针叠加层 + Xorg 全驱动软件光标，三保险。
- ✨ 保留：全屏欢迎界面、Firefox ESR 中文版、Wine 运行 EXE、Waydroid 原生运行 APK（LineageOS 18.1）、
  虚拟按键面板、驱动管理、图形安装程序（安装到硬盘 + GRUB）。
- 版本号统一更新为 2.0（安装程序 / 欢迎界面 / 关于 / 使用说明）。

## 安装

1. VMware / VirtualBox / QEMU 选择 ISO 启动（客户机系统 Ubuntu 64 位；内存 ≥ 4GB）。
   若 VMware 提示“客户机操作系统已禁用 CPU”：去掉“处理器 → 虚拟化 Intel VT-x/EPT”。
2. 进入图形安装程序按向导安装到硬盘（自动分区 + GRUB + 创建用户）；也可点“直接体验”从 ISO 运行。
3. 在装好的系统里，用 `windroid-os_2.0_amd64.deb`（`sudo apt install ./windroid-os_2.0_amd64.deb`）可安装 / 更新桌面组件。
