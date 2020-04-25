A HomeKit Thermostat. It requires a compatible sensor.

| Type | Device Type |
|:----:|:------------|
| 21 | Thermostat
| 25 | Thermostat with humidity sensor

The following configuration is available for thermostats:

<!-- markdownlint-disable MD013 -->
| Section | Name | Description |
|---------|:-----:|-------------|
| [Actions](#Actions) | "a" | The actions performed by the device
| [Digital Inputs](#Digital-Inputs) | "b" | GPIOs that invoke specific actions
| [State Inputs](#State-inputs) | "f[n]" | Inputs that trigger a fixed event
| [Initial State](#Initial-State) | "s" | State a switch accessory enters on boot
| [Sensor GPIO](#Sensor-GPIO) | "g" | GPIO line sensor is attached to
| [Sensor Type](#Sensor-Type) | "z" | Type of sensor attached to accessory
| [Sensor Polling Time](#Sensor-Polling-Time) | "j" |How often the temperature sense is read
| [Temperature Offset](#Temperature-Offset) | "z" | Correction offset to apply
| [Humidity Offset](#Humidity-Offset) | "h" | Correction offset to apply
| [Thermostat Type](#Thermostat-Type) | "w" | Type of thermostat connected to accessory
| [Minimum Temperature](#Minimum-Temperature) | "m" | Minimum temperature that can be set
| [Maximum Temperature](#Maximum-Temperature) | "x" | Maximum temperature that can be set
| [Deadband Temperature](#Deadband-Temperature) | "d" | Deadband/Hysteresis of thermostat
<!-- markdownlint-enable MD013 -->

# Example

```json
```

<!-- TODO:: Add an example here when you understand this more -->

# Actions

| Name | Action | Description |
|:------:|:------|:------------|
| "0" | All OFF | Turns off all components of the thermostat
| "1" | Thermostat ON, Heating OFF | Turn on thermostat but heating is in idle-mode
| "2" | Thermostat ON, Cooling OFF | Turn on thermostat but cooling is in idle-mode
| "3" | Thermostat ON, Heating ON | Thermostat is active and heating
| "4" | Thermostat ON, Cooling ON | Thermostat is active and cooling
| "5" | Sensor Error | Action to perform when there is a sensor error
| "6" | `"f3"` triggered | Addition actions
| "7" | `"f4"` triggered | Addition actions

Multiple actions are supported by a thermostat. The [Digital Outputs](Accessory-Configuration#Digital-Outputs)
`"r": [{}]` for each should be configured to attain the desired state.

# Sensor GPIO

Sensor GPIO is defined by the `"g"` object contained within the accessory object.

| Name | Value | Description |
|:----:|:-----:|:---|
| "g" | GPIO # | GPIO line the temperature sensor is connected to

Home Accessory Architect only supports one-wire temperature sensors.
This is a mandatory option that specifies the GPIO the sensor is attached to
e.g. `"g": 14`

# Sensor Type

Sensor type is defined by the `"n"` object contained within the accessory object.

A variety of one-wire sensors are available and supported by HAA.

<!-- markdownlint-disable MD013 -->
| Name | Type | Description |
|:----:|:-----|:------------|
| "n" | 1 | DHT11
| | 2 | **DHT22 (_default_)**
| | 3 | [DS18B20](https://sonoff.tech/product/accessories/ds18b20)
| | 4 | [Si7021](https://www.itead.cc/wiki/Sonoff_Sensor_Si7021) and [DHT22 Type 2](https://sonoff.tech/product/accessories/am2301) |
<!-- markdownlint-enable MD013 -->

Refer to [Sensor Type](Temperature-and-Humidity-Sensors#Sensor-Type) for
details of the sensors that are supported.

# Sensor Polling Time

Sensor polling time is defined by the `"j"` object contained within the
accessory object.

| Name | Value | Description |
|:-----:|:----:|:------------|
| "j" | 30 | **Sensor is polled every 30 seconds (_default_)**
| | 4 to 65535 | Integer specifying the number of seconds between polls

The thermostat temperature is polled on a regular basis to read the
latest values. These values are then posted to HomeKit. If this option is not
specified then the sensor will be polled once every 30 seconds.

# Temperature Offset

Temperature offset is defined by the `"z"` object contained within the accessory
object.

| Name | Value | Description |
|:-----:|:----:|:------------|
| "z" | 0.0 | **No offset is applied (_default_)**
| | -∞ < 0.0 > +∞ | Offset is added to temperature value read

The accuracy of the temperature sensor varies and may sometimes read
consistently higher or lower than the actual temperature. The temperature offset
option enables calibration of the sensor by specifying a positive or negative
offset to apply to the reading.

The option uses is a floating point value, accurate to 1 decimal place e.g. 1.1

# Humidity Offset

Humidity offset is defined by the `"h"` object contained within the accessory
object.

**NOTE: This option is available only for device type 25**

| Name | Value | Description |
|:-----:|:----:|:------------|
| "h" | 0.0 | **No offset is applied (_default_)**
| | -∞ < 0.0 > +∞ | Offset is added to humidity value read

The accuracy of the available one-wire sensors varies and may sometimes read
consistently higher or lower than the actual humidity. The humidity offset
option enables calibration of the sensor by specifying a positive or negative
offset to apply to the reading.

The option uses is a floating point value, accurate to 1 decimal place e.g. 1.1

# Thermostat Type

Thermostat type is defined by the `"w"` object contained within the accessory object.

| Name | Type | Description |
|:-----:|:----:|:------------|
| "w" | 1 | **Heater (_default_)**
| | 2 | Cooler
| | 3 | Heater and Cooler

This option is used to select the type of thermostat controlled by the
device.

# Minimum Temperature

Minimum temperature is defined by the `"m"` object contained within the
accessory object.

| Name | Value | Description |
|:-----:|:----:|:------------|
| "m" | 10.00 | **Set minimum temperature to 10ºC (_default_)**
| | -∞ < 0.00 > +∞ | Minimum temperature allowed

This option is used to set the minimum temperature in ºC you can set. The
value is a floating point variable accurate to 2 decimal places e.g. 10.04.

# Maximum Temperature

Maximum temperature is defined by the `"x"` object contained within the
accessory object.

| Name | Value | Description |
|:-----:|:----:|:------------|
| "x" | 38.00 | **Set maximum temperature to 38ºC (_default_)**
| | -∞ < 0.00 > +∞ | Maximum temperature allowed

This option is used to set the maximum temperature in ºC you can set. The
value is a floating point variable accurate to 2 decimal places e.g. 10.04.

# Deadband Temperature

Deadband temperature is defined by the `"d"` object contained within the
accessory object.

| Name | Value | Description |
|:-----:|:----:|:------------|
| "d" | 0.00 | **Set temperature deadband to 0ºC (_default_)**
| | -∞ < 0.00 > +∞ | Temperature deadband allowed

The `"d"` option is used to set the temperature deadband in ºC  to adjust how
thermostat works. The value is a floating point variable accurate to 2 decimal
places e.g. 10.04.

A thermostat deadband (or hysteresis) is designed to lag the inputs
from the environment for the purposes of saving you energy and saving your
air conditioner or furnace wear and tear from turning on and off frequently.

Setting a deadband of 3ºC (`"d": 3.00`) results in the thermostat requiring the
temperature to change by at least 3ºC before changing state again i.e. If the
maximum temperature is set to 22ºC then once the room reaches this temperature
it must fall to a temperature of 19ºC before switching the heater back on again.

# Accessory Notifications

The list of notifications `"m"` supported by a thermostat are as follows:

| Value | Notification |
|:-----:|:------------|
| 0.02  | **Thermostat OFF (_default_)**
| 0.03  | Thermostat ON
| 0.04  | Cooler mode
| 0.05  | Heater mode
| 0.06  | Auto mode
| XX.Y0 | Set heater temperature to XX.Yº
| XX.Y1 | Set cooler temperature to XX.Yº

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.
<!-- TODO:: Add examples and descriptions of what these notification are -->

# Initial State

Initial state is defined by the `"s"` object contained within the accessory object.

| Name | State | Description |
|:----:|:-----:|:------------|
| "s" | 0 | **OFF (_default_)**
| | 1 | Heating
| | 2 | Cooling
| | 4 | Defined by fixed state inputs
| | 5 | Last state before restart
| | 6 | Opposite to last state before restart

The initial state that a thermostat enters on boot can be set using the `"s"` option.

# Digital Inputs

Each thermostat accessory must have a button(s), or digital input(s) defined
to invoke the specified actions. The `"b"` option is used to define these.

See [Digital Inputs](Accessory-Configuration#Digital-Inputs) for
details on how to define this mandatory option.

# State Inputs

State inputs are defined by an `"f[n]"` object contained within the accessory
object. Where `[n]` is the number of the associated state.

| Name | Required State |
|:------:|:-----|
| "f0" | Thermostat `OFF`
| "f1" | Thermostat `ON`
| "f3" | Change target temperature by +0.5ºC
| "f4" | Change target temperature by -0.5ºC
| "f5" | Cooler mode `ON`
| "f6" | Heater mode `ON`
| "f7" | Auto mode `ON`

**NOTE: Fixed actions `"f5"`, `"f6"` & `"f7"` are only available when thermostat
type `3` is selected (`"w": 3`)**

Refer to [State Inputs](Accessory-Configuration#State-Inputs) for
more detail and examples.
