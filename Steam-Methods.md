**v4.0.0 or later is required to use this Steam Methods.**

This package currently offers 11 API calls to Steam Market.


## Methods

### AppFilters

> Options are not needed

### ItemListings

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `market_hash_name` | `""`          | string   | Yes      | Name of item    |
| `query`            | `""`          | string   | No       | I don't know :) |
| `start`            | `0`           | int      | No       | Allows us to specify which item to start from retrieving data |
| `count`            | `10`          | int      | No       | Limit the number of items returned |
| `country`          | `US`          | string   | No       | Your country |
| `language`         | `english`     | string   | No       | Return data in your [language](https://partner.steamgames.com/doc/store/localization/languages) |
| `currency`         | `1`           | int      | No       | Return items with prices, converted to your currency |
| `filter`           | `""`          | string   | No       | Filter items by description |

### ItemNameId

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `market_hash_name` | `""`          | string   | Yes      | Name of item    |

### ItemOrdersActivity

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `market_hash_name` | `""`          | string   | Yes      | Name of item    |
| `item_name_id`     | `null`        | int      | Yes      | Name id of item |
| `country`          | `US`          | string   | No       | Your country    |
| `language`         | `english`     | string   | No       | Return data in your [language](https://partner.steamgames.com/doc/store/localization/languages) |
| `currency`         | `1`           | int      | No       | Return items with prices, converted to your currency |
| `two_factor`       | `0`           | int      | No       | Checks if two-factor authentication is enabled |

### ItemOrdersHistogram

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `market_hash_name` | `""`          | string   | Yes      | Name of item    |
| `item_name_id`     | `null`        | int      | Yes      | Name id of item |
| `country`          | `US`          | string   | No       | Your country    |
| `language`         | `english`     | string   | No       | Return data in your [language](https://partner.steamgames.com/doc/store/localization/languages) |
| `currency`         | `1`           | int      | No       | Return items with prices, converted to your currency |
| `two_factor`       | `0`           | int      | No       | Checks if two-factor authentication is enabled |

### ItemPricing

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `market_hash_name` | `""`          | string   | Yes      | Name of item    |
| `country`          | `US`          | string   | No       | Your country    |
| `currency`         | `1`           | int      | No       | Return items with prices, converted to your currency |

### NewlyListed

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `country`          | `US`          | string   | No       | Your country    |
| `language`         | `english`     | string   | No       | Return data in your [language](https://partner.steamgames.com/doc/store/localization/languages) |
| `currency`         | `1`           | int      | No       | Return items with prices, converted to your currency |

### RecentlySold

> Options are not needed

### SaleHistory

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `market_hash_name` | `""`          | string   | Yes      | Name of item    |

### SearchItems

List of options:
| Name                  | Default value | Type     | Required | Description     |
| --------------------- | :-----------: | :------: | :------: | --------------- |
| `query`               | `""`          | string   | No       | Search query |
| `start`               | `0`           | int      | No       | Allows us to specify which item to start from retrieving data |
| `count`               | `10`          | int      | No       | Limit the number of items returned |
| `search_descriptions` | `false`       | bool     | No       | Search by item description |
| `exact`               | `false`       | bool     | No       | Exact search |
| `filter`              | `[]`          | array    | No       | Filter items  |

In [AppFilters](#appfilters) method you can find `categories` and `tags` for `filter` array.

For correct filtering:
1. Key is generated from `facets` array key like: `"category_{$keyName}"`
1. Value/values is generated from `tags` array key like: `"tag_{$keyName}"`

Example:
```php
[
    'filter' => [
        'category_730_Type' => ['tag_CSGO_Type_Rifle'], // Search Riffle
        'category_730_Exterior' => [                    // by exterior
            'tag_WearCategory2',                        // "Field-Tested"
            'tag_WearCategory1'                         // and "Minimal Wear"
        ]
    ]
]
```


### UserInventory

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `steam_id`         | `""`          | string/int | Yes      | SteamID64    |
| `context_id`       | `2`           | int        | No       | Context ID |
| `count`            | `10`          | int        | No       | Limit the number of items returned |
| `language`         | `english`     | string     | No       | Return data in your [language](https://partner.steamgames.com/doc/store/localization/languages) |
| `start_asset_id`   | `null`        | int        | No       | Last returned asset_id from which you need to get items |