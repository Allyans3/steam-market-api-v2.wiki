**v4.0.0 or later is required to use this Steam Methods.**

This package currently offers 4 API calls to Steam Market.

## Methods

### MyHistory

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `query`            | `""`          | string   | No       | I don't know :) |
| `start`            | `0`           | int      | No       | Allows us to specify which item to start from retrieving data |
| `count`            | `30`          | int      | No       | Limit the number of items returned |

[Example of MyHistory](https://raw.githubusercontent.com/Allyans3/steam-market-api-v2/4.x/examples/my_history.php)


### MyListings

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `query`            | `""`          | string   | No       | I don't know :) |
| `start`            | `0`           | int      | No       | Allows us to specify which item to start from retrieving data |
| `count`            | `30`          | int      | No       | Limit the number of items returned |

[Example of MyListings](https://raw.githubusercontent.com/Allyans3/steam-market-api-v2/4.x/examples/my_listings.php)

### NotificationCounts

> Options are not needed

[Example of NotificationCounts](https://raw.githubusercontent.com/Allyans3/steam-market-api-v2/4.x/examples/notification_counts.php)

### UserInventory

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `steam_id`         | `""`          | string/int | Yes      | SteamID64    |
| `context_id`       | `2`           | int        | No       | Context ID |
| `language`         | `english`     | string     | No       | Return data in your [language](https://partner.steamgames.com/doc/store/localization/languages) |

[Example of UserInventory](https://raw.githubusercontent.com/Allyans3/steam-market-api-v2/4.x/examples/user_inventory_auth.php)
