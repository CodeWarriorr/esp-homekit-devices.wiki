A HomeKit Lock Mechanism.

| Type | Device Type |
|:----:|:------------|
| 4 | Lock Mechanism

## Example

```json
{
  "c": {
    "b": [{ "g": 0, "t": 5 }]
  },
  "a": [{
    "t": 4,
    "f0": [{ "g": 0, "t": 1 }],
    "f1": [{ "g": 0, "t": 2 }],
  }]
}
```

This is an example of a lock mechanism... ???

<!-- TODO:: Add a specific lock mechanism example -->

## Actions

A lock mechanism has two actions.

| Action | Press | Description |
|:------:|:------|:------------|
| "0" | UNLOCK | **(_default_)**
| "1" | LOCK |

The [digital output array](Accessory-Configuration#digital-output-array)
`"r": [{}]` for each should be configured to attain the desired state.

## Accessory Notifications

The list of notifications supported by a lock mechanism are as follows:

| Value | Notification |
|:-----:|:------------|
| 0 | **Lock UNLOCK (_default_)**
| 1 | Lock LOCK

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

The initial state that a lock mechanism enters on boot can be set using the
`"s"` option.

## State Inputs

| Name | Event |
|:------:|:-----|
| "f0" | Unlocked
| "f1" | Locked

Additionally an accessory can have button(s) or digital input(s) associated with
a specific state. When a specific state occurs then a fixed HomeKit event is
triggered.

Refer to [State Inputs](Accessory-Configuration#State-Inputs) for
more detail and examples.

See [Digital Inputs Array](Accessory-Configuration#Digital-Inputs-Array) for
details on how to define this option.

## Inching

| Name | Value | Description
|:----:|:-----:|:---
| "i" | 0.02 to very large | The time in seconds to wait

See [Inching](Accessory-Configuration#inching) for details of this option.
