**v4.0.0 or later is required to use this Chain Methods.**

## Methods

### detailed()

Used to get detailed response like:

```
[
    "request_headers" => [...]
    "response_headers" => [...]
    "url" => "https://steamcommunity.com/market/recent?country=US&language=english&currency=1&norender=1"
    "code" => 200
    "message" => "OK"
    "error" => ""
    "cookies" => []
    "remote_ip" => "102.32.198.85"
    "local_ip" => "192.168.0.101"
    "total_time" => "361"
    "response" => [...]
]
```

### withProxy(array $proxy)

Used to make request with proxy.

Keys that can be in an array:
* `ip` + `port` or `domain_name` – `domain_name` used for rotating proxy
* `user` + `pass` – if proxy support auth
* `type` – you can pass constant variable or integer as explained in table below
* `timeout` – in seconds, default infinite
* `connect_timeout` – in seconds, default infinite
* `user_agent` – your Useragent


| cURL Proxy Type           | Integer |
| ------------------------- | :-----: |
| CURLPROXY_HTTP            | 0       |
| CURLPROXY_HTTP_1_0        | 1       |
| CURLPROXY_HTTPS           | 2       |
| CURLPROXY_SOCKS4          | 4       |
| CURLPROXY_SOCKS4A         | 6       |
| CURLPROXY_SOCKS5          | 5       |
| CURLPROXY_SOCKS5_HOSTNAME | 7       |



### withCustomCurlOpts(array $curlOpts)

Used to make request with custom [CURL OPTIONS](https://www.php.net/manual/en/function.curl-setopt.php).

You also can use it instead of [withProxy($proxy)](https://github.com/Allyans3/steam-market-api-v2/wiki/Chain-Methods#withproxyarray-proxy) method as was explained in [Old Documentation#Proxy](https://github.com/Allyans3/steam-market-api-v2/wiki/Old-Documentation#proxy).


Example:
```
$curlOpts = [
    CURLOPT_COOKIE => "sessionid=*****************; steamCountry=**|***************************;",
    ...
];
```


### select(array $select)

Used to select only needed keys from response.

For this, you need to describe the same structure as your array. For multidimensional array with `int` keys, use `%key_name%` pattern.

If you need whole array, use only name of key without brackets.

For example, you will get in response:
```
[
    "start" => 0,
    "page_size" => 10,
    "total_count" => 2007,
    "listings" => [
        0 => [
            "listing_id" => "4014424551600801890",
            "asset" => [
                "id" => "27693743966",
                "class_id" => "4839713730",
                "instance_id" => "480085569",
                "market_hash_name" => "AK-47 | Slate (Field-Tested)",
                "amount" => "1",
                "status" => 2
            ],
        ],
        1 => [
            "listing_id" => "4014424551600801890",
            "asset" => [
                "id" => "27693743966",
                "class_id" => "4839713730",
                "instance_id" => "480085569",
                "market_hash_name" => "AK-47 | Slate (Field-Tested)",
                "amount" => "1",
                "status" => 2
            ],
        ],
        ...
    ]
]
```

And you want to get only `start`, `total_count` and some keys from `listings` array:

```
$select = [
    "start",
    "total_count",
    "%listings%" => [
        "listing_id",
        "asset" => [
            "id",
            "market_hash_name"
        ]
    ]
];
```

You will get:

```
[
    "start" => 0,
    "total_count" => 2007,
    "listings" => [
        0 => [
            "listing_id" => "4014424551600801890",
            "asset" => [
                "id" => "27693743966",
                "market_hash_name" => "AK-47 | Slate (Field-Tested)",
            ],
        ],
        1 => [
            "listing_id" => "4014424551600801890",
            "asset" => [
                "id" => "27693743966",
                "market_hash_name" => "AK-47 | Slate (Field-Tested)",
            ],
        ],
        ...
    ]
]
```

### makeHidden(array $makeHidden)

Used to remove unnecessary keys from response.

The same as (select(array $select))[https://github.com/Allyans3/steam-market-api-v2/wiki/Chain-Methods#makehiddenarray-makehidden], but remove keys.

### withInspectData()

Used to get `inspect_items` array with data from CSGOFloat API.

**Only for `UserInventory` method** 