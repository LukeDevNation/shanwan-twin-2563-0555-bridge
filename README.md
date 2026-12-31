# ShanWan Twin USB 2563:0555 Compatibility Bridge

USB HID bridge for ShanWan Twin USB 2563:0555 wireless receivers on Android TV boxes and Android devices.

Repository: https://github.com/LukeDevNation/shanwan-twin-2563-0555-bridge

## Problem

Generic 2.4 GHz wireless receivers for two controllers (ShanWan, `2563:0555`), common in Game Stick-style consoles, are detected by Android as a joystick but do not deliver button presses. This is not a button mapping problem: the events do not reach the input subsystem.

On Windows 10 the same receiver works. It first appears as `2563:0555`, disconnects by itself, and comes back as `0810:0001`. On Android TV boxes and other devices it sometimes does not. This reinforces that the problem does not depend only on the Android version, but on how the host USB controller and kernel perform enumeration and how the receiver firmware expects that sequence. The most logical solution is to change the main controller: use an intermediate USB host that talks to the receiver and presents Android with a standard HID device, instead of trying to make the TV box or phone kernel negotiate directly with the original receiver.

## The receiver

- On Android it appears as `2563:0555` (ShanWan). Android reports 8 axes and 24 buttons; `getevent` shows no events.
- On Windows 10 it first appears as `2563:0555`, disconnects by itself, and comes back as `0810:0001`. In that second identity both controllers work and 8-byte reports are received every ~8 ms.

## Tested hardware

| Device | Android | Result |
|---|---|---|
| RK3328 TV box (kernel 4.4.179) | 10 | Fails. `EOVERFLOW` (-75) every ~8 ms |
| Samsung DeX | 9 | Fails |
| Honor | 14 | Fails |
| Xiaomi | 14 | Fails |
| Intel xHCI PC | Windows 10 | Works after re-enumerating to `0810:0001` |

These are results from our hardware; they do not imply the same behavior on all Android versions.

## Probable cause

The receiver firmware appears to be a two-stage device that chooses its identity based on the length used by the host for the initial configuration descriptor request. Windows asks for `wLength=255` from the start; Linux and Android start with 9. Under Android the receiver stays at `2563:0555` and the kernel discards the data due to `EOVERFLOW`.

Precedent in the Linux kernel for the sibling model `2563:0575` (not for `0555`): quirk `USB_QUIRK_WINDOWS_CONFIG_REQ_SIZE`, which forces a 255-byte initial configuration request. It is not proven that the same sequence solves Android on `2563:0555`; it is a working hypothesis.

Reference: https://github.com/Tupapa2712/AnyLink360/issues/53

## Proposed solution

USB bridge with a Raspberry Pi Pico RP2040:

```
ShanWan receiver 2563:0555
        | USB
Raspberry Pi Pico (USB host)
        | decodes HID, separates report ID 1 and 2
Two independent HID gamepad interfaces
        | USB
Android (TV box / phone / tablet)
```

The Pico acts as USB host toward the receiver, imitates the enumeration sequence the firmware expects, and forces the transition `2563:0555 -> 0810:0001`. Then it decodes the 8-byte HID reports, separates controller 1 (report ID 1) and controller 2 (report ID 2), and presents itself to Android as two independent HID gamepad interfaces. Android never sees the original receiver.

No root, no firmware or partition changes, no kernel rebuild, no mapping apps.

Code base: Pico-PIO-USB and TinyUSB, with two HID interfaces.

## Status

- Firmware in development. It compiles.
- Not yet tested on a physical Pico.
- Experimental solution.
- Final compatibility depends on the Android device supporting USB OTG and standard HID gamepads; it must be validated per vendor and version.

## Download

The file `twin-pad-bridge.zip` is attached in the **Releases** section of this repository:

https://github.com/LukeDevNation/shanwan-twin-2563-0555-bridge/releases

- ZIP password: `123456`
- Contents: code, wiring, and instructions.

If the Releases section is empty, the file is also available in the repository root as `twin-pad-bridge.zip`.

## If you have a Pico and this receiver

Test the firmware and share your results. Open an issue with:

- TV box / phone model and Android version
- `dmesg | grep -i usb` output
- `getevent -l` output (or note that it shows no events)
- Observed VID/PID before and after connection

Issue tracker: https://github.com/LukeDevNation/shanwan-twin-2563-0555-bridge/issues

## Contributing

Issues and pull requests are welcome. If you find a vendor or Android version where it works, please document it.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for the full text.

Copyright (c) 2026 LukeDevNation