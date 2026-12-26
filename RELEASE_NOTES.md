# WinDroid OS 1.0

Windows 10 风格桌面的 Linux 系统（Ubuntu 22.04 LTS 基座 · Linux 7.3 内核）· 原生运行 EXE 与 APK。

## 下载文件

- `WinDroid-OS-1.0-amd64.iso` —— 可引导安装镜像（建议 4 GB 以上内存）
- SHA256: `dff329b5649af5e347e1848e0997ed36b1fc860496998f6d969d9595ba334aae`

## 本版更新

- 修复鼠标指针消失：默认光标主题由空的 Adwaita 切换为 whiteglass，并设置 `XCURSOR_THEME` / `XCURSOR_SIZE` / Xresources。
- 全新桌面外观：深蓝光窗壁纸 + 全新一套 PNG 图标（文件夹 / 我的电脑 / 终端 / EXE / APK / Android / 虚拟按键 / 驱动 / 信息 / 文档 / 搜索 / Firefox）。
- Win10 风格任务栏：开始按钮、搜索框（实时搜索应用与桌面文件，↑↓ 选择，回车打开）、固定应用、已打开窗口按钮（活动高亮条，自动收缩不挤占托盘）、虚拟按键开关、时间日期、显示桌面细条。
- Win10 风格磁贴开始菜单：左栏（用户 / 文档 / 驱动管理 / 电源）、中间“所有应用”列表、右侧磁贴（Firefox 宽磁贴、文件管理器、Android、安装 APK、运行 EXE，终端 / 虚拟按键 / 驱动管理 / 关于系统小磁贴）。
- 操作中心：点击时间弹出大时钟 + 快速操作 + 关机 / 重启。
- 内置 Firefox ESR（中文版）：任务栏固定图标 / 开始菜单磁贴一键打开；已修复 root 会话下首次启动被拒绝的问题。
- 驱动管理：查看显卡、内核驱动、Vulkan ICD、Wine 状态；检测到 NVIDIA 显卡可一键安装 nvidia-driver-535。
- 虚拟按键换新 Win10 深色半透明样式；文件管理器深色主题 + 新图标。
- 桌面修复：默认显示“此电脑”和《使用说明.txt》。

## 安装

1. VMware / VirtualBox / QEMU 选择 ISO 启动（客户机系统 Ubuntu 64 位；显存开启 3D 加速；内存 ≥ 4GB）。
2. 进入图形安装程序，按向导安装到硬盘（自动分区 + GRUB + 创建用户）。
3. 不想安装可直接点“暂不安装，直接体验 WinDroid 桌面”。
