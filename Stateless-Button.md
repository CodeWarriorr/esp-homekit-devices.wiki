Stateless buttons can be used to trigger events in HomeKit based on the type of
press placed on the button.

| Type | Device Type |
|:----:|:------------|
| 3 | Stateless Button

The following configuration is available for stateless buttons:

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

# Actions

A stateless button has three actions.

| Action | Press | Description |
|:------:|:------|:------------|
| "0" | Single | **(_default_)**
| "1" | Double |
| "2" | Long |

The [Digital Outputs](Accessory-Configuration#Digital-Outputs)
`"r": [{}]` for each should be configured to attain the desired state.

# Accessory Notifications

The list of notifications `"m"` supported by a stateless button are as follows:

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

# State Inputs

State inputs are defined by an `"f[n]"` object contained within the accessory
object. Where `[n]` is the number of the associated state.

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
