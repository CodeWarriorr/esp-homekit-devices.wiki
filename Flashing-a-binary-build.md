If you don't want to compile by yourself, you can flash a compiled binary from releases.

1. Download desired firmware file, rboot.bin and blank_config.bin from [releases](https://github.com/RavenSystem/esp-homekit-devices/releases).
2. Connect your device to your FTDI adapter in flash-mode (Normally hold down device button while connecting).
3. Use [esptool.py](https://github.com/themadinventor/esptool) to flash it in your device:

_Note: If you want to do a fresh install, first you must erase flash and then you must put your device in flash-mode again (If you only want to update your actual RavenSystem firmware to keep your settings, skip this step and proceed flashing new firmware):_
```shell
esptool.py -p <ESPPort> erase_flash
```
Flashing new firmware to your device:
```shell
esptool.py -p <ESPPort> --baud 115200 write_flash -fs 8m -fm dout -ff 40m \
0x0 rboot.bin 0x1000 blank_config.bin 0x2000 <firmware.bin>
```

For example:

```shell
esptool.py -p /dev/ttyUSB0 --baud 115200 write_flash -fs 8m -fm dout -ff 40m \
0x0 rboot.bin 0x1000 blank_config.bin 0x2000 Sonoff_Basic_v0.2.0.bin
```

4. Disconnect your device. Now it's ready to use.