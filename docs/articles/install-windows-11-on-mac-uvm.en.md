# How to install Windows 11 on an M-series MacBook with UVM

If you just need to run a Windows app on a MacBook, you don't need to set up a dual boot. UVM runs Windows 11 in a virtual machine. Windows opens in its own window, and macOS keeps running alongside it.

Open the Apple menu and choose About This Mac. If it lists an Apple M-series chip, choose **ARM64** for this setup rather than the x64 system image intended for Intel and AMD PCs.

## Choose Get Windows 11 if you don't already have an ISO

In UVM's control center, click the plus button in the upper-right corner, then select Get Windows 11. The other option, Install from an image file, is for when you already have an ISO.

![UVM’s New screen with two ways to install Windows](install-windows-11-on-mac-uvm/01-get-windows.jpg)

*Choose Get Windows 11 on the left if you don't have an ISO.*

## Check for ARM64, then choose Download and Install

Check the Windows edition and architecture on the confirmation screen. In this example, the screen shows Windows 11 Pro and ARM64. Click Download and Install in the lower right. UVM retrieves the installation image from Microsoft. Downloading and installing are separate steps. Once Windows Setup shows progress, let it finish rather than creating another virtual machine.

![The UVM confirmation screen shows ARM64 and the Download and Install button](install-windows-11-on-mac-uvm/02-arm64-install.jpg)

*Check that the architecture is ARM64 before choosing Download and Install.*

## Check the desktop, then test the app you need

When installation finishes, check that the virtual machine displays the Windows 11 desktop and taskbar. Then try the Windows app you actually need. **Getting to the desktop confirms Windows boots**, not that a particular app, driver, or peripheral will work.

![Windows 11 desktop and taskbar in the virtual machine](install-windows-11-on-mac-uvm/03-windows-desktop.jpg)

*The Windows 11 desktop appears in the virtual machine window.*

Installation and activation are separate. Download and Install does not include a Windows license. You need a valid Windows 11 Pro license to activate that edition.
