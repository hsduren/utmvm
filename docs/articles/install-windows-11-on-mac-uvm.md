# M 系列 MacBook 怎么装 Windows 11？用 UVM 安装 ARM64 版

如果只是想在 MacBook 上打开一个 Windows 软件，不用为了它把 Mac 改成双系统。UVM 可以把 Windows 11 装在虚拟机里。装好是一个单独的窗口，macOS 还在照常运行。

先点左上角的苹果菜单，打开「关于本机」。如果「芯片」一栏写的是 Apple M 系列，这套安装流程选 **ARM64**，不要用给 Intel 或 AMD 电脑准备的 x64 系统镜像。

## 先点「获取 Windows 11」，不用提前准备 ISO

打开 UVM，在控制中心点右上角的「＋」，再选「获取 Windows 11」。旁边的「通过镜像文件安装」是给已经有镜像的人用的。没有 ISO 文件，直接走第一个入口。

![UVM 新建页面的两个安装入口](install-windows-11-on-mac-uvm/01-get-windows.jpg)

*新建界面：没有现成镜像，选左边的「获取 Windows 11」。*

## 确认是 ARM64，再点「下载并安装」

在确认页看一眼 Windows 版本和架构。这里显示的是 Windows 11 专业版，架构为 ARM64。确认后点右下角的「下载并安装」，UVM 会从微软获取安装镜像。下载和安装是两段过程，看到 Windows 安装进度时，先让它继续跑完，不必再新建一台虚拟机。

![安装确认页显示 ARM64 和下载并安装按钮](install-windows-11-on-mac-uvm/02-arm64-install.jpg)

*安装确认页：先看架构是不是 ARM64，再点右下角的「下载并安装」。*

## 看到 Windows 桌面，再试你真正要用的软件

安装结束后，确认虚拟机窗口里能看到 Windows 11 桌面和任务栏。如果你装它是为了用某个软件，下一步就打开那个软件试一下。**能进桌面，只能说明系统装起来了**，不能证明特定应用或设备也能用。

![UVM 虚拟机窗口中的 Windows 11 桌面和任务栏](install-windows-11-on-mac-uvm/03-windows-desktop.jpg)

*Windows 11 桌面已出现在虚拟机窗口中。*

安装和激活是两回事。「下载并安装」不会附带 Windows 授权；要激活 Windows 11 专业版，需要有效的许可证。
