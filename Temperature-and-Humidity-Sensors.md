The HomeKit temperature and humidity sensors have a number of common options and
are grouped here.

| Type | Device Type |
|:----:|:------------|
| 22 | Temperature Sensor
| 23 | Humidity Sensor
| 24 | Temperature & Humidity Sensor


## Example

```json
{
  "c": { "l": 13 },
  "a": [{
    "t": 1,
    "0": { "r": [{ "g": 12, "v": 0  }] },
    "1": { "r": [{ "g": 12, "v": 1 }] },
    "b": [{ "g": 0 }],
    "s": 5
  }, {
    "t": 24,
    "g": 14,
    "n": 4,
    "j": 30,
    "z": -0.8
  }]
}
```
This is an example of a Sonoff TH10 unit with a temperature & humidity sensor
connected to GPIO 14 and an LED connected to GPIO 13 (`"l": 13`).
The device also has a switch output (`"t": 1`) connected to GPIO 12 with
actions `"0"` & `"1"`. The switch has a button connected to GPIO 0
(`"b": [{ "g": 0 }]`).

A second accessory, the temperature & humidity sensor accessory (`"t": 24`)
is attached to GPIO 14 (`"g": 14`) and is a Si7021 sensor (`"n": 4`). The
polling time has been set to 30 seconds (`"j": 30`) and to improve the accuracy
of the reading an offset of -0.8ºC is applied (`"z": -0.8`). No offset is being
applied to the humidity sensor.

causes
action `"1"` to be performed when activated (`"f1"`). 10 seconds later
action `"0"` will be performed because of the inching time option (`"i": 10`)

**NOTE: The following options are not needed in this example as they are the
default options but are included to make the example more readable:**
`"t": 1`, `"v": 0` & `"j": 30`


## Sensor Type
A variety of one-wire sensors are available and supported by HAA.

| Name | Type | Description |
|:----:|:-----|:------------|
| "n" | 1 | DHT11 |
| | 2 | **DHT22 Type 1 (_default_)** |
| | 3 | None |
| | 4 | Si7021 and DHT22 Type 2 |

The DHT22 sensor seems to be available in two forms; a new type branded as a
Sonoff product and older types branded as ASAIR and other names.
The older types should be configured as DHT22 Type 1 `"n": 2` and the newer Sonoff
branded type should be configured as a DHT22 Type 2 `"n": 4`.


## Digital Input GPIO

| Name | Value | Description |
|:----:|:-----:|:---|
| "g" | GPIO # | GPIO line the status LED is connected to

Home Accessory Architect only supports one-wire temperature and humidity sensors.
This is a mandatory option that specifies the GPIO the sensor is attached to.


## Actions

| Action | State | Description |
|:------:|:------|:------------|
| "5" | Sensor Error | Action to perform when there is a sensor error

Temperature and humidity sensors only have one action.


## Sensor Polling Time

| Name | Value | Description |
|:-----:|:----:|:------------|
| "j" | 30 | **Sensor is polled every 30 seconds (_default_)**
| | 3 to 65535 | Integer specifying the number of seconds between polls

A temperature and/or humidity sensor is polled on a regular basis to read the
latest values. These values are then posted to HomeKit. If this option is not
specified then the sensor will be polled once every 30 seconds.


## Temperature Offset

**NOTE: This option is NOT available for device type 23**

| Name | Value | Description |
|:-----:|:----:|:------------|
| "z" | 0.0 | **No offset is applied (_default_)**
| | -∞ < 0.0 > +∞ | Offset is added to temperature value read

The accuracy of the available one-wire sensors varies and may sometimes read
consistently higher or lower than the actual temperature. The temperature offset
option enables calibration of the sensor by specifying a positive or negative
offset to apply to the reading.

The option uses is a floating point value, accurate to 1 decimal place e.g. 1.1


## Humidity Offset

**NOTE: This option is NOT available for device type 22**

| Name | Value | Description |
|:-----:|:----:|:------------|
| "h" | 0.0 | **No offset is applied (_default_)**
| | -∞ < 0.0 > +∞ | Offset is added to humidity value read

The accuracy of the available one-wire sensors varies and may sometimes read
consistently higher or lower than the actual humidity. The humidity offset
option enables calibration of the sensor by specifying a positive or negative
offset to apply to the reading.

The option uses is a floating point value, accurate to 1 decimal place e.g. 1.1
