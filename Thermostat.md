A HomeKit Thermostat. It requires a compatible sensor.

| Type | Device Type |
|:----:|:------------|
| 21 | Thermostat

## Example

```json
```

<!-- TODO:: Add an example here when you understand this more -->

## Sensor Type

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

## Digital Input GPIO

| Name | Value | Description |
|:----:|:-----:|:---|
| "g" | GPIO # | GPIO line the status LED is connected to

Home Accessory Architect only supports one-wire temperature sensors.
This is a mandatory option that specifies the GPIO the sensor is attached to.

## Actions

| Name | Action | Description |
|:------:|:------|:------------|
| "0" | All OFF | Turns off all components of the thermostat
| "1" | Thermostat ON, but heating OFF | Turn on thermostat but for cooling only
| "2" | Thermostat ON, cooling OFF | Turn on thermostat but for heating only
| "3" | Heating ON | Turn on heater and ignore the thermostat temperature
| "4" | Cooling ON | Turn on cooler and ignore the thermostat temperature
| "5" | Sensor Error | Action to perform when there is a sensor error

Multiple actions are supported by a thermostat. The [digital output array](Accessory-Configuration#digital-output-array)
`"r": [{}]` for each should be configured to attain the desired state.

## Accessory Notifications

The list of notifications supported by a thermostat are as follows:

| Value | Notification |
|:-----:|:------------|
| 0.01 | **Thermostat OFF (_default_)**
| 0.02 | Thermostat ON
| 0.03 | Heater mode
| 0.04 | Cooler mode
| 0.05 | Auto mode
| XX.Y0 | Set heater temperature to XX.Yº
| XX.Y1 | Set cooler temperature to XX.Yº

Accessory notifications can be included as part of an action definition.
When an action occurs any one of the above notifications can be sent to
another accessory using the `"m"` option within the action object.

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.
<!-- TODO:: Add examples and descriptions of what these notification are -->

## Initial State

| Name | State | Description |
|:----:|:-----:|:------------|
| "s" | 0 | **OFF (_default_)**
| | 1 | Heating
| | 2 | Cooling
| | 4 | Defined by fixed state inputs
| | 5 | Last state before restart
| | 6 | Opposite to last state before restart

The initial state that a switch enters on boot can be set using the `"s"` option.

## Temperature Offset

| Name | Value | Description |
|:-----:|:----:|:------------|
| "z" | 0.0 | **No offset is applied (_default_)**
| | -∞ < 0.0 > +∞ | Offset is added to temperature value read

The accuracy of the temperature sensor varies and may sometimes read
consistently higher or lower than the actual temperature. The temperature offset
option enables calibration of the sensor by specifying a positive or negative
offset to apply to the reading.

The option uses is a floating point value, accurate to 1 decimal place e.g. 1.1

## Thermostat Type

| Name | Type | Description |
|:-----:|:----:|:------------|
| "w" | 1 | **Heater (_default_)**
| | 2 | Cooler
| | 3 | Heater and Cooler

The `"w"'` option is used to select the type of thermostat controlled by the
device.

## Minimum Temperature

| Name | Value | Description |
|:-----:|:----:|:------------|
| "m" | 10.00 | **Set minimum temperature to 10ºC (_default_)**
| | -∞ < 0.00 > +∞ | Minimum temperature allowed

The `"m"` option is used to set the minimum temperature in ºC you can set. The
value is a floating point variable accurate to 2 decimal places e.g. 10.04.

## Maximum Temperature

| Name | Value | Description |
|:-----:|:----:|:------------|
| "x" | 38.00 | **Set maximum temperature to 38ºC (_default_)**
| | -∞ < 0.00 > +∞ | Maximum temperature allowed

The `"x"` option is used to set the maximum temperature in ºC you can set. The
value is a floating point variable accurate to 2 decimal places e.g. 10.04.

## Temperature Deadband to adjust how thermostat works

| Name | Value | Description |
|:-----:|:----:|:------------|
| "d" | 0.00 | **Set temperature deadband to 0ºC (_default_)**
| | -∞ < 0.00 > +∞ | Temperature deadband allowed

The `"d"` option is used to set the temperature deadband in ºC  to adjust how
thermostat works. The value is a floating point variable accurate to 2 decimal
places e.g. 10.04.

# Sensor Polling Time

| Name | Value | Description |
|:-----:|:----:|:------------|
| "j" | 30 | **Sensor is polled every 30 seconds (_default_)**
| | 3 to 65535 | Integer specifying the number of seconds between polls

The thermostat temperature is polled on a regular basis to read the
latest values. These values are then posted to HomeKit. If this option is not
specified then the sensor will be polled once every 30 seconds.

## Digital Inputs Array

Each thermostat accessory must have a button(s), or digital input(s) defined
to invoke the specified actions. The `"b"` option is used to define these.
See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this mandatory option.

## State Inputs

| Name | Event |
|:------:|:-----|
| "f0" | Thermostat `OFF`
| "f1" | Thermostat `ON`
| "f2" | Change target temperature by +0.5ºC
| "f3" | Change target temperature by -0.5ºC
| "f4" | Heater mode `ON`
| "f5" | Cooler mode `ON`
| "f6" | Auto mode `ON`

Additionally an accessory can have button(s) or digital input(s) associated with
a specific state. When a specific state occurs then a fixed HomeKit event is
triggered.

**NOTE: Fixed actions `"f4"`, `"f5"` & `"f6"` are only available when thermostat
type `3` is selected (`"w": 3`)**

Refer to [State Inputs](Accessory-Configuration#State-Inputs) for
more detail and examples.

See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this option.

See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this option.
