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
Keys that you need to have in proxy array:

```
$proxy = [
    "ip" + "port" or "domain_name",
    "user", "pass" if proxy support auth,
    "type" -> 0 => "HTTP", 1 => "HTTPS", 4 => "SOCKS4", 5 => "SOCKS5",
    "timeout" in seconds,
    "connect_timeout" in seconds,
    "user_agent"
];
```

### withCustomCurlOpts(array $curlOpts)

Used to make request with custom [CURL OPTIONS](https://www.php.net/manual/en/function.curl-setopt.php).
You also can use it instead of [withProxy($proxy)](https://github.com/Allyans3/steam-market-api-v2/wiki/Chain-Methods#withproxyarray-proxy) method as was explained in [Old Documentation](https://github.com/Allyans3/steam-market-api-v2/wiki/Old-Documentation#proxy)

```
$curlOpts = [
    CURLOPT_COOKIE => "sessionid=*****************; steamCountry=**|***************************;",
    ...
];


```