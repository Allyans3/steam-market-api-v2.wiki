### Object way:

```
use SteamApi\SteamApi;

$api = new SteamApi();

$options = [
    'market_hash_name' => "AK-47 | Slate (Field-Tested)"
];

var_dump($api->detailed()->getItemPricing(Apps::CSGO_ID, $options));
```

### Static way:

```
use SteamApi\SteamApi;

$options = [
    'market_hash_name' => "AK-47 | Slate (Field-Tested)"
];

var_dump(SteamApi::query()->detailed()->getItemPricing(Apps::CSGO_ID, $options));
```