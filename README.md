# WinDroid OS 2.0 Seven

WinDroid OS 是一个 **Windows 7 Aero 风格桌面的轻量 Linux 系统**（Ubuntu 22.04 LTS 基座 + Linux 7.3 内核），
开箱即用：既能运行 Windows 的 **.exe**，又能原生运行 Android 的 **.apk**（Waydroid，真容器不是模拟器），
内置 **Firefox 浏览器**、**Win7 两栏开始菜单**、**Flip3D (Win+Tab)**、**Alt+Tab 缩略图切换**、
**分辨率调节**、**网络和共享中心**、**虚拟按键**与**驱动管理**。

> 本仓库只发布 **ISO 镜像**（见右侧 Releases），不上传系统源码。

## 下载

前往 [Releases](../../releases) 下载：

| 文件 | 说明 |
| --- | --- |
| `WinDroid-OS-2.0-amd64.iso` | 可引导安装镜像（约 1.7 GB），写入 U 盘或直接在 VMware / VirtualBox / QEMU 中启动 |

校验（可选）：`certutil -hashfile WinDroid-OS-2.0-amd64.iso SHA256`
（本版 ISO SHA256：`9226d239e9b77d26958d73a49a99affc9229b503b201b42eb239aa2c679df7dd`）

## 2.0 更新亮点

- 🌐 **修复开机没网络（v1.0 最大问题）**：清掉了构建环境残留的内网 DNS，改为公共 DNS（223.5.5.5 / 114.114.114.114 / 8.8.8.8）；
  网卡仍由 systemd-networkd 自动 DHCP，插上（虚拟）网线即联网。新增「网络和共享中心」可查看网卡 / IP / 网关 / DNS，
  一键“重新获取 IP / 修复 DNS / 网络测试（ping + 网页）”。
- 🪟 **Windows 7 Aero 外观**：新绘 Win7 经典蓝白光束 + 四色窗标壁纸；Win7 玻璃质感任务栏 + 圆球四色旗开始按钮；
  Win7 两栏开始菜单（左侧白色程序列表 + 搜索框，右侧玻璃蓝：头像 / 文档 / 计算机 / 控制面板 / 关机 ▸）；
  Openbox 浅蓝玻璃标题栏主题 Win7Aero（Win7 风格最小化 / 最大化 / 红色关闭按钮）。
- 🎴 **Win+Tab Flip3D**：三维透视卡片堆叠切换窗口，Tab / 方向键切换，松开 Win 键或 Enter 确认，Esc 取消。
- 🗂 **Alt+Tab 缩略图切换**：半透明卡片网格（真实窗口截图 + 图标 + 标题），选中框随 Tab 移动，松开 Alt 确认。
- ⌨ **Win 键唤起开始菜单**：单击 Win 键开 / 关开始菜单；Win+E 打开文件管理器；Win+D 显示桌面。
- 🖥 **屏幕分辨率可调**：桌面 / 开始菜单 / 控制面板 →「屏幕分辨率」，列出当前显示器所有模式，双击或点“应用”立即切换，
  任务栏与桌面自动适应新分辨率（虚拟机里也可让它跟随窗口大小）。
- ⚡ **更轻、更流畅**：Xorg + Openbox + 轻量 PyQt5 外壳（无 GNOME/KDE），指针叠加层刷新降频减负；
  Win7 风格接口全部改用原生 X11 热键守护（Xlib 被动抓键 + 切换期间主动抓键盘），按键零延迟、不丢键。
- 🖱 **鼠标光标**：Win7 Aero 原版指针（13 个 .cur/.ani 转 Xcursor 32px 主题）+ 置顶鼠标穿透指针叠加层 +
  Xorg 全驱动软件光标（VMware / VirtualBox / QEMU 都可见）。
- ✨ **欢迎界面 + 桌面图标**：开桌面前全屏欢迎页；桌面：此电脑、Firefox 浏览器、屏幕分辨率、网络、虚拟按键、驱动管理。
- 🧩 **其余能力全部保留**：Firefox ESR 中文版、Wine 运行 EXE、Waydroid 运行 APK（LineageOS 18.1）、虚拟按键面板、
  驱动管理（Mesa OpenGL/Vulkan + Intel/AMD/NVIDIA 开源驱动 + 虚拟显卡驱动）、图形安装程序（安装到硬盘 + GRUB）。

## 关于“用 Win7 镜像和安卓镜像来改”

Windows 7 是闭源的，既不轻量（4GB+、老内核）也无法原生运行 APK；因此本系统没有直接拿 Win7 镜像改，
而是 **轻量 Linux 基座 + Win7 Aero 界面与资源风格 + 开源 Android 镜像（LineageOS 18.1，Waydroid 原生运行 APK）**。
这样既有 Win7 的经典体验，又保留 Linux 的轻量与 EXE/APK 双兼容。

## 启动与安装

1. **VMware**：新建虚拟机 → 选择“安装程序光盘映像文件”指向 ISO → 客户机系统选 **Ubuntu 64 位** →
   内存 ≥ 4 GB → 开启虚拟机。
   若提示“客户机操作系统已禁用 CPU”，把虚拟机 **处理器 → 虚拟化 Intel VT-x/EPT** 去掉，或把兼容性设为 10.x 以下。
2. **VirtualBox**：类型 Linux / 版本 Ubuntu (64-bit)。3. **QEMU**：直接 `-cdrom WinDroid-OS-2.0-amd64.iso -boot d`。
4. 启动后进入图形安装程序，按向导安装到硬盘（自动分区 + GRUB + 创建用户）；也可点“直接体验”从 ISO 运行完整桌面。

## 系统信息

- 基座：Ubuntu 22.04.5 LTS（amd64）
- 内核：Linux 7.3（x86-64，含 Binder 支持 Waydroid）
- 桌面：Xorg + Openbox（主题 Win7Aero）+ 自研 Win7 风格 Shell（PyQt5）
- 浏览器：Firefox ESR（zh-CN）
- 兼容层：Wine（EXE）、Waydroid / LineageOS 18.1（APK）
- 光标：Win7Aero 原版指针 + 置顶指针叠加层 + 全驱动 Xorg 软件光标

## 已知说明

- Waydroid、Wine 首次启动需要几十秒到一两分钟（初始化容器 / Wine 前缀）。
- 虚拟机体验 3D 加速请开启 3D 图形加速并分配足够显存；纯软件模拟（去掉 VT-x）下任何桌面的动画都会慢。
- Windows 的 `.inf/.sys` 显卡驱动无法在 Linux 内核加载；本系统用 Linux 内核驱动 + Mesa/Vulkan 使用显卡，Wine 通过 OpenGL/Vulkan 调用 GPU。
- 本仓库只存放 ISO 镜像与发布说明；另有 `windroid-os_2.0_amd64.deb` 安装包可在已安装的系统内直接安装桌面组件（`sudo apt install ./windroid-os_2.0_amd64.deb`），不随仓库上传。
