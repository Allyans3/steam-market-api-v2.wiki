**v4.0.0 or later is required to use this Steam Methods (Cookie).**

> In order to use these methods you need authorization cookies. To get cookies use [Protobuf Steam Auth](https://github.com/Allyans3/protobuf-steam-auth) package.

You should use them with [withCookies($cookie)](https://github.com/Allyans3/steam-market-api-v2/wiki/Chain-Methods#withcookiescookie) Chain method.

## Methods

* [My History](#my-history)
* [My Listings](#my-listings)
* [Notification Counts](#notification-counts)
* [User Inventory](#user-inventory)

#

### My History

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `query`            | `""`          | string   | No       | I don't know :) |
| `start`            | `0`           | int      | No       | Allows us to specify which item to start from retrieving data |
| `count`            | `30`          | int      | No       | Limit the number of items returned |

[Example of My History](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/my_history.php)

#

### My Listings

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `query`            | `""`          | string   | No       | I don't know :) |
| `start`            | `0`           | int      | No       | Allows us to specify which item to start from retrieving data |
| `count`            | `30`          | int      | No       | Limit the number of items returned |

[Example of My Listings](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/my_listings.php)

#

### Notification Counts

> Options are not needed

| **Key Name** | **Description** |
|:----:|:------------------------|
| `1`  | Trade offers |
| `2`  | Games notification (turns waiting) |
| `3`  | Community messages |
| `4`  | New comments |
| `5`  | Inventory |
| `6`  | Invites |
| `8`  | Gifts |
| `9`  | Chat messages |
| `10` | Replies from Steam Support |
| `11` | Account warning or alert |

[Example of Notification Counts](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/notification_counts.php)

#

### User Inventory

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `steam_id`         | `""`          | string/int | Yes      | SteamID64    |
| `context_id`       | `2`           | int        | No       | `2` - To get default skins, `16` – to get trade-locked skins |
| `language`         | `english`     | string     | No       | Return data in your [language](https://partner.steamgames.com/doc/store/localization/languages) |

[Example of User Inventory](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/user_inventory_auth.php)
