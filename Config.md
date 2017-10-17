# Config

The ISP-Tweeter config file is written in JSON. It contains variables needed to use ISP-Tweeter. For an example config, see [sample.json](http://github.com/owenthewizard/ISP-Tweeter/blob/master/sample.json). The values should be correctly formatted to be recognized by the program.

## Keys

### `NeedsConfig`

#### Expected values: `True`, `False`, example: `True`.

This key defines whether or not the config has been modified and is ready for use. It should be set to `False` for production use.

### `Debug`

#### Expected values: `True`, `False`, example: `True`.

This key defines whether the program is in debug mode, which is used for testing. In this mode it will always send a tweet, regardless of the threshold. The tweet will not `@` anyone, and will have a test message stating upload and download speed, along with a link to the test.

### `Threshold`

#### Expected values: Any `int`, example: `300`.

This key defines the threshold at which a tweet will be sent. If the upload or download speed is lower than this, a tweet is sent.

### `DSLR-CLI`

#### Expected values: Location of `dslrcli` binary, example: `/opt/dslrcli-linux-amd64`.

This key defines where the DSLReports speed test CLI client binary is located.

### `Platform`

#### Expected values: One of (`GPRS`, `3G`, `4G`, `WiFi`, `Wireless`, `Satellite`, `DSL`, `Cable`, `Fiber`, `Unsure`), example: `Fiber`.

This key describes your internet connection.

### `LatLong`

#### Expected values: `int`,`int`, example: `39,-77`.

This key defines a latitude and longitude to find the nearest DSLReports servers.

### `TweetAt`

#### Expected values: Twitter handle, example: `@FCC`

This key defines which twitter handles to `@` in the tweet.

### `DesiredSpeed`

#### Expected values: Any `string`, example: `100 Mbps`.

This key defines the speed you desire/pay for.

### `ConsumerKey`, `ConsumerSecret`, `AccessToken`, `AccessSecret`

#### Expected values: Twitter API keys.

These keys store your application's API keys used for OAuth authentication.