A Security System, that can be used to trigger an alarm and send notifications. Can be
activated with a group of sensors using HomeKit automations.

| Type | Service Type |
|:----:|:------------|
| 55 | Security System

The following configuration is available:

<!-- markdownlint-disable MD013 -->
| Section | Key | Description |
|---------|:-----:|-------------|
| [Actions](#Actions) | "0", "1" etc. | The actions performed by the service
| [State & Status Inputs](#State-and-Status-Inputs) | "f[n]" & "g[n]" | Inputs that manage service state
| [Service Notifications](#Service-Notifications) | "m" | Notifications to send by another service
<!-- markdownlint-enable MD013 -->

# Example

```json
{
  "a": [{
    "t": 55,
    "es":[{
      "h": 2,
      "i": 1,
      "1": { "m": [ [ 1, 4 ] ] }
    }]
  }]
}
```

This is an example of a security system (`"t": 55`) with a hidden switch used
to trigger alarm when security system is activated.

# Actions

| Key | Action | Description |
|:------:|:------|:------------|
| "0" | Stay at Home mode selected | **(_default_)**
| "1" | Away from Home mode selected |
| "2" | Night mode selected |
| "3" | OFF mode selected |
| "4" | Alarm triggered |
| "5" | Alarm triggered when Stay at Home mode selected |
| "6" | Alarm triggered when Away from Home mode selected |
| "7" | Alarm triggered when Night mode selected |

# Service Notifications

The list of notifications `"m"` supported are as follows:

| Value | Notification |
|:-----:|:------------|
| 0 | **Single press (_default_)**
| 1 | Double press
| 2 | Long press

See the general [Service Notifications](Accessory-Configuration#Service-Notifications)
section for details of how to configure these notifications.

# State and Status Inputs

State inputs `"f[n]"` & Status Inputs `"g[n]"` are supported by this service.
The supported list is:

| Key | Required State |
|:------:|:-----|
| "f0" | Single press
| "f1" | Double press
| "f2" | Long press

Refer to [State Inputs](Accessory-Configuration#State-Inputs) for
more detail and examples.
