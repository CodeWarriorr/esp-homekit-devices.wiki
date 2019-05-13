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
- Default: none.
- Set GPIO number where a status LED is connected.

#### "i" Inverted status LED:
- 0: Default. Normal.
- 1: Inverted.

### "a" Accessories
This section is mandatory. It contains an array of HomeKit accessories.

#### "t" Type:
Select accessory type:
- 1: Default. Switch.
- 2: Outlet.
- 3: ...

Depending of selected accessory type, there will be different options to configure.

## Type 1:
A standard HomeKit switch.

### "r": Array of relays attached to the switch.
Each relay has these options:

#### "g": Relay GPIO:
- Mandatory. GPIO connected to relay.

#### "i": Inverted relay:
- 0: Default. Normal.
- 1: Inverted.

### "b": Array of buttons attached to the switch.
Each button has these options:

#### "g": Button GPIO:
- Mandatory. GPIO connected to the button.

#### "i": Inverted button:
- 0: Default. Normal.
- 1: Inverted.

#### "t": Press type:
You can have a same button (same GPIO) with different type attached to different accessories or functions.

- 0: Single press, opposite to 1.
- 1: Default. Single press.
- 2: Double press.
- 3: Long press.
- 4: Very long press.
- 5: Hold press.

