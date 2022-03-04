Air Quality HomeKit Service.

| Type | Service Type |
|:----:|:------------|
| 15 | Air Quality

Air Quality was introduced in firmware version `10.0 Kestrel`
<!-- FIXME: Remove this line after July 2022 -->

Status must be set using [Service Notifications](#Service-Notifications). There is not inputs available. To use specific hardware,
[Free Monitor Service](Free-Monitor) supports many different data sources that can provide needed information to manage this service.

The following configuration is available:

<!-- markdownlint-disable MD013 -->
| Section | Key | Description |
|---------|:-----:|-------------|
| [Actions](#Actions) | `"0"`, `"1"` etc. | The actions performed by the service
| [Extra Data](#Extra-Data) | `"dt"` | Array to enable extra characteristics with more info
| [Service Notifications](#Service-Notifications) | `"m"` | Notifications sent from another service
| [Initial Lock State](#Initial-Lock-State) | `"ks"` | Lock state at boot
| [Data History Characteristics](#Data-History-Characteristics) ||

Example:
```json
{ "a" :
  [
    { "t" : 15 }
  ]
}
```

# Actions

| Key | Action | Description |
|:----:|:-------|:------------|
| "0" | Unknown Status | The default action after boot
| "1" | Excellent |
| "2" | Good |
| "3" | Fair |
| "4" | Inferior |
| "5" | Poor |

# Extra Data

TO-DO

# Service Notifications

The list of Service Notifications `"m"` values supported are:

| Key | Value | Notification |
| :--:|:-----:|:------------|
| "v" | 0 | ** Unknown Status (_default_)**
| | 1 | Excellent
| | 2 | Good
| | 3 | Fair
| | 4 | Inferior
| | 5 | Poor

See the general [Service Notifications](Accessory-Configuration#Service-Notifications)
section for details of how to configure these notifications.

# Initial Lock State

The Initial Lock State about Service.

| Key  | Value | Notification |
| :---:|:-----:|:------------|
| "ks" | 0 | Service locked
| | 1 | Service unlocked

# Data History Characteristics

| Characteristic | Description |
|:------:|:-----|
| 0 | * Current State
