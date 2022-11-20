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

```
$curlOpts = [
    CURLOPT_COOKIE => "sessionid=*****************; steamCountry=**|***************************;",
    ...
];
```


### select(array $select)

Used to select only needed keys from response.


### makeHidden(array $makeHidden)

Used to remove unnecessary keys from response.

### withInspectData()

Used to get `inspect_items` array with data from CSGOFloat API.

**Only for `UserInventory` method** 