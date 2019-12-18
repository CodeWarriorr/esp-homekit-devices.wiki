A switch can be defined as a `Switch` or an `Outlet`. Both types have the same
set of options available to them.

| Type | Device Type |
|:----:|:------------|
| 1 | Switch
| 2 | Outlet

## Example

```json
{
  "c": { "l": 13, "b": [{ "g": 0, "t": 5 }] },
  "a": [{
    "t": 1,
    "0": { "r": [{ "g": 12, "v": 0 }] },
    "1": { "r": [{ "g": 12, "v": 1 }] },
    "b": [{ "g": 0 }]
  }]
}
```

This is an example of a Sonoff Basic unit configured as a switch (`"t": 1`),
using GPIO 12 as the digital output to control the power relay in the device.
The LED is defined as being connected to GPIO 13. A button is also defined
for entering [Setup Mode](Setup-Mode) when the button on GPIO 0 is pressed for longer
then 8 seconds.

A digital input is configured as being connected to GPIO 0 and two button
actions are defined; `"0" & "1"`. The first press of the button invokes action
`"0"` and sets the pin to a logic low (`"v": 0`). The second press of the button
invokes action `"1"` and sets the output to a logic high (`"v": 1`).

Set the type to 2 (`"t": 2`) if you would prefer the switch to appear in HomeKit
as an `Outlet` e.g. when you have the device controlling a power socket or power
strip.

**NOTE: The following options are not needed in this example as they are the
default options but are included to make the example more readable:**
`"t": 1` & `"v": 0`

## Actions

| Name | Action | Description |
|:----:|:-------|:------------|
| "0" | Off | The default action after boot unless the Initial State has been set
| "1" | On |

A switch has two actions. The [digital output array](Accessory-Configuration#digital-output-array)
`"r": [{}]` for each should be configured to attain the desired state.

## Accessory Notifications

The list of notifications supported by a switch are as follows:

| Value | Notification |
|:-----:|:------------|
| 0 | **Switch OFF (_default_)**
| 1 | Switch ON

Accessory notifications can be included as part of an action definition.
When an action occurs any one of the above notifications can be sent to
another accessory using the `"m"` option within the action object.

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.

## Initial State

| Name | State | Description |
|:----:|:-----:|:------------|
| "s" | 0 | **OFF (_default_)**
| | 1 | ON
| | 4 | Defined by fixed state inputs
| | 5 | Last state before restart
| | 6 | Opposite to last state before restart

The initial state that a switch enters on boot can be set using the `"s"` option.

## Digital Inputs Array

Each switch accessory must have a button(s), or digital input(s) defined to
invoke the specified actions. The `"b"` option is used to define these.
See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this mandatory option.

## State Inputs

| Name | Event |
|:------:|:-----|
| "f0" | Switch ON event
| "f1" | Switch Off event

Additionally an accessory can have button(s) or digital input(s) associated with
a specific state. When a specific state occurs then a fixed HomeKit event is
triggered.

Refer to [State Inputs](Accessory-Configuration#Fixed-State-Inputs) for
more detail and examples.

See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this option.

## Inching

| Name | Value | Description
|:----:|:-----:|:---
| "i" | 0.02 to very large | The time in seconds to wait

See [Inching](Accessory-Configuration#inching) for details of this option.

## Maximum Use Time

| Name | Value | Description |
|:----:|:-----:|:------------|
| "d" | 0 | **Timer is disabled (_default_)**
|  | 1 - 65535 | Integer value specifying number of seconds

This option specifies the maximum time to use with the switch. The timer is only
accessible with third-party HomeKit clients.
**NOTE: The value is an integer so no decimals :-)**
