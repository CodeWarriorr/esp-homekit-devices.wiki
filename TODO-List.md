## HomeKit Accessory Architect
A new firmware with advanced setup:
- New way to configure device: It will add new system to customize your device selecting from 1 to 4 services (or maybe more), between switches, sockets, water valves, sensors... replacing actual device types (Garage door will be kept). Any combination of these services will can be used, customizing GPIOs and internal pull-up resistors for relays, buttons, switches and sensors.
- Two operating modes: Normal and Setup: In Normal mode, settings are loaded and HK accessories are generated. In Setup mode, a web page is accessible to configure device. A restart will be needed to change between modes.

- Air conditioner and heater will be added as individual services (1 relay).
- Thermostat will require 2 relays (one for heating, another for cooler).

Features to add:
- Alarm, motion, occupancy, water leak... sensor device.
- Auto turn off switch after user defined time.
- Window rolling shutter, for Sonoff Dual and Shelly2.
- Garage Door with up and down buttons, for Sonoff Dual.
- Sonoff B1 support, and maybe others RGB lights.
- Lock Mechanism.
- Humidifier.
- Dimmer.
- Sonoff IFan02.

## RavenCore
This firmware will be updated only to fix bugs. No new big features will be added.

#### 0.8.0
- https://github.com/RavenSystem/esp-homekit-devices/issues/267
- https://github.com/RavenSystem/esp-homekit-devices/issues/289
- https://github.com/RavenSystem/esp-homekit-devices/issues/310
- https://github.com/RavenSystem/esp-homekit-devices/issues/319
- https://github.com/RavenSystem/esp-homekit-devices/issues/321 UNFINISHED