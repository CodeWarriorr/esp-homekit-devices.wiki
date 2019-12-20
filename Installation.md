**[Go to Third-Party Installation Tools](https://github.com/RavenSystem/esp-homekit-devices/wiki/Installation#third-party-installation-tools)**

# Installation with OTA

1. Download [otaboot.bin](https://github.com/HomeACcessoryKid/life-cycle-manager/releases/download/1.0.0/otaboot.bin), [rboot.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/rboot.bin) and [blank_config.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/blank_config.bin).
2. Connect your device to your FTDI adapter in flash-mode (Normally hold down
device button while connecting).
3. Use [esptool.py](https://github.com/themadinventor/esptool) to flash it in
your device:

    First, erase flash:

    ```shell
    esptool.py -p /dev/<your_ESPPort> erase_flash
    ```

    _Normally, your ESPPort will be something like /dev/tty.USB0000_

    Then, set your device in flash-mode again, and flash the new firmware:

    ```shell
    esptool.py -p /dev/<your_ESPPort> --baud 115200 write_flash -fs 1MB -fmdout -ff 40m \
    0x0 rboot.bin 0x1000 blank_config.bin 0x2000 otaboot.bin
    ```

    Note: If you use an old version of esptool, you must change `-fs 1MB` to `-fs 8m`.

4. You must configure WiFi network and OTA repository.
To configure WiFi settings, device generates its own WiFi in AP mode. You must
connect to it in order to setup your WiFi network. Simply take your iOS device,
go to Setting -> WiFi, and search a SSID with **LCM-** followed of last MAC
address, connect to it, and wait a few seconds until a web appears showing
you all WiFi networks that the device has found. Select yours, and enter
password. **Don't touch Join button yet!!**

Now, you must configure OTA repository as well. It's very important that you
configure it right, because you can not change it in the future (If you make a
mistake, you must erase and flash device again).

* OTA repository for **Home Accessory Architect**:

```shell
RavenSystem/haa
```

* OTA repository for **RavenCore** (DEPRECATED):

```shell
RavenSystem/ravencore
```

* OTA binary file:

```shell
main.bin
```

5. To finish initial setup, click Join button and wait about 7 minutes until
process finish (While installation is working, device doesn't show anything,
and buttons don't work). After that, LED turns on for a couple of seconds and
you will be able to add your accessory to your HomeKit ecosystem using Home App.

**_Note:_** _If installation fails, you must start all process again from step 2._

![OTA Config image](https://raw.githubusercontent.com/RavenSystem/ravensystem-media/master/OTA_config.png)

# Installation without OTA

Download Home Accessory Architect **main.bin** from [HAA Binary Releases](https://github.com/RavenSystem/haa/releases/latest) or RavenCore **main.bin** from [RavenCore Binary Releases](https://github.com/RavenSystem/ravencore/releases/latest), [rboot.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/rboot.bin) and [blank_config.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/blank_config.bin).

Then, continue with point 2 of [Installation with OTA](#installation-with-ota)
replacing **otaboot.bin** with **main.bin**, and ignore OTA configuration part.

# Third-Party Installation Tools

Following software can be use to install HAA firmware. It is developed and
supported by their respective authors. If you have any suggestion or issue,
feel free to contact them in their GitHub repositories.
- [vglucas' HomeKitFlasher Tool (MS Windows)](https://github.com/vglucas/HomeKitFlasher/releases/latest)
- [Tuya-Convert OTA Version](https://www.reddit.com/r/HomeKit/comments/dwiaws/flashing_tuya_devices_to_be_supported_natively/)

# HomeKit setup

Once you configure your JSON string in Home Accessory Architect firmware using
its [Setup Mode](Home-Accessory-Architect#setup-mode), you will can pair your
device with HomeKit.

In your iOS device, open Home App and follow normal steps to add a new accessory.

**HAA QR-Code:**

![HAA](https://raw.githubusercontent.com/RavenSystem/ravensystem-media/master/haa_qrcode.png)

**RaveCore Normal Code:**

![Pairing code image](https://i.imgur.com/C2FdT39.jpg)

```shell
021-82-017
```

Pairing setup takes about 30 seconds.

**_Note:_** _If pairing fails, you can un-power your device, re-power it, and
start HomeKit setup again (WiFi settings keep configured)._