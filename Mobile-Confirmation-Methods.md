**v4.2.0 or later is required to use this Mobile Confirmation Methods.**

> In order to use these methods you need authorization cookies. To get cookies use [Protobuf Steam Auth](https://github.com/Allyans3/protobuf-steam-auth) package.

You should use them with [withCookies($cookie)](https://github.com/Allyans3/steam-market-api-v2/wiki/Chain-Methods#withcookiescookie) Chain method.

## Methods

* [Confirmation List](#confirmation-list)
* [Confirmation List V2 (Deprecated)](#confirmation-list-v2-deprecated)
* [Confirmation Details](#confirmation-details)
* [Confirmation Allow/Cancel](#confirmation-allowcancel)
* [Confirmation Multi Allow/Cancel](#confirmation-multi-allowcancel)


#

### Confirmation List

Arguments: `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `device_id`        | `null`        | string     | Yes      | Android device UUID |
| `steam_id`         | `null`        | string/int | Yes      | SteamID64 |
| `identity_secret`  | `null`        | string     | Yes      | Secret that's used for trade confirmation |

[Example of Confirmation List](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/MobileConfirmations/conf_list.php)

#

### Confirmation List V2 (Deprecated)

Arguments: `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `device_id`        | `null`        | string     | Yes      | Android device UUID |
| `steam_id`         | `null`        | string/int | Yes      | SteamID64 |
| `identity_secret`  | `null`        | string     | Yes      | Secret that's used for trade confirmation |

[Example of Confirmation List V2 (Deprecated)](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/MobileConfirmations/conf_list_v2.php)

#

### Confirmation Details

Arguments: `confirmationId`, `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `device_id`        | `null`        | string     | Yes      | Android device UUID |
| `steam_id`         | `null`        | string/int | Yes      | SteamID64 |
| `identity_secret`  | `null`        | string     | Yes      | Secret that's used for trade confirmation |

[Example of Confirmation Details](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/MobileConfirmations/conf_details.php)

#

### Confirmation Allow/Cancel

Arguments: `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `device_id`        | `null`        | string     | Yes      | Android device UUID |
| `steam_id`         | `null`        | string/int | Yes      | SteamID64 |
| `identity_secret`  | `null`        | string     | Yes      | Secret that's used for trade confirmation |
| `conf_id`          | `null`        | string     | Yes      | Confirmation ID |
| `conf_key`         | `null`        | string     | Yes      | Confirmation Key |
| `type`             | `allow`       | string     | No       | Confirmation type (`allow`/`cancel`) |

[Example of Confirmation Allow/Cancel](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/MobileConfirmations/send_conf_ajax.php)

#

### Confirmation Multi Allow/Cancel

Arguments: `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `device_id`        | `null`        | string     | Yes      | Android device UUID |
| `steam_id`         | `null`        | string/int | Yes      | SteamID64 |
| `identity_secret`  | `null`        | string     | Yes      | Secret that's used for trade confirmation |
| `confirmations`    | `null`        | array      | Yes      | List of confirmations |
| `type`             | `allow`       | string     | No       | Confirmation type (`allow`/`cancel`) |

Array `confirmations` key must contains array(-s) with following keys:
* `id` of confirmation
* `key` of confirmation

[Example of Confirmation Allow/Cancel](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/MobileConfirmations/send_multi_conf_ajax.php)