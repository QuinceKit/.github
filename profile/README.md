# QuinceKit

Run and test iOS apps on Linux, in a virtual device on your own computer. The aim is what Android's emulator and `adb`
give Android developers.

It is an early experiment. An example app built on Linux opens and takes a tap on iOS 26.6.2 in QEMU, about six minutes
after a cold start on an x86-64 laptop. Drawing is in software, app icons and the wallpaper are missing, and adding an
app still means rebuilding the system image.

| Repository | What it is |
| --- | --- |
| [dev-kit](https://github.com/QuinceKit/dev-kit) | Start here: setup, the device manager and an example app |
| [hakios-xnu-kernel](https://github.com/QuinceKit/hakios-xnu-kernel/tree/qemu-ios26) | The kernel, its loader and the image builders. A fork of [oosexgang/hakios-xnu-kernel](https://github.com/oosexgang/hakios-xnu-kernel); our work is on the branch `qemu-ios26` |

Nothing of Apple's is distributed here: you bring your own iOS files and SDK, and their licences apply to you.

QuinceKit is not affiliated with, endorsed by or sponsored by Apple Inc. iOS and iPhone are trademarks of their owners.
