## Home Accessory Architect

#### Next versions:
- Accessory type 3: Stateless programmable button.
- Inching mode in switches/outles and relays.
- Custom interferences filter buttons.
- Wifi status LED.
- Custom initial states.
- ...

## RavenCore
This firmware will be updated only to fix bugs. No new big features will be added.

#### 0.8.X
- Attach Dummy Switch to Garage Door and Lock Mechanism.
- Possible bug fixes.

#### 0.9.0
- Device type 16:
```
// Sensors
#define CONTACT_SENSOR                  0
#define MOTION_SENSOR                   1
#define OCCUPANCY_SENSOR                2
#define LEAK_SENSOR                     3
#define SMOKE_SENSOR                    4
#define CARBON_MONOXIDE_SENSOR          5
#define CARBON_DIOXIDE_SENSOR           6
#define FILTER_CHANGE_SENSOR            7
```