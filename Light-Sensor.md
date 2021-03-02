The HomeKit light sensors have a number of common options and
are grouped here.

| Type | Device Type |
|:----:|:------------|
| 50 | Light Sensor

The following configuration is available for temperature and humidity sensors:

<!-- markdownlint-disable MD013 -->
| Section | Key | Description |
|---------|:-----:|-------------|
| [Wildcard Actions](#Wildcard-Actions) | "y[n]" | Perform an action when an accessory reaches a target lux value
| [Sensor Type](#Sensor-Type) | "n" | Type of sensor attached to accessory
| [Resistor Value](#Resistor-Value) | "re" | 
| [Power Value](#Power-Value) | "po" | 
| [Sensor Polling Time](#Sensor-Polling-Time) | "j" | Frequency sensor is read
| [Light Sensor Factor](#Light-Sensor-Factor) | "f" | Correction factor to apply
| [Light Sensor Offset](#Light-Sensor-Offset) | "o" | Correction offset to apply
<!-- markdownlint-enable MD013 -->

# Example 1

<!-- spellchecker: disable -->
```json
{
  "c": { "l": 13 },
  "a": [{
    "t": 30,
    "n": 0,
    "f": 14357564.33,
    "po": 1.396066767,
    "re": 8550
  }]
}
```
<!-- spellchecker: enable -->

# Sensor Type

Sensor type is defined by the `"n"` key contained within the accessory object.

A variety of one-wire sensors are available and supported by HAA.

<!-- markdownlint-disable MD013 -->
| Key | Type | Description |
|:---:|:----:|:-------------|
| "n" | 0 | 
|     | 1 | 
<!-- markdownlint-enable MD013 -->

# Sensor Polling Time

Sensor polling time is defined by the `"j"` key contained within the
accessory object.

| Key | Value | Description |
|:-----:|:----:|:------------|
| "j" | 3 | **Sensor is polled every 30 seconds (_default_)**
| | 0.1 to 65535 | Float specifying the number of seconds between polls

A light sensor is polled on a regular basis to read the
latest values. These values are then posted to HomeKit. If this option is not
specified then the sensor will be polled once every 3 seconds.

# Light Sensor Factor

Light sensor factor is defined by the `"f"` key contained within the accessory
object.

| Key | Value | Description |
|:-----:|:----:|:------------|
| "f" | 1 | **No factor is applied (_default_)**
| | -∞ < 0.0 > +∞ | factor is applied to lux value read

The option uses is a floating point value, accurate to 1 decimal place e.g. 1.1


# Light Sensor Offset

Light sensor offset is defined by the `"o"` key contained within the accessory
object.

| Key | Value | Description |
|:-----:|:----:|:------------|
| "o" | 0.0 | **No offset is applied (_default_)**
| | -∞ < 0.0 > +∞ | Offset is added to lux value read

The option uses is a floating point value, accurate to 1 decimal place e.g. 1.1

# Wildcard Actions

Wildcard Actions `"y[n]"` are supported by this accessory.
The supported list is:

| Key | Action |
|:------:|:-----|
| "y0" | Trigger action when accessory reaches a specific temperature
| "y1" | Trigger action when accessory reaches a specific humidity

Refer to [Wildcard Actions](Accessory-Configuration#Wildcard-Actions) for
more detail.
