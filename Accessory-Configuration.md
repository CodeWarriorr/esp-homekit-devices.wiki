This section is mandatory. It contains an array of HomeKit accessories that are
available on your device.

| Section | Name | Description |
|---------|:-----:|-------------|
| [Actions](#Actions) | "a" | Teh actions perferformed by the device
| [Buttons](#Buttons) | "b" | The buttons available on the device
| [Fix State Inputs](#Fixed-State-Inputs) | "fx" | Inputs that trigger a fixed event
| [Kill Switch](#Kill-Switch) | "k" | Kill switch options
| [Accessory Type](#Accessory-Type) | "t" | The phyiscal type of the accessory

Each element of the array is made of an accessory type
definition, a set of actions to perform when buttons are pressed and the buttons
that cause the actions to occur. Multiple accessories can be defined for the same
device. A configuration file should have the following layout e.g.

```
{
  "c": { ... },        <-- Configurarion definition
  "a": [
    {                  <-- First accessory
      "0": { ... },    <-- Action definition
      "1": { ... },    <-- Action definition
      "b": [{ ... }]   <-- Button definitions
      "k": 0           <-- Kill Switches
      "f0": [{ ... }]  <-- HomeKit Notifications
    },
    { ... },           <-- Second accessory
    { ... }            <-- Second accessory
  ]
}
```
The above outline example shows the layout for the configuration settings.
The first accessory has been expanded to show the different objects that can be
defined for an accessory. The documentation below details the generic information,
but refer to each specific device type to understand the actions, buttons and
notifications available for it.


# Accessory Type

Every accessory needs to have the type `"t"` option set. This defines the
type of device that the hardware supports e.g. switch, sensor, thermostat etc.

Refer to the list of [accessory types](Accessory-Types) to determine the value
to use for the `"t"` option.


# Actions

Actions are performed to change the state of the accessory. An action is defined
by a integer number. There can be multiple actions defined for each accessory.

Depending on selected accessory type, different actions will need to be configured.

**Example 1:** A basic [switch](Switches) will have two actions to configure:
- Action `"0"` to switch the relay on when a button is pressed
- Action `"1"` to switch the relay off when the button is pressed again

```json
```

**Example 2:** A [thermostat](Thermostat) has 6 actions to configure:

- Action `"0"` turns off all components of the thermostat
- Action `"1"` turn on thermostat but for cooling only
- Action `"2"` turn on thermostat but for heating only
- Action `"3"` turn on heater and ignore the thermostat temperature
- Action `"4"` turn on cooler and ignore the thermostat temperature
- Action `"5"` A sensor error has occured


Each action requires an [array of digital outputs `"r"`](#Digital-Output-Array)
affected by the action and value to set these outputs to. Additionally an
output can have an "_inching_" modifier to automatically trigger the output to
return to its previous state after a period of time has expired.

Example action definition:
```json
{
  "c": {},
  "a": [{
    "t": 1,
    "0": { "r": [{ "g": 12 }] },
    "1": { "r": [{ "g": 12, "v": 1 }] },
    "b": [{ "g": 0 }]
  }]
}
```

In this example we have defined an accessory of type "Switch" with two actions;
action `"0"` sets GPIO 12 to a value of 0 and action `"1"` sets GPIO 12
to a value of 1. These actions are performed when the button `"b"` attached to
GPIO 0 is pressed with a single press (the default button type is [`"t": 1`](#Press-Type)
and is omitted to save config memory.)

Additionally, to save on configuration size and memory you can link an action to a previously
defined action. This can be done using `"a"`, for example:
```json
{
  "c": {},
  "a": [{
    "t": 21,
    "0": { "r": [{ "g": 12, "v": 0 }] },
    "1": { "r": [{ "g": 12, "v": 1 }] },
    "2": { "a": 0 },
    "b": [{ "g": 0 }]
  }]
}
```

In this example the action performed on the 3rd button press (action `"2"`) is the same as the
action performed on the first button press.

**TODO: Give a real world example of where this can be useful**


## Digital Output Array

| Option | Name | Default | Description
|--------|:----:|---------|---
| [Output GPIO](#output-gpio) | "g" | none | GPIO changed on result of an action
| [Value](#value ) | "v" | 0 | Digital level to apply to the output GPIO
| [Inching](#Inching) | "i" | none | Time period before returning pin to previous state
| [Accessory Notifications](#Accessory-Notifications) | "m" | none | Time period before returning pin to previous state

The digital output array contains a list of GPIO level changes to perform when
an action is invoked e.g. Set GPIO 12 low `{"g": 12, "v": 0}` or set
GPIO 12 high for 2 seconds `{"g": 12, "v": 1, "i": 2}`

Sometimes multiple actions need to be performed when an action is invoked. In
this case the digital output array will have multiple entries in its list e.g.
`{"g": 12, "i": 1.5}, "g": 12, "v": 1, "i": 2}`

Each defined action has an array of digital outputs `"r"` e.g. relays, LEDs etc.
These outputs have a number of different configuration options defined below.

```json
{
  "c": {},
  "a": [
    {
      "t": 1,
      "0": {
        "r": [{ "g": 12, "v": 1, "i": 0.15 }],
        "m": [{ "g": 3, "v": 1 }],
        "b": [{ "g": 0 }]
      }
    },
    { "t": 1 },
    { "t": 2 }
  ]
}
```
In this example we have an action `"0"` with a defined digital output array `"r"`.
The action sets GPIO 12 (`"g": 12`) to value `1` (`"v": 1`) with an _inching_
time of `0.15s` after which GPIO 12 will return to value `0`.
Additionally the action has an [accessory notification](#Accessory-Notifications)
`"m"` that sends a HomeKit notification with value `1` to the 3rd accessory in
the list.

**NOTE: For simplicity of the example the details of the 2nd & 3rd accessories
have not been shown**

### Output GPIO

| Name | Value | Description
|:----:|:-----:|:---
| "g" | integer | GPIO used as the digial output

This option is mandatory for each action defined. The `"g"` specifies a GPIO
to use as the digital output for the action performed e.g. `"g": 12` specifies
GPIO 12 to be used as the digital output.


### Value

| Name | Value | Description
|:----:|:-----:|:---
| "v" | 0 | **Drive output low (_default_)**
| | 1 | Drive output high

This option specifies the level to drive the GPIO output pin. Driving the pin low
normally results in an "_off_" state and a high normally results in an "_on_"
state.


### Inching

| Name | Value | Description
|:----:|:-----:|:---
| "i" | 0.02 to very large | The time in seconds to wait

This option can be used to trigger an automatic return of the output to its
previous state after a preset period of time has elapsed.
The inching `"i"` value is a flotaing point number specifying the number of
seconds e.g. `{ "i": 1.34 }` will result in a period of 1.34 seconds elapsing
before the output pin is returned to its previous state.
The time can be specified in hundreths of seconds.
**NOTE: Positive values only are allowed**


## Accessory Notifications

| Option | Name | Default | Description
|--------|:----:|---------|---
| [Accessory](#Target-Accessory-number) | "g" | none | Accessory index
| [Value](#Target-Accessory-Value ) | "v" | 0 | Value of notification to send to HomeKit

Accessory notifications are notifications to send to a HomeKit accessory when
an action is invoked and are defined by the `"m"` option e.g. Send HomeKit notify
to the 2nd accessory defined in the accessory array `{"m": [{"g": 2, "v": 1}]}`

Accessory notifications contain a list of notifications to send i.e. a list
of notifications can be created `{"m": [{"g": 2, "v": 1}, {"g": 1, "v": 0}]}`. If
more than one notification is contained in the list then the nofications will be
sent in the order they appear in the list.


### Target Accessory Number
The target accessory number is the index into the list of accessories in the `"a"`
object. The target accessory index number begins with `1` i.e. the first accessory
in the `"a"` object.

If _n_ accessories are defined in the `"a"` object, then a value of `1` for `"g"`
specifies the first accessory and a value of _`n`_ specifies the last accessory.

The accessory number is specified using the `"g"` option.

### Target Accessory Value
The target accessory value is the value to send as part of the HomeKit notification.

The value of the `"v"` option is determined by the accessory type and is defined
in the details of each accessory, in the "**HomeKit Notifications**" section. Check
this section in each accessory to determine the valid values that can be used.


# Buttons
Buttons are contained within the `"b"` object and are an array of objects defining
the GPIO the button uses, configuration of the GPIO e.g. whether or not
it needs a pull up resistor, and the state of the button input e.g. normal or
inverted signal.

```json
{
  "c": {},
  "a": [{
    "t": 1,
    "0": { "r": [{ "g": 12, "v": 0 }] },
    "1": { "r": [{ "g": 12, "v": 1 }] },
    "b": [{
      "g": 0,
      "p": 1,
      "i": 0,
      "t": 1
    }]
  }]
}
```

In the above example the button is attached to GPIO 0 (`"g": 0`), the internal
GPIO pull-up resistor is enabled (`"p": 1`), the GPIO logic is not inverted
(`"i": 0`) and the button is activated by a single press (`"t": 1`).

**NOTE: The example above has entries for the default values. It is recommended these are ommitted
in an actual configuration as it will result in a smaller in size and use less memory.**

These options are explained in more detail below.


## Digital Input GPIO

| Name | Value | Description
|:----:|:-----:|:---
| "g" | integer | GPIO connected to the digial input source

This option is mandatory for each button definition and must contain the GPIO
number of the input the button is connected to.


## Internal Pull-Up Resistor

| Name | Value | Description
|:----:|:-----:|:---
| "p" | 0 | No pull-up resistor required
| | 1 | **Enable pull-up resistor on GPIO input (_default_)**

Depending on the hardware attached to a button GPIO there may be a need for
enabling an internal pull-up resistor. The `"p"` option can be used to enable /
disable the pull-up.


## Inverted Digital Input

| Name | Value | Description
|:----:|:-----:|:---
| "i" | 0 | **Normal input (_default_)**
| | 1 | Inverted input

With some peripherals and hardware the actual GPIO signal may need to be inverted
to ensure the correct action is performed when the GPIO changes state. This is
normal for buttons that are active _low_.
The `"i"` option can be used to invert / leave the input signal.


## Press Type

| Name | Value | Description
|:----:|:-----:|:---
| "t" | 0 | Single press, opposite to 1
| | 1 | **Single press (_default_)**
| | 2 | Double press
| | 3 | Long press
| | 4 | Very long press
| | 5 | Hold press during 8 seconds

This option defines the type of press required on the button to initiate an action.

You can have the same digital input (same GPIO) with different press types
attached to different accessories or functions.
To create a toggle, you must declare two digital input types with same
GPIO, type 0 and 1.
Type 1 is the default, and it is triggered when you up button and type 0 is
triggered when you down button. e.g.

```json
{
  "c": { "l": 13 },
  "a": [{
    "t": 1,
    "0": { "r": [{ "g": 12, "v": 0 }] },
    "1": { "r": [{ "g": 12, "v": 1 }] },
    "b": [ { "g": 0, "t": 0 }, { "g": 0, "t": 1 }]
  }]
}
```

**NOTE: review above paragrpah and reword or give a more specific example**


## Fixed State Inputs
Additionally an accessory can have button(s) or binary input(s) associated with
a specific state. When a specific state occurs then a fixed HomeKit event is
triggered e.g.

```json
{
  "c": { "l": 13 },
  "a": [{
    "t": 4,
    "f0": [{ "g": 14, "v": 0 }],
    "f1": [{ "g": 14, "v": 1 }],
  }]
}
```
In this example of a lock mechanism fixed state `"f0"` is defined as GPIO `14`
being low and `"f1"` is defined as GPIO `14` being high.
When either of these states occur the specific event will be triggered and sent
to HomeKit.

```json
{
  "c": { "l": 13 },
  "a": [{
    "t": 40,
    "d":18,
    "0": { "r": [{ "g": 12, "v": 1, "i": 0.5}]},
    "1": { "a": 0},
    "2": { "r": [{ "g": 12, "i": 1.5},{ "g": 12, "v": 1, "i": 0.5},{ "g": 12, "v": 1, "i": 2 }]},
    "3": { "a": 2 },
    "f3": [{ "g": 14, "t": 1 }],
    "f4": [{ "g": 14, "t": 0 }]
  }]
}
```
In this example of a garage door fixed state `"f3"` is defined for a garage door
as being when GPIO `14` is pressed and `"f4"` is defined as being the opposite
press.
Either a `garage door is closed` or `garage door is opening` HomeKit
event is triggered and sent.

**TODO: Review with Jose and make sure I've understood this correctly**

See [Buttons](Accessory-Configuration#buttons) for details on how to define
this option.


# Kill Switch

| Name | Value | Description
|:----:|:-----:|:---
| "k" | 0 | **No kill switch for this device / accessory (_default_)**
| | 1 | Secure Switch: Accessory only works when this switch is turned on. Automations will not work.
| | 2 | Kids Switch: Physical button/switches only works when this switch is turned on. Accessory can be managed always with a HomeKit client and automations will work.
| | 3 | Secure Switch and Kids Switch.

Creates simple HomeKit switch to enable or disable the attached accessory
or a part of its functions e.g. `"k": 1` will create an additional switch
within the HomeApp for this accessory. All actions of this accessory will then
work when the _Kill Switch_ is enabled.

```json
{
  "c":{ "l":13 },
  "a":[{
    "0": { "r": [{ "g": 12 }] },
    "1": { "r": [{ "g": 12, "v": 1 }] },
    "b": [{ "g": 0, "t": 1 }],
    "k": 1
  }]
}
```
In this example a secure kill switch has been added to the first accessory. When
viewed in the HomeApp an extra switch will show up that can be used to disable
operation of the accessory defined in this device.

**NOTE: Adding a kill switch will change the number of accessories associated
with the device and you will need to [reset the HomeKit ID](Setup-Mode#Reset-HomeKit-ID)**

# Next
Now you know all about Accessory Configuration it is time to discover
[Accessory Types](Accessory-Types)
