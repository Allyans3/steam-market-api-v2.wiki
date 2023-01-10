### Object way

```php
use SteamApi\SteamApi;

$api = new SteamApi();

$options = [
    'market_hash_name' => "AK-47 | Slate (Field-Tested)"
];


$api->detailed()->getItemPricing(Apps::CSGO_ID, $options);
```

### Static way

```php
use SteamApi\SteamApi;

$options = [
    'market_hash_name' => "AK-47 | Slate (Field-Tested)"
];


SteamApi::query()->detailed()->getItemPricing(Apps::CSGO_ID, $options);
```