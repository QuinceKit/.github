# QuinceKit

Run and test iOS apps on Linux, in a virtual device on your own computer. The aim is what Android's emulator and `adb`
give Android developers.

The guide is at [quincekit.landchit.dev](https://quincekit.landchit.dev). It is an early release. Seen on an x86-64 laptop with an NVIDIA GPU, with iOS 26.6.2 in QEMU:

- Flutter apps built on Linux with [xcross](https://xcross.sh/) install with one command, and hot reload works.
- iOS and the apps are drawn on the computer's GPU.
- A cold start takes some minutes, a saved device about 11 seconds.
- Camera (a picture, a test pattern or a webcam), sound, motion sensors, rotation and battery level are set from Linux.
- Apps record video with sound, at 27 to 30 pictures a second.

Not good yet: everything iOS runs is emulated, so it is slower than a phone. No other GPU or computer has been tried.

| Repository | What it is |
| --- | --- |
| [dev-kit](https://github.com/QuinceKit/dev-kit) | Setup, the device manager `iosemu` and example apps. Start here |
| [hakios-xnu-kernel](https://github.com/QuinceKit/hakios-xnu-kernel/tree/qemu-ios26) | The kernel, its loader and the image builders. A fork of [oosexgang/hakios-xnu-kernel](https://github.com/oosexgang/hakios-xnu-kernel); our work is on the branch `qemu-ios26` |
| [qemu-patches](https://github.com/QuinceKit/qemu-patches) | Our changes to QEMU, as patches on its release |
| [metal-cpu](https://github.com/QuinceKit/metal-cpu) | The Metal driver iOS and apps draw with, on the GPU of the computer |

Nothing of Apple's is distributed here: you bring your own iOS files and SDK, and their licences apply to you.

QuinceKit is not affiliated with, endorsed by or sponsored by Apple Inc. iOS and iPhone are trademarks of their owners.
