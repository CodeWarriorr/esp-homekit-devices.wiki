# Introduction

KellyTron is a Shelly-1 firmware with native HomeKit, OTA updates and some user settings.

This project uses the Apple HomeKit accessory server library [ESP-HomeKit](https://github.com/maximkulkin/esp-homekit) from [@MaximKulkin](https://github.com/maximkulkin) for [ESP-OPEN-RTOS](https://github.com/SuperHouse/esp-open-rtos). And it uses the OTA update system [Life-Cycle-Manager (LCM)](https://github.com/HomeACcessoryKid/life-cycle-manager) from [@HomeACessoryKid](https://github.com/HomeACcessoryKid).

[Future features](https://github.com/RavenSystem/esp-homekit-devices/wiki/TODO-List)

# Installation with OTA

1. Download [otaboot.bin](https://github.com/HomeACcessoryKid/ota/releases/download/0.1.0/otaboot.bin), [rboot.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/rboot.bin) and [blank_config.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/blank_config.bin).
2. Connect your device to your FTDI adapter in flash-mode (wiring GPIO0 and GND before connecting).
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
To configure wifi settings, device generates its own Wifi in AP mode. You must connect to it in order to setup your wifi network. Simply take your iOS device, go to Setting -> Wi-Fi, and search a SSID with **OTA-** followed of last MAC address, connect to it, and wait a few seconds until a web appears showing you all wifi networks that the device has found. Select yours, and enter password. **Don't touch Join button yet!!**

Now, you must configure OTA repository as well. It's very important that you configure it right, because you can not change it in the future (If you make a mistake, you must erase and flash device again).

* OTA repository:
```shell
RavenSystem/kellytron
```

* OTA binary file:
```shell
main.bin
```

5. To finish initial setup, click Join button and wait about 7 minutes until process finish.

**_Note:_** _If installation fails, you must start all process again from step 2._

# Installation without OTA

Download **main.bin** from [Binary Releases](https://github.com/RavenSystem/kellytron/releases/latest), [rboot.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/rboot.bin) and [blank_config.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/blank_config.bin).

Then, continue with point 2 of [Installation with OTA](#installation-with-ota) replacing **otaboot.bin** with **main.bin**, and ignore OTA configuration part. 

# HomeKit setup
In your iOS device, open Home App and follow normal steps to add a new accessory.

**Pairing code:**
```shell
021-82-017
```
Pairing setup takes about 60 seconds. Once pairing has finished right, relay will do some clicks (only if Shelly-1 is connected to 230VAC).

**_Note:_** _If pairing fails, you can unpower your device, repower it, and start HomeKit setup again (Wifi settings keep configured)._

### Resetting device to factory defaults
To perform a factory reset, toggle external switch quickly, 13 times in 3 seconds. After relay will do some clicks. Now all configured settings has been removed and device is restarting. This removes HomeKit and wifi settings, and your device will go to Access Point mode next time in order to reconfigure wifi (Now device is called **KellyTron-** followed of last MAC address), but NOT remove OTA repo settings.

# User settings
KellyTron can be customized using [Eve for HomeKit](https://itunes.apple.com/us/app/eve-for-homekit/id917695792) App.

## Common Settings
### Show Setup [Default: OFF]
Reboot required when changed. An automatic reboot is performed when set to ON after 5 secs.

Show a virtual accessory that let you to configure your main accessory.

**It is highly recommended that you disable it when you finish the configuration.**

### Reboot [Default: OFF]
When set to ON, a reboot is performed after 5 secs.

### Firmware Update [Default: OFF]
When set to ON, after 5 secs device reboot and load OTA firmware that search for new version of firmware in GitHub. If a new version is found, it will be downloaded and installed (This process can take some minutes). After you activate it, close EVE App, open Home App and wait until accessory become responsive again.

Sometimes, device keep in OTA process (no AP mode and no response). If your device is connected to 230VAC, and you toggle switch and relay doesn't turn on, device is in OTA, and the only way without refresh is to wait 5 minutes, power off and on again, and wait 5 minutes, doing this until device button turn on led again, indicating that device has loaded KellyTron firmware instead OTA firmware.

You can check the firmware version number in details of your device, in Home App.

If you flash Sonoff RavenCore firmware directly without OTA procedure, this option will not be available.

### Init State SW1 [Default: 0]
This option let you to setup initial state of each switch:

0. Off
1. On
2. Last state
3. Opposite to last state
