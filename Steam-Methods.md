**v4.0.0 or later is required to use this Steam Methods.**

This package currently offers 11 API calls to Steam Market.


## Methods

### ItemListings

List of options:
| Name               | Default value | Type     | Required | Description     |
| ------------------ | :-----------: | :------: | :------: | --------------- |
| `market_hash_name` | `""`          | string   | Yes      | Name of item    |
| `query`            | `""`          | string   | No       | I don't know :) |
| `start`            | `0`           | int      | No       | Allows us to specify which item to start from retrieving data |
| `count`            | `10`          | int      | No       | Limit the number of items returned |
| `currency`         | `1`           | string   | No       | Return items with prices, converted to your currency |
| `country`          | `US`          | string   | No       | Your country |
| `language`         | `english`     | string   | No       | Return data in your language |
| `filter`           | `""`          | string   | No       | Filter items by description |