# Retrieving Currencies
The way that BP Python API retrieves currencies is by retrieving the JSON response that BP's API sends. <br>
The API (this github's API) puts that JSON into a dictionary, caches it (if enabled), and returns the response. <br>
<br>
# allcurrencies()
Retrieves a raw dict of all the currencies into the dict and then returns dict.<br>
- No arguments needed. <br>
**Response:**<br>
`response` - [dict] Raw dict of all currencies
# metalValue()
Gives a dict that focuses on `Refined Metal` only. <br>
- No arguments needed. <br>
**Response [dict]:** <br>
`name` - Sends the name of the metal (Most likely `Refined Metal`) <br>
`value` - value in float <br>
`currency` - type of currency for value (Most likely `usd`)
# keyValue()
Gives a dict that focuses on `Mann Co. Supply Crate Key` only. <br>
**Note**: The name has been simplified to `Mann Co. Key` <br>
- No arguments needed. <br>
**Response [dict]:** <br>
`name` - Sends then name of the dict (Most likely `Mann Co. Key`)<br>
`value` - value in float <br>
`currency` - type of currency for value (Most likely `metal`)