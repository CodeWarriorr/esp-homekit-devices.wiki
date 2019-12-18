Stateless buttons can be used to trigger events in HomeKit based on the type of
press placed on the button.

| Type | Device Type |
|:----:|:------------|
| 3 | Stateless Button

## Example

```json
{
  "c": {
    "b": [{ "g": 0, "t": 5 }]
  },
  "a": [{
    "t": 3,
    "f0": [{ "g": 0, "t": 1 }],
    "f1": [{ "g": 0, "t": 2 }],
    "f2": [{ "g": 0, "t": 3 }]
  }]
}
```

This is an example of a stateless button (`"t": 3`) connected to GPIO 0 with 3
events defined; single press (`"t": 1`), double press (`"t": 2`) & long press
(`"t": 3`)

## Actions

A stateless button has three actions.

| Action | Press | Description |
|:------:|:------|:------------|
| "0" | Single | **(_default_)**
| "1" | Double |
| "2" | Long |

The [digital output array](Accessory-Configuration#digital-output-array)
`"r": [{}]` for each should be configured to attain the desired state.

## Accessory Notifications

The list of notifications supported by a stateless button are as follows:

| Value | Notification |
|:-----:|:------------|
| 0 | **Single press (_default_)**
| 1 | Double press
| 2 | Long press

Accessory notifications can be included as part of an action definition.
When an action occurs any one of the above notifications can be sent to
another accessory using the `"m"` option within the action object.

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.

## State Inputs

| Name | Event |
|:------:|:-----|
| "f0" | Single press event
| "f1" | Double press event
| "f2" | Long press event

Additionally an accessory can have button(s) or digital input(s) associated with
a specific state. When a specific state occurs then a fixed HomeKit event is
triggered.

Refer to [State Inputs](Accessory-Configuration#State-Inputs) for
more detail and examples.

See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this option.
