# Ubuntu on a Mac VM: Should you download ARM64 or AMD64?

[中文](./ubuntu-mac-arm64-or-amd64.md) · [UVM guide](https://utmvm.com/blog/ubuntu-mac-arm64-or-amd64/)

Both buttons on the Ubuntu Desktop page say Download. Neither mentions Apple, and the file recommended for an Intel Mac has “amd” in its name. Here is how to match the installer to your Mac before downloading several gigabytes.

## Check the chip in About This Mac

Open the Apple menu and select **About This Mac**. Look for Chip or Processor. The model year alone can be misleading.

![The Chip field shows Apple M1 Pro](ubuntu-mac-arm64-or-amd64/chip.jpg)

The M1 Pro shown here takes **ARM64**, as do other Apple M-series chips. The word Virtual appears because this example was captured in a macOS virtual machine. On an Intel Mac with a 64-bit Core i5 or i7 processor, choose **AMD64**.

This assumes the guest uses the same CPU architecture as the host. If you deliberately configured CPU emulation, match the ISO to the emulated CPU instead.

## Why does an Intel Mac use AMD64?

Look at the labels above the buttons on the [Ubuntu Desktop download page](https://ubuntu.com/download/desktop).

![Intel and AMD share the same download button](ubuntu-mac-arm64-or-amd64/download.jpg)

**Intel or AMD 64-bit architecture** covers both manufacturers. AMD64 is another name for the x86_64 architecture. You do not need to look for a separate intel64 download.

For an Apple M-series Mac, choose **ARM 64-bit architecture**. Check the label even if the buttons move.

Before attaching the ISO to the VM, check the filename. The version number tells you which release you have. The ending tells you which processor it targets. Look for **arm64.iso** on Apple silicon or **amd64.iso** on Intel.

If your M1 Mac reports that the VM requires an x86 processor, check the attached ISO first. If you picked amd64, replace it with an ARM64 image. Renaming the file will not change the software inside it.

## Download Ubuntu Desktop from UVM

On an M-series Mac, create a new virtual machine in UVM and choose Ubuntu. For a graphical desktop with a file manager and a web browser, select Ubuntu Desktop.

![The selected Ubuntu Desktop entry identifies the ARM64 image](ubuntu-mac-arm64-or-amd64/wizard.jpg)

Check the small line under Ubuntu Desktop for **ARM64** before choosing Download and Install. The wizard here offers 24.04 LTS. The website example showed 26.04.1 LTS. If a course requires a particular release, match both the release number and the architecture.

![The Ubuntu desktop running in a window on macOS](ubuntu-mac-arm64-or-amd64/desktop.jpg)

After installation, open Terminal inside Ubuntu and run **uname -m**. Running it in macOS would check your Mac instead of the guest. The result **aarch64** corresponds to ARM64 on the download page, and **x86_64** corresponds to AMD64.
