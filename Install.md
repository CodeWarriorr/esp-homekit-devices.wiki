# Introduction

RavenCore is an unified firmware for several Sonoff devices and others, with OTA updates and some user settings.

#### [Supported devices](https://github.com/RavenSystem/esp-homekit-devices/wiki/RavenCore#board-type-default-1)

[Future features](https://github.com/RavenSystem/esp-homekit-devices/wiki/TODO-List)

_Read this guide in other languages:_
- [Italian](https://www.twibuk.com/read-blog/22_guida-completa-in-italiano-del-firmware-ravencore.html)

# Installation with OTA

1. Download [otaboot.bin](https://github.com/HomeACcessoryKid/life-cycle-manager/releases/download/1.0.0/otaboot.bin), [rboot.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/rboot.bin) and [blank_config.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/blank_config.bin).
2. Connect your device to your FTDI adapter in flash-mode (Normally hold down device button while connecting).
3. Use [esptool.py](https://github.com/themadinventor/esptool) to flash it in your device:

First, erase flash:
```shell
esptool.py -p /dev/<your_ESPPort> erase_flash
```
_Normally, your ESPPort will be something like /dev/tty.USB0000_

Then, set your device in flash-mode again, and flash the new firmware:
```shell
esptool.py -p /dev/<your_ESPPort> --baud 115200 write_flash -fs 1MB -fm dout -ff 40m \
0x0 rboot.bin 0x1000 blank_config.bin 0x2000 otaboot.bin
```
Note: If you use an old version of esptool, you must change `-fs 1MB` to `-fs 8m`.

4. You must configure wifi network and OTA repository.
To configure wifi settings, device generates its own Wifi in AP mode. You must connect to it in order to setup your wifi network. Simply take your iOS device, go to Setting -> Wi-Fi, and search a SSID with **LCM-** followed of last MAC address, connect to it, and wait a few seconds until a web appears showing you all wifi networks that the device has found. Select yours, and enter password. **Don't touch Join button yet!!**

Now, you must configure OTA repository as well. It's very important that you configure it right, because you can not change it in the future (If you make a mistake, you must erase and flash device again).

* OTA repository:
```shell
RavenSystem/ravencore
```

* OTA binary file:
```shell
main.bin
```

5. To finish initial setup, click Join button and wait about 7 minutes until process finish (While installation is working, device doesn't show anything, and buttons don't work). After that, LED turns on for a couple of seconds and you will be able to add your accessory to your HomeKit ecosystem using Home App.

**_Note:_** _If installation fails, you must start all process again from step 2._

![OTA Config image](https://raw.githubusercontent.com/RavenSystem/ravensystem-media/master/OTA_config.png)

# Installation without OTA

Download **main.bin** from [Binary Releases](https://github.com/RavenSystem/ravencore/releases/latest), [rboot.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/rboot.bin) and [blank_config.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/blank_config.bin).

Then, continue with point 2 of [Installation with OTA](#installation-with-ota) replacing **otaboot.bin** with **main.bin**, and ignore OTA configuration part. 

# HomeKit setup
In your iOS device, open Home App and follow normal steps to add a new accessory.

**Pairing code:**

![Pairing code image](https://i.imgur.com/C2FdT39.jpg)
```shell
021-82-017
```
Pairing setup takes about 30 seconds. Once pairing has finished right, LED turns on for a few seconds.

**_Note:_** _If pairing fails, you can unpower your device, repower it, and start HomeKit setup again (Wifi settings keep configured)._