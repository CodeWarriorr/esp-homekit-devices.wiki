## RavenCore
#### 0.5.7 Done tasks
- Enable very first TH sensor read on boot.
- Custom option to configure time for the relay to be pulled in Garage Door when activating.
- Restring factory reset to first 120 seconds since device boots.
- Add option to factory reset toggling switch1 10 times within 3 seconds.
- Add obstruction sensor to Garage Door.
- Optimize code to reduce flash size.
- Improve way to store custom settings.
- Add Shelly-1 (Dev type 12) and Shelly-2 (Dev type 13) support, with automatic detection based on flash size. (Shelly devices have 2MB flash)
- Improve External Toggle mechanism for dev type 1 (AKA GPIO14 Toggle): Now you can select between these working styles: 0 off, 1 button, 2 toggle.
- Add new External Toggle to Device type 2.
- Board type 2 now has button and relay GPIOs swapped for device type 10 (ESP-01).

#### 0.5.X
- Custom option to set offset temperature for calibrating.
- Custom option to set offset humidity for calibrating.
- Custom option to change relays to reverse output.

#### 0.6.0
- Alarm, motion, occupancy, water leak... sensor device.

#### Future versions:
- Window rolling shutter, for Sonoff Dual.
- Garage Door with up and down buttons, for Sonoff Dual.
- Sonoff B1 support, and maybe others RGB lights.
- Lock Mechanism.
- Humidifier.
- Dimmer.