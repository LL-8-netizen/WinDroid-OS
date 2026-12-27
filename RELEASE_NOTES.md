# WinDroid OS 1.0

Windows 10 风格桌面的 Linux 系统（Ubuntu 22.04 LTS 基座 · Linux 7.3 内核）· 原生运行 EXE 与 APK。

## 下载文件

- `WinDroid-OS-1.0-amd64.iso` —— 可引导安装镜像（1,764,157,440 字节，建议 4 GB 以上内存）
  - SHA256：`8732ee6b0151bce9f6a5b7bcb180db3f5419bc3ed5c29b23eae24970ca1917a3`

## 本版更新（1.0 正式版）

- 🖱 **鼠标光标双保险（VMware 下必现）**：在 Xcursor 主题 Win7Aero 基础上新增「指针叠加层」——
  用 Win7 Aero 原版箭头位图绘制 32×32 置顶、鼠标穿透指针窗口，15ms 跟随鼠标并在移动 / 悬停时持续置顶
  （盖在开始菜单、提示框与窗口之上），安装程序与桌面 Shell 均已集成；Xorg 光标配置对所有显卡驱动
  （vmware / modesetting / fbdev / vesa / intel / amdgpu / radeon / nouveau）统一关闭硬件光标、启用软件光标，
  即使虚拟机不显示硬件光标也能看到 Win7 原版白箭头。

- 🖱 **导入 Windows 7 Aero 原版鼠标指针**：把 Win7 Aero 原版 13 个 `.cur / .ani` 指针（标准箭头、忙碌、后台运行、
  文本选择、手型链接、移动、上下 / 左右 / 斜向缩放、帮助选择、笔、禁止、向上）转换为 Xcursor 主题
  `Win7Aero`（32px，另补齐 60 余个标准指针名软链接），全系统统一使用。
- 🛠 **修复虚拟机里鼠标看不见**：为 VMware / modesetting 显卡关闭硬件光标、fbdev / vesa 启用软件光标
  （`10-windroid-swcursor.conf`），并同步设置 `XCURSOR_THEME / XCURSOR_SIZE`、Xresources、Qt 光标主题，
  安装界面与桌面在 QEMU / VMware 下均能看到白箭头带阴影的 Win7 指针。
- ✨ **新增全屏欢迎界面**：进入桌面前显示 WinDroid 欢迎页 —— 模糊壁纸背景、左上品牌与版本信息、
  左下 86px 大时钟与日期、中央头像圆 + “欢迎 / 正在准备你的桌面…” 旋转加载圈、右下 5 个功能胶囊
  （运行 EXE 程序 / 运行 APK 应用 / Firefox 浏览器 / 虚拟按键 / 驱动管理），点击或按 Enter 立即进入，
  约 4.5 秒自动进入桌面（自动化可用 `WINDROID_NO_WELCOME=1` 跳过）。
- 🎨 **全新桌面壁纸与桌面图标**：深蓝星空 + 发光四格窗壁纸；桌面固定 5 个图标
  （此电脑、Firefox 浏览器、虚拟按键、驱动管理、使用说明.txt），右键保留新建 / 运行 EXE / 安装 APK / 终端。
- 🪟 **Win10 风格任务栏**：开始按钮、搜索框（实时搜索应用与桌面文件，↑↓ 选择，回车打开）、
  固定应用（Firefox / 文件管理器 / 终端 / EXE / APK / Android）、已打开窗口按钮（活动高亮条）、
  虚拟按键开关、时间日期、显示桌面细条。
- 🧩 **Win10 风格磁贴开始菜单**：左侧栏（用户 / 文档 / 驱动管理 / 电源）、中间“所有应用”列表、
  右侧磁贴（Firefox 宽磁贴、文件管理器、Android、安装 APK、运行 EXE，以及终端 / 虚拟按键 / 驱动管理 / 关于系统小磁贴）。
- 🔔 **操作中心**：点击时间弹出大时钟 + 快速操作（虚拟按键、文件管理器、终端、驱动管理）+ 关机 / 重启。
- 🌐 **内置 Firefox ESR（中文版）**：任务栏固定图标 / 开始菜单磁贴 / 桌面图标一键打开。
- 🖥 **驱动管理**：查看显卡、内核驱动、Vulkan ICD、Wine 状态；检测到 NVIDIA 显卡可一键安装官方驱动（nvidia-driver-535）。
  已集成 Mesa OpenGL、Mesa Vulkan、Intel/AMD/NVIDIA 开源内核驱动与虚拟显卡驱动。
  说明：Windows 的 .inf/.sys 显卡驱动无法在 Linux 内核加载，WinDroid 改用 Linux 驱动 + Mesa/Vulkan + Wine 转译使用显卡。
- 🎮 **虚拟按键**：Win10 深色半透明样式，任务栏右侧键盘图标开关，支持鼠标拖动。
- 🗂 **文件管理器**：深色主题 + 新图标。
- ⚙ 其他：内置《使用说明.txt》已更新（欢迎界面、Win7 Aero 指针等说明）；提供 `windroid-os_1.0_amd64.deb`
  安装包（可在系统内直接安装桌面组件，不随本仓库上传）。

## 安装

1. 用 VMware / VirtualBox / QEMU 选择 ISO 启动（客户机系统 Ubuntu 64 位；显存开启 3D 加速；内存 ≥ 4GB）。
   若 VMware 提示“客户机操作系统已禁用 CPU”：去掉“处理器 → 虚拟化 Intel VT-x/EPT”，并确认客户机系统类型选的是 Ubuntu 64 位。
2. 进入图形安装程序，按向导将系统安装到硬盘（自动分区 + GRUB + 创建用户）。
3. 不想安装可直接点“直接体验”从 ISO 运行完整桌面（先显示欢迎界面，再进入桌面）。
