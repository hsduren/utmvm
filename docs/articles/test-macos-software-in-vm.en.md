# How to Test Software on a Mac Without Installing It on the Host

Sometimes you want to try a new Mac app before committing to it. Installing it on the computer you use every day can make it harder to tell what the app changed or what you need to remove afterward.

On an Apple silicon Mac, UVM lets you run a separate macOS installation in a virtual machine. The guest and host are still on the same physical computer, but each has its own operating system and application directories.

## Create a macOS virtual machine

Open UVM and select New. Scroll to the free operating systems section and select macOS. Choose a supported version offered by the wizard. If you are not testing a particular version, keep the available default.

![The macOS option in the UVM new virtual machine screen](images/test-macos-software-in-vm/choose-macos.jpg)

If you already have a recovery image, use the corresponding image installation option. Otherwise, select Download and Install. Downloading the Apple recovery image and installing macOS takes time and disk space. Check the current wizard and your chosen version for resource requirements.

![The macOS version picker and installation options](images/test-macos-software-in-vm/choose-version.jpg)

When the guest is ready, its desktop has its own menu bar and Dock. Check About This Mac inside the guest to confirm the version. The demonstration switches to another already installed English-language macOS guest rather than showing the full installation wait.

## Test something the app is supposed to do

The example is a small palette tool that runs when copied directly. In the guest Finder, select the test app and press Command+C. Open the guest user's Applications folder, press Command+V and launch the copied app inside the virtual machine.

![The palette test app in the guest Applications folder](images/test-macos-software-in-vm/copy-guest.jpg)

Select the light purple swatch. The hexadecimal value displayed below it is `#A1AEFF`.

![The light purple swatch and its displayed hexadecimal value](images/test-macos-software-in-vm/palette.jpg)

Open TextEdit inside the same guest and paste. The resulting value is also `#A1AEFF`. That is concrete evidence for the particular clipboard operation tested. It does not establish that every other feature of the app works.

![TextEdit showing the matching pasted color value](images/test-macos-software-in-vm/copied-color.jpg)

## Keep the host and shared files in mind

If the software has an installer, such as a PKG, run it inside the guest rather than on your everyday Mac. To check which system contains the app, distinguish the guest Applications folder from the host's system Applications and user ~/Applications folders.

A shared folder is accessible from both systems. Copy test data into the guest's own storage before performing destructive experiments. Keep important originals outside shared test directories. A virtual machine is not an absolute security sandbox, and untrusted software should not be given unnecessary permissions.

The point is to test a specific action in a separate environment, not just confirm that an app opens. UVM is available on the Mac App Store; search for UVM to find it.
