# Introduction

Home Accessory Architect (aka HAA) is an advanced firmware for any device with an esp8266 controller, with OTA updates and fully customizable using a JSON string.

[Future features](https://github.com/RavenSystem/esp-homekit-devices/wiki/TODO-List)

# [Installation](Installation)

### Entering Setup Mode
Within 30 first seconds since device boots, wait about 5 seconds to allow device to boot completely, and then toggle any switch quickly, 10 times in 3 seconds.

### Reconnecting to Wifi network
If wifi network becomes unreachable, device will keep searching wifi automatically until it can connect again when wifi becomes available.

And when a power cycle occurs, device will try to connect to its known wifi network. If after 10 minutes wifi network is unreachable, device will enter Setup mode so you can connect to it and reconfigure settings.

# Configuration
