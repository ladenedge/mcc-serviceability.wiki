<a name="Serviceability"></a>

## Serviceability
Module for the MCC serviceability check.

**Kind**: global class  

* [Serviceability](#Serviceability)
    * [new Serviceability(config)](#new_Serviceability_new)
    * _instance_
        * [.check(address, [callback])](#Serviceability+check)
        * [.select(address, [callback])](#Serviceability+select)
    * _inner_
        * [~callback](#Serviceability..callback) : <code>function</code>

<a name="new_Serviceability_new"></a>

### new Serviceability(config)
Constructs a Serviceability client with the supplied configuration.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | Configuration for the module. |
| config.endpoint | <code>string</code> | Full endpoint for the MCC serviceability API. |
| [config.verbose] | <code>boolean</code> | Whether to output detailed logging to stderr. |

<a name="Serviceability+check"></a>

### serviceability.check(address, [callback])
Checks an address for its serviceability.

**Kind**: instance method of [<code>Serviceability</code>](#Serviceability)  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>Object</code> | A string containing the username to authenticate. |
| address.Address1 | <code>string</code> | The first line of the address to check. |
| [address.City] | <code>string</code> | The city of the address to check. |
| [address.State] | <code>string</code> | The two-letter state code of the address to check. |
| [address.UnitNumber] | <code>string</code> | The unit number of the address to check. |
| address.Zip | <code>string</code> | The zip code of the address to check. |
| [callback] | [<code>callback</code>](#Serviceability..callback) | A response handler to be called when the function completes. |

<a name="Serviceability+select"></a>

### serviceability.select(address, [callback])
Select a serviceable address.

**Kind**: instance method of [<code>Serviceability</code>](#Serviceability)  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>Object</code> | An object containing the selected address. |
| address.Address1 | <code>string</code> | The first line of the address to select. |
| [address.City] | <code>string</code> | The city of the address to select. |
| [address.State] | <code>string</code> | The two-letter state code of the address to select. |
| [address.UnitNumber] | <code>string</code> | The unit number of the address to select. |
| address.Zip | <code>string</code> | The zip code of the address to select. |
| address.LocationId | <code>string</code> | The opaque location identifier of the address to select. |
| address.UnitId | <code>string</code> | The opaque unit identifier of the address to select. |
| [callback] | [<code>callback</code>](#Serviceability..callback) | A response handler to be called when the function completes. |

<a name="Serviceability..callback"></a>

### Serviceability~callback : <code>function</code>
A callback to handle both successful and failed requests.

**Kind**: inner typedef of [<code>Serviceability</code>](#Serviceability)  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>Error</code> | An Error object containing information about a failure, or null if the call succeeded. |
| response | <code>Object</code> | An object created from the body of the successful response. |