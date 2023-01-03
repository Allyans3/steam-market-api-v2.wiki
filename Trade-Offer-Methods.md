**v4.1.0 or later is required to use this Trade Offer Methods.**

> In order to use these methods you need authorization cookies. To get cookies use [Protobuf Steam Auth](https://github.com/Allyans3/protobuf-steam-auth) package.


## Methods

* [Accept Trade Offer](#accept-trade-offer)
* [Cancel Trade Offer](#cancel-trade-offer)
* [Countered Offer](#countered-offer)
* [Create Trade Offer](#create-trade-offer)
* [Decline Trade Offer](#decline-trade-offer)
* [Incoming Offers](#incoming-offers)
* [Sent Offers](#sent-offers)
* [Trade Link](#trade-link)
* [Trade Offer](#trade-offer)
* [Trade Receipt](#trade-receipt)


#

### Accept Trade Offer

Arguments: `tradeOfferId`, `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `partner_id`       | `null`        | string/int | Yes      | SteamID64 of partner |

[Example of Accept Trade Offer](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/accept_trade_offer.php)

#

### Cancel Trade Offer

Arguments: `tradeOfferId`
> Options are not needed

[Example of Cancel Trade Offer](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/cancel_trade_offer.php)

#

### Countered Offer

Arguments: `tradeOfferId`, `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `partner_id`       | `null`        | string/int | Yes      | SteamID64 of partner |
| `message`          | `""`          | string     | No       | Trade Offer message |
| `my_items`         | `[]`          | array      | Yes      | Offered items |
| `partner_items`    | `[]`          | array      | Yes      | Received items from partner |

Keys `my_items` and `partner_items` must contains following array(-s) with keys:
* `app_id`
* `context_id`
* `amount`
* `asset_id`

[Example of Countered Offer](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/make_countered_offer.php)

#

### Create Trade Offer

Arguments: `tradeLink`, `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `partner_id`       | `null`        | string/int | Yes      | SteamID64 of partner |
| `message`          | `""`          | string     | No       | Trade Offer message |
| `my_items`         | `[]`          | array      | Yes      | Offered items |
| `partner_items`    | `[]`          | array      | Yes      | Received items from partner |

Keys `my_items` and `partner_items` must contains following array(-s) with keys:
* `app_id`
* `context_id`
* `amount`
* `asset_id`

[Example of Create Trade Offer](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/create_trade_offer.php)

#

### Decline Trade Offer

Arguments: `tradeOfferId`

> Options are not needed

[Example of Decline Trade Offer](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/decline_trade_offer.php)

#

### Incoming Offers

Arguments: `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `history`          | `false`       | bool       | No       | Allows to show old/completed offers  |

[Example of Incoming Offers](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/incoming_offers.php)

#

### Sent Offers

Arguments: `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `history`          | `false`       | bool       | No       | Allows us to show old/completed offers  |

[Example of Sent Offers](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/sent_offers.php)

#

### Trade Link

> Options are not needed

[Example of Trade Link](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/trade_link.php)

#

### Trade Offer

Arguments: `tradeOfferId`

> Options are not needed

[Example of Trade Offer](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/trade_offer.php)

#

### Trade Receipt

Arguments: `tradeOfferId`, `options`

List of options:
| Name               | Default value | Type       | Required | Description     |
| ------------------ | :-----------: | :--------: | :------: | --------------- |
| `language`         | `english`     | string     | No       | Return data in your [language](https://partner.steamgames.com/doc/store/localization/languages) |

[Example of Trade Receipt](https://github.com/Allyans3/steam-market-api-v2/blob/4.x/examples/TradeOffers/trade_receipt.php)

#