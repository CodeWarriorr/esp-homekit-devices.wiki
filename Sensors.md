
Many HomeKit sensors have the same configurable options. The common sensors are
defined here along with their available options.

| Type | Device Type |
|:----:|:------------|
| 5 | Contact Sensor
| 6 | Occupancy Sensor
| 7 | Leak Sensor
| 8 | Smoke Sensor
| 9 | Carbon Monoxide Sensor
| 10 | Carbon Dioxide Sensor
| 11 | Filter Change Sensor
| 12 | Motion Sensor

The following configuration is available for sensors:

<!-- markdownlint-disable MD013 -->
| Section | Name | Description |
|---------|:-----:|-------------|
| [Actions](#Actions) | "a" | The actions performed by the device
| [State Inputs](#State-inputs) | "f[n]" | Inputs that trigger a fixed event
| [Accessory Notifications](#Accessory-Notifications) | "m" | Notifications to send to another accessory
<!-- markdownlint-enable MD013 -->

# Example

```json
{
  "c": { "l": 13},
  "a": [{
    "t": 1,
    "0": { "r": [{ "g": 12, "v": 0 }] },
    "1": { "r": [{ "g": 12, "v": 1 }] },
    "b": [{ "g": 0 }]
  }, {
    "t": 12,
    "i": 10,
    "f1": [{ "g": 14 }]
  }]
}
```

This is an example of a Sonoff Basic unit with a motion sensor (`"t": 12`)
connected to GPIO 14 (`"f1": [{ "g": 14 }]`) and an LED connected to GPIO 13
(`"l": 13`).
The device also has a switch output (`"t": 1`) connected to GPIO 12 with
actions `"0"` & `"1"`. The switch has a button connected to GPIO 0
(`"b": [{ "g": 0 }]`).

A second accessory, the motion sensor accessory (`"t": 12`) causes
action `"1"` to be performed when activated (`"f1"`). 10 seconds later
action `"0"` will be performed because of the inching time option (`"i": 10`)

**NOTE: The following options are not needed in this example as they are the
default options but are included to make the example more readable:**
`"t": 1` & `"v": 0`

# Actions

A sensor has two actions.

<!-- markdownlint-disable MD013 -->
| Action | State | Description |
|:------:|:------|:------------|
| "0" | Deactivated | This action should be performed when sensor is deactivated. This is the default action on boot.
| "1" | Activated | This action should be performed when sensor is activated
<!-- markdownlint-enable MD013 -->

The [Digital Outputs](Accessory-Configuration#Digital-Outputs)
`"r": [{}]` for each should be configured to attain the desired state.

# Accessory Notifications

The list of notifications `"m"` supported by a sensor are as follows:

| Value | Notification |
|:-----:|:------------|
| 0 | **Sensor DEACTIVATED (_default_)**
| 1 | Sensor ACTIVATED

Accessory notifications can be included as part of an action definition.
When an action occurs any one of the above notifications can be sent to
another accessory using the `"m"` option within the action object.

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.

# State Inputs

State inputs are defined by an `"f[n]"` object contained within the accessory
object. Where `[n]` is the number of the associated state.

| Name | Event |
|:------:|:-----|
| "f0" | Sensor deactivated
| "f1" | Sensor activated

Additionally an accessory can have button(s) or digital input(s) associated with
a specific state. When a specific state occurs then a fixed HomeKit event is
triggered.

Refer to [State Inputs](Accessory-Configuration#State-Inputs) for
more detail and examples.
