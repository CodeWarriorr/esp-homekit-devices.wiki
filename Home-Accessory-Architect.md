# Introduction

Home Accessory Architect (aka HAA) is an advanced firmware for any device with an esp8266 controller, with OTA updates and fully customizable using a JSON string.

[Future features](https://github.com/RavenSystem/esp-homekit-devices/wiki/TODO-List)

# [Installation](Installation)

### Entering Setup Mode
Within 30 first seconds since device boots, wait about 5 seconds to allow device to boot completely, and then toggle any switch quickly, 10 times in 3 seconds.

### Reconnecting to Wifi network
If wifi network becomes unreachable, device will keep searching wifi automatically until it can connect again when wifi becomes available.

And when a power cycle occurs, device will try to connect to its known wifi network. If after 10 minutes wifi network is unreachable, device will enter Setup mode so you can connect to it and reconfigure settings.

# Setup Mode
This mode is used to configure device. You can setup Wifi settings, JSON config, and reset HomeKit ID accessory.

## JSON config:
To configure your device, it is necessary to create a JSON string that contains all information about accessories, GPIOs, button, relays, sensors, LEDs, displays...

Not all keys are mandatories, and default values will be applied when optional keys are not present.

JSON has 2 main sections: "c" and "a".
### "c" General Config
This section is optional, and default values will be used if you don't use it.

It contains info about general setup of device. Keys are:
#### "o" Log output:
- 0: Default. Disable logs.
- 1: Enable UART log output.

#### "l" Status LED:
- Set GPIO number where a status LED is connected.

...
I will continue writing this after...