A HomeKit Dimmable Lightbulb with auto-dimmer managed by external
switches/buttons. It can be Single Color, 2-channels selectable temperature
color, RGB or RGBW.
**Hardware must be PWM controlled. Max total channels are 8.**

| Type | Device Type |
|:----:|:------------|
| 30 | Lightbulb

## Example

```json
```

<!-- TODO:: Add an example here when you understand this more -->

## Auto Dimmer

The lightbulb device has an automatic dimmer function that will continuously
apply the next brightness step, with a delay between each step.

To activate it, ensure that light is on. Then, toggle twice switch or double
press button. To stop, press it again once.

## GPIO Channels

Depending on the lightbulb type connected to the device you will need to define
the GPIO channels to control it. Available channels are:

| Name | Definition |
|:----:|:----------|
| "r" | Red channel
| "g" | Green channel
| "v" | Blue channel
| "w" | White channel

The rules for setting these channels are as follows:

| Colours | Rule |
|---------|------|
| Single | Declare only the `"w"` option
| Two Colour | Declare the `"v"` for cool white and `"w"` for warm white
| RGB | Declare `"r"`, `"g"` and `"v"` for Red, Green and Blue colours
| RGBW | Declare `"r"`, `"g"`, `"v"` and `"w"` for Red, Green, Blue and White colors

**NOTE: A two colour light is a light with 2 channels to enable a colour temperature**

## RGBW Factor

Define the factor to be applied to the color target value.

Available factors are:

| Name | Factor |
|:----:|:-------|
| "fr" | Red
| "fg" | Green
| "fv" | Blue
| "fw" | White

The default factor applied is `1` but the factor can be any value from `0.01`
to `∞`.

The value for each factor uses is a floating point value, accurate to 2 decimal
places e.g. 1.14

## Colour Transition Step

| Name | Value | Description |
|:-----:|:----:|:------------|
| "p" | 1024 | **Step the colour transition value by 1024 (_default_)**
| | 1 to 65535 | Step value to apply to colour transitions

The `"p"` option defines the colour step value. This is the increment that will be
applied to a colour value each time a step is requested.

## Automatic Dimmer Step Delay

| Name | Value | Description |
|:-----:|:----:|:------------|
| "d" | 1.00 | **Delay between dimmer steps is 1 second (_default_)**
| | 0.01 to 65.50 | Delay to apply between each step when dimming

The `"d"` option specifies the delay in seconds to apply between each automatic
dimmer step.

The option uses is a floating point value, accurate to 2 decimal places e.g. 1.14

## Automatic Dimmer Step

| Name | Value | Description |
|:-----:|:----:|:------------|
| "e" | 10 | **Automatically step the dimmer brightness by 10% (_default_)**
| | 1 to 50 | Brightness percentage step to apply when dimming

The `"e"` defines the brightness step percentage that will be applied to each
automatic dimmer step.

## Actions

| Action | State | Description |
|:------:|:------|:------------|
| "0" | Off | The default action after boot unless the Initial State has been set
| "1" | On |

A lightbulb has two actions. The [digital output array](Accessory-Configuration#digital-output-array)
`"r": [{}]` for each should be configured to attain the desired state.

## Accessory Notifications

The list of notifications supported by a lightbulb are as follows:

| Value | Notification |
|:-----:|:------------|
| 0 | **Switch is OFF (_default_)**
| 1 | Switch is ON

Accessory notifications can be included as part of an action definition.
When an action occurs any one of the above notifications can be sent to
another accessory using the `"m"` option within the action object.

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.

## Initial State

The initial state that a switch enters on boot can be set using the `"s"` option.
See the table below for a list of possible initial states.

| Name | State | Description |
|:----:|:-----:|:------------|
| "s" | 0 | **OFF (_default_)**
| | 1 | ON
| | 4 | Defined by fixed state inputs
| | 5 | Last state before restart
| | 6 | Opposite to last state before restart

## Digital Inputs Array

Each switch accessory must have a button(s), or digital input(s) defined to
invoke the specified actions. The `"b"` option is used to define these.
See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this mandatory option.

## State Inputs

| Name | Event |
|:------:|:-----|
| "f0" | Lightbulb off event
| "f1" | Lightbulb on event
| "f2" | Increase brightness by 10%
| "f3" | Decrease brightness by 10%

Additionally an accessory can have button(s) or digital input(s) associated with
a specific state. When a specific state occurs then a fixed HomeKit event is
triggered.

Refer to [State Inputs](Accessory-Configuration#State-Inputs) for
more detail and examples.

See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this option.
