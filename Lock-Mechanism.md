A HomeKit Lock Mechanism.

| Type | Device Type |
|:----:|:------------|
| 4 | Lock Mechanism

The following configuration is available for lock mechanisms:

<!-- markdownlint-disable MD013 -->
| Section | Name | Description |
|---------|:-----:|-------------|
| [Actions](#Actions) | "a" | The actions performed by the device
| [State Inputs](#State-inputs) | "f[n]" | Inputs that trigger a fixed event
| [Ping State Inputs](#State-inputs) | "q[n]" | Ping input to set a state
| [Accessory Notifications](#Accessory-Notifications) | "m" | Notifications to send to another accessory
| [Initial State](#Initial-State) | "s" | State a lock accessory enters on boot
<!-- markdownlint-enable MD013 -->

# Example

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

# Actions

A lock mechanism has two actions.

| Action | Press | Description |
|:------:|:------|:------------|
| "0" | UNLOCK | **(_default_)**
| "1" | LOCK |

The [Digital Outputs](Accessory-Configuration#Digital-Outputs)
`"r": [{}]` for each should be configured to attain the desired state.

# Accessory Notifications

The list of notifications `"m"` supported by a lock mechanism are as follows:

| Value | Notification |
|:-----:|:------------|
| 0 | **Lock UNLOCK (_default_)**
| 1 | Lock LOCK

Accessory notifications can be included as part of an action definition.
When an action occurs any one of the above notifications can be sent to
another accessory using the `"m"` option within the action object.

See the general [Accessory Notifications](Accessory-Configuration#Accessory-Notifications)
section for details of how to configure these notifications.

# State Inputs

State inputs are defined by an `"f[n]"` object contained within the accessory
object. Where `[n]` is the number of the associated state.

| Name | Required State |
|:------:|:-----|
| "f0" | Unlocked
| "f1" | Locked

Refer to [State Inputs](Accessory-Configuration#State-Inputs) for
more detail and examples.

# ICMP Ping Inputs

ICMP Ping inputs are defined by an `"q[n]"` object contained within the accessory
object. Where `[n]` is the number of the associated state.

| Name | State |
|:------:|:-----|
| "q0" | Set state to On
| "q1" | Set state to Off

Refer to [ICMP Ping Inputs](Accessory-Configuration#ICMP-Ping-Inputs) for
more detail and examples.

# Initial State

Initial state is defined by the `"s"` object contained within the accessory object.

| Name | State | Description |
|:----:|:-----:|:------------|
| "s" | 0 | UNLOCKED
| | 1 | **LOCKED (_default_)**
| | 4 | Defined by fixed state inputs
| | 5 | Last state before restart
| | 6 | Opposite to last state before restart

The initial state that a lock mechanism enters on boot can be set using the
`"s"` option.
