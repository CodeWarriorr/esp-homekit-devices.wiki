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
| [Wildcard Actions](#Wildcard-Actions) | "y[n]" | Perform an action when an accessory reaches a target value
| [Accessory Notifications](#Accessory-Notifications) | "m" | Notifications to send to another accessory
| [Initial State](#Initial-State) | "s" | State a switch accessory enters on boot
| [Maximum Use Time](#Maximum-Use-Time) | "d" | Maximum time accessory can be on
| [Speed Step](#Speed-Step) | "e" | Change in speed for each speed increment action
<!-- markdownlint-enable MD013 -->

# Example

```json
{
  "c":{"l":13,"b":[{"g":0,"t":5}]},
  "a":[{
    "t":65,
    "e":3,
    "0":{"r":[{"g":15},{"g":12},{"g":14}]},
    "y0":[
      {"v":1, "0":{"r":[{"g":15,"v":1,"i":0.5},{"g":12},{"g":14,"i":0.6}]} },
      {"v":2, "0":{"r":[{"g":15,"v":1,"i":0.5},{"g":12,"i":0.6},{"g":14,"i":0.6}]} },
      {"v":3, "0":{"r":[{"g":15,"v":1},{"g":4},{"g":14}]} }
    ]
    },{
      "t":0,
      "1":{"r":[{"g":9}]},
      "0":{"r":[{"g":9,"v":1}]},
      "b":[{"g":0}]
    }
  ]
}
```

This is an example of a Sonoff iFan03 (`"t":65`).
The fan speed is controlled using GPIOs 15, 12 & 14.
The button is connected to GPIO 0 and the on/off relay is connected to GPIO 9.
A wildcard action (`"y0"`) is defined to control the speed of the fan.
Each step change in the value monitored by the wildcard action changes the
fan control GPIO lines to adjust its speed.

# Actions

| Key | Action | Description |
|:----:|:-------|:------------|
| "0" | Off | The default action after boot unless the [Initial State](#Initial-State) has been set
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

The Speed Step option sets the change in speed of the accessory when a request
is made via another input to increase or decrease the accessory speed. The
default setting for the Speed Step is **100**

Speed Step is defined by the `"e"` key contained within the
accessory object.

| Key | Value | Description |
|:----:|:-----:|:------------|
| "e" | 100 | **(_default_)**
|  | 1 - 65535 | Integer value specifying percentage or step change on each speed change request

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

# Wildcard Actions

Wildcard Actions `"y[n]"` are supported by this accessory.
The supported list is:

| Key | Action |
|:------:|:-----|
| "y0" | Trigger action when accessory reaches a specific fan speed

The fan speed can be either a specific value to indicate a setting e.g. 1, 2, 3
or an RPM value e.g. 10, 40, 55 etc.

Refer to [Wildcard Actions](Accessory-Configuration#Wildcard-Actions) for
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
