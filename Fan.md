A fan accessory

| Type | Device Type |
|:----:|:------------|
| 65 | Fan

The following configuration is available for fans:

<!-- markdownlint-disable MD013 -->
| Section | Key | Description |
|---------|:-----:|-------------|
| [Actions](#Actions) | "a" | The actions performed by the accessory
| [Digital Inputs](#Digital-Inputs) | "b" | GPIOs that invoke specific actions
| [State & Status Inputs](#State-and-Status-Inputs) | "f[n]" & "g[n]" | Inputs that manage accessory state
| [ICMP Ping Inputs](#ICMP-Ping-Inputs) | "q[n]" & "p[n]" | Ping inputs that manage accessory state
| [Accessory Notifications](#Accessory-Notifications) | "m" | Notifications to send to another accessory
| [Initial State](#Initial-State) | "s" | State a switch accessory enters on boot
| [Maximum Use Time](#Maximum-Use-Time) | "d" | Maximum time switch cen be used
| [Speed Step](#Speed-Step) | "e" | Change in speed for each speed increment action
<!-- markdownlint-enable MD013 -->

# Example

```json
{
  "c": { "l": 13, "b": [{ "g": 0, "t": 5 }] },
  "a": [{
    "t": 1,
    "d": 3600,
    "s": 5,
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

The switch also has a [maximum use time](#Maximum-Use_time) of 1 hour
(`"d": 3600`) and its [initial state](#Initial-State) when the accessory is
powered on or rebooted will be the last state before it was rebooted (`"s":5').

**NOTE: The following options are not needed in this example as they are the
default options but are included to make the example more readable:**
`"t": 1` & `"v": 0`

# Actions

| Key | Action | Description |
|:----:|:-------|:------------|
| "0" | Off | The default action after boot unless the Initial State has been set
| "1" | On |

A fan has two actions. The [Digital Outputs](Accessory-Configuration#Digital-Outputs)
`"r": [{}]` for each should be configured to attain the desired state.

# Maximum Use Time

Maximum use time is defined by the `"d"` key contained within the
accessory object.

| Key | Value | Description |
|:----:|:-----:|:------------|
| "d" | 0 | **Timer is disabled (_default_)**
|  | 1 - 65535 | Integer value specifying number of seconds

This option limits the maximum amount of time that the accessory can be in the
ON state. The default is no limit, but this time period can be set from 1 second
to 65535 seconds (≈18 hours).

When the timer is enabled then the accessory will be turned OFF after the maximum
use time has elapsed.

**NOTE: The value is an integer so no decimals :-)**

# Speed Step

Speed Step is defined by the `"e"` key contained within the
accessory object.

| Key | Value | Description |
|:----:|:-----:|:------------|
| "e" | 100 | **(_default_)**
|  | 1 - 65535 | Integer value specifying number of ???

<!-- TODO: Fill in the details of the speed step -->


# Accessory Notifications

The list of Accessory Notifications `"m"` values supported are:

| Key | Value | Notification |
| :--:|:-----:|:------------|
| "v" | 0 | **Fan OFF (_default_)**
| | 1 | Fan on
| | -1 | Reset maximum use time `"d"`

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.

# Digital Inputs

Digital Inputs `"b"` are supported by this accessory.

See [Digital Inputs](Accessory-Configuration#Digital-Inputs) for
details on how to define this mandatory option.

# State and Status Inputs

State inputs `"f[n]"` & Status Inputs `"g[n]"` are supported by this accessory.
The supported list is:

| Key | Action |
|:------:|:-----|
| "f0" | Perform action "0" (_Off_)
| "f1" | Perform action "1" (_On_)
||
| "g0" | Set accessory state to _Off_
| "g1" | Set accessory state to _On_

Refer to [State Inputs](Accessory-Configuration#Fixed-State-Inputs) for
more detail and examples.

# ICMP Ping Inputs

ICMP Ping inputs `"p[n]"` and `"q[n]"` are supported by this accessory.
The supported list is:

| Key | Action |
|:------:|:-----|
| "p0" | Perform action "0" (_Off_)
| "p1" | Perform action "1" (_On_)
||
| "q0" | Set accessory state to _Off_
| "q1" | Set accessory state to _On_

Refer to [ICMP Ping Inputs](Accessory-Configuration#ICMP-Ping-Inputs) for
more detail.

# Initial State

Initial state is defined by the `"s"` key contained within the accessory object.

| Key | State | Description |
|:----:|:-----:|:------------|
| "s" | 0 | **OFF (_default_)**
| | 1 | ON
| | 4 | Defined by fixed state inputs
| | 5 | Last state before restart
| | 6 | Opposite to last state before restart

The initial state that a switch enters on boot can be set using the `"s"` option.
