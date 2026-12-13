# Mac 装 Ubuntu，镜像选 ARM64 还是 AMD64？

[English](./ubuntu-mac-arm64-or-amd64.en.md) · [官网图文版](https://utmvm.com/blog/zh-cn/ubuntu-mac-arm64-or-amd64/)

在 Mac 上新建一台虚拟机，准备装 Ubuntu。打开下载页，两个按钮都写着 Download。上面一行有 Intel 和 AMD，下面一行写着 ARM。我的 Mac 用的是苹果芯片，应该点哪个？

还有个容易让人犹豫的地方。明明用的是 Intel 的 Mac，下载下来的文件名里怎么会有 amd64？

## 先看「关于本机」里的一行字

点 Mac 左上角的苹果菜单，打开「关于本机」。只要看「芯片」或者「处理器」这一行就够了，不用查电脑是哪一年买的。

![芯片一栏显示 Apple M1 Pro](ubuntu-mac-arm64-or-amd64/chip.jpg)

比如图里这台显示 Apple M1 Pro，我就选 **ARM64**。换成 M2、M3、M4 等苹果 M 系列芯片，选法一样。你在自己的 Mac 上看，后面通常没有图里的 Virtual 字样。

如果看到的是 **Intel Core i5、i7** 这类处理器，在虚拟机里装 64 位 Ubuntu，就选 **AMD64**。

这里说的是虚拟机和 Mac 使用同一种处理器架构的情况。如果特意设置了跨架构模拟，就要按虚拟机模拟的处理器来选。

## Intel 的电脑为什么也选 AMD64？

你看 [Ubuntu 桌面版下载页](https://ubuntu.com/download/desktop)上两个按钮旁边的说明。

![Ubuntu 下载页把 Intel 和 AMD 列在同一个按钮上方](ubuntu-mac-arm64-or-amd64/download.jpg)

**Intel or AMD 64-bit architecture** 这一行把两家写在了一起。AMD64 是这套 64 位架构的名字，也常写成 x86_64。Intel 的处理器也能用它，所以不用再找一个叫 intel64 的安装包。

苹果 M 系列对应的是 **ARM 64-bit architecture**。图里这个按钮在下面。以后网页改了位置，认这行字就行。

我会在下载完、还没把文件放进虚拟机之前，再看一眼文件名。比如同样是 Ubuntu 桌面版，结尾是 **arm64.iso** 的给 M 系列，**amd64.iso** 的给 Intel。前面的数字是系统版本，最后这几个字母和数字才是现在要核对的。

如果 M1 上的虚拟机提示需要 x86 架构，先看它挂载的文件是不是以 amd64.iso 结尾。选错了就换成 ARM64 镜像，改文件名没用。

## 用 UVM 装，可以省掉手动下载这一步

在 M 系列 Mac 上打开 UVM，新建虚拟机，选 Ubuntu。想用鼠标打开文件夹、浏览网页，就选「Ubuntu 桌面版」。

![UVM 安装向导中选中 Ubuntu 桌面版，下方显示 ARM64 桌面镜像](ubuntu-mac-arm64-or-amd64/wizard.jpg)

先别急着点「下载并安装」。看一下桌面版下面那行小字，写的是 **ARM64 桌面镜像**。这就和刚才看到的 M1 Pro 对上了。

这里是 24.04 LTS，官网示例用的是 26.04.1 LTS。两处提供的版本不同。如果是跟着课程装，老师指定了版本，就把版本号和架构一起核对一遍。

![安装完成后，Ubuntu 桌面运行在 Mac 的虚拟机窗口里](ubuntu-mac-arm64-or-amd64/desktop.jpg)

装好以后，想确认虚拟机里实际跑的是哪种架构，可以在 Ubuntu 里打开终端，输入 **uname -m**。注意是在 Ubuntu 里运行，别打开 Mac 自带的终端。

看到 **aarch64**，对应的就是下载页上的 ARM64。看到 **x86_64**，对应的就是 AMD64。这样，Mac 上的芯片、下载的文件和最后装好的系统就能一一对上了。
