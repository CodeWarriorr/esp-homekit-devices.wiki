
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
| Section | Key | Description |
|---------|:-----:|-------------|
| [Actions](#Actions) | "a" | The actions performed by the accessory
| [State & Status Inputs](#State-and-Status-Inputs) | "f[n]" & "g[n]" | Inputs that manage accessory state
| [Wildcard Actions](#Wildcard-Actions) | "y[n]" | Perform an action when an accessory reaches a target value
| [Accessory Notifications](#Accessory-Notifications) | "m" | Notifications to send to another accessory
| [Initial State](#Initial-State) | "s" | State a switch accessory enters on boot
<!-- markdownlint-enable MD013 -->

# Example

```json
{
  "c": { "l": 13},
  "a": [
    "t": 12,
    "i": 10,
    "0": { "r": [{ "g": 16, "v": 0 }] },
    "1": { "r": [{ "g": 16, "v": 1 }] },
    "f1": [{ "g": 14 }]
  }]
}
```

This is an example of a Sonoff Basic unit with a motion sensor (`"t": 12`)
connected to GPIO 14 (`"f1": [{ "g": 14 }]`) and an LED connected to GPIO 13
(`"l": 13`).

The motion sensor accessory (`"t": 12`) causes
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

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.

# State and Status Inputs

State inputs `"f[n]"` & Status Inputs `"g[n]"` are supported by this accessory.
The supported list is:

| Key | Action |
|:------:|:-----|
| "f0" | Perform action "0" (_Deactivate_)
| "f1" | Perform action "1" (_Activate_)
||
| "g0" | Set accessory state to _Deactivated_
| "g1" | Set accessory state to _Activated_

Refer to [State Inputs](Accessory-Configuration#Fixed-State-Inputs) for
more detail and examples.

# ICMP Ping Inputs

ICMP Ping inputs `"p[n]"` and `"q[n]"` are supported by this accessory.
The supported list is:

| Key | Action |
|:------:|:-----|
| "p0" | Perform action "0" (_Deactivate_)
| "p1" | Perform action "1" (_Activate_)
||
| "q0" | Set accessory state to _Deactivated_
| "q1" | Set accessory state to _Activated_

Refer to [ICMP Ping Inputs](Accessory-Configuration#ICMP-Ping-Inputs) for
more detail.

# Wildcard Actions

Wildcard Actions `"y[n]"` are supported by this accessory.
The supported list is:

| Key | Action |
|:------:|:-----|
<!-- TODO: Figure out what wildcards are for what sensors
| "y0" | Trigger action when accessory reaches a specific temperature
| "y1" | Trigger action when accessory reaches a specific humidity
-->

Refer to [Wildcard Actions](Accessory-Configuration#Wildcard-Actions) for
more detail.

# Initial State

The Initial State key is not supported by this accessory.
Refer to [Initial State](Accessory-Configuration#Initial-State) for more details.
