# ESP HomeKit Devices

Add native HomeKit support, OTA updates and some user settings to several Sonoff devices and Shelly-1. This means that bridges like HomeBridge are not necessary.

This project uses the Apple HomeKit accessory server library [ESP-HomeKit](https://github.com/maximkulkin/esp-homekit) from [@MaximKulkin](https://github.com/maximkulkin) for [ESP-OPEN-RTOS](https://github.com/SuperHouse/esp-open-rtos). And it uses the OTA update system [Life-Cycle-Manager (LCM)](https://github.com/HomeACcessoryKid/life-cycle-manager) from [@HomeACessoryKid](https://github.com/HomeACcessoryKid).

This work is focused on specific devices, like several Sonoff devices and Shelly-1. Any suggestion is welcome, but only official Apple HomeKit characteristics will be considered (Those that work with stock Apple Home App), and custom HomeKit characteristics that use third-party Apps will be rejected.

## Available Firmwares:
* All-In-One Sonoff Firmware: [RavenCore](RavenCore)
* Shelly-1 Firmware: [KellyTron](KellyTron)

## About issues:
- Before opening a new issue, check if there is another of same topic.
- If you have bugs, please, attach a .txt file with logs. Read [how to capture logs from your device](https://github.com/RavenSystem/esp-homekit-devices/wiki/Build-instructions#capture-logs)

Although already forbidden by the sources and subsequent licensing, it is not allowed to use or distribute this software for a commercial purpose.