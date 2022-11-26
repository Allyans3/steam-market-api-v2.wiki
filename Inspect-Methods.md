**v4.0.0 or later is required to use this Inspect Methods.**

Just allow you to get full information about CS:GO item.

## Methods

### InspectItem

This method interact with [CSGOFloat Inspect Link API](https://github.com/csgofloat/inspect)

```php
$api = new SteamApi();

$inspectLink = "steam://rungame/730/76561202255233023/+csgo_econ_action_preview%20M3267882520477718672A19612828092D2642074259339382751";

$api->inspectItem(inspectLink);
```

The response you can find on [CSGOFloat Inspect Link API](https://github.com/csgofloat/inspect#reply)

### InspectItemV2

This method interact with SIH Extension API.

```php
$api = new SteamApi();

$inspectLink = "steam://rungame/730/76561202255233023/+csgo_econ_action_preview%20M3267882520477718672A19612828092D2642074259339382751";

$api->inspectItemV2(inspectLink);
```