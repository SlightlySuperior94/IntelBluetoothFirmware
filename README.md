# IntelBluetoothFirmware

![CI](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/workflows/CI/badge.svg)

- **English**
- [简体中文](/.github/README-zh_Hans.md)

> [!IMPORTANT]
> The **LE Data Length Change fix** in this fork — which clears bluetoothd's `LE_READY_WAIT_FOR_LENGTH` stall so BLE HID devices bind on macOS Tahoe ([#514](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/issues/514)) — was **written by Claude, an AI assistant**. It is provided as-is, with no warranty: you are responsible for reviewing, testing, and using it at your own risk.

## Intro

IntelBluetoothFirmware is a Kernel Extension that uploads Intel Wireless Bluetooth Firmware to provide native Bluetooth in macOS.
The firmware binary files are from the Linux Open Source Project.

After several months of public testing, it appears that the Kext is working well and stable.

[![Join the chat at https://gitter.im/OpenIntelWireless/itlwm](https://badges.gitter.im/OpenIntelWireless/IntelBluetoothFirmware.svg)](https://gitter.im/OpenIntelWireless/IntelBluetoothFirmware?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## In this fork: no more kernel panic when the controller doesn't answer

This is [lshbluesky's version 2.5.4](https://github.com/lshbluesky/IntelBluetoothFirmware) with one fix added.

**The problem.** After a wake, the Bluetooth controller sometimes doesn't answer the driver's first command. The driver gave up after two seconds but left the cancelled USB read running. Its result was then written into memory that was already in use for something else, and macOS stopped with the panic `Kernel stack memory corruption detected` and `IntelBluetoothOpsGen3::setup` in the backtrace.

**The fix.** The driver now waits until the cancelled read has really ended. It also asks once more for the controller's version before it gives up. Nothing changes when the controller answers normally.

| | |
|---|---|
| Tested on | Dell XPS 15 9550 with an Intel Wi-Fi 6 AX200 (USB `8087:0029`), macOS Tahoe 26.7.4 and 26.7.5: one such panic before the fix, none since (24 to 31 December 2026) |
| Checked for this fork | it builds with Xcode 16.4 |
| Not tested | other cards and macOS versions, including the older cards (`IntelBluetoothOpsGen2`), which use the same corrected read function |
| Not fixed | a controller that stays silent: Bluetooth is then off until the next start |

**Install.** Same as the original: replace your `IntelBluetoothFirmware.kext` in `EFI/OC/Kexts` with the one you built. Your `config.plist` stays as it is. The [documentation](#documentation) below covers the rest.

**Build.** You need a Mac with Xcode. These are the steps of the project's own [workflow](.github/workflows/main.yml):

```sh
git clone https://github.com/SlightlySuperior94/IntelBluetoothFirmware.git
cd IntelBluetoothFirmware
git clone --depth=1 https://github.com/acidanthera/MacKernelSDK.git
git clone --depth=1 https://github.com/acidanthera/Lilu.git
(cd Lilu && ln -s ../MacKernelSDK MacKernelSDK && xcodebuild -configuration Debug -arch x86_64 && cp -R build/Debug/Lilu.kext ..)
xcodebuild -alltargets -configuration Release
```

The kexts are then in a zip in `build/Release`.

The fix was written with the help of Claude (an AI). It is under the same license as the project, [GPLv3](LICENSE); all credit for the driver goes to the people under [Credits](#credits).

If you try it, please open an [issue](../../issues) and say which laptop and which macOS version it worked on, or didn't.

## Documentation

**Please read the docs carefully before using the Kernel Extensions or submitting an Issue Report!**

- [Supported Devices](https://openintelwireless.github.io/IntelBluetoothFirmware/Compat.html)
- [Installation](https://openintelwireless.github.io/IntelBluetoothFirmware/Installation.html)
- [Frequently Asked Questions](https://openintelwireless.github.io/IntelBluetoothFirmware/FAQ.html)
- [Troubleshooting](https://openintelwireless.github.io/IntelBluetoothFirmware/Troubleshooting.html)

## Credits

- [torvalds/linux](https://github.com/torvalds/linux)
- [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM)
