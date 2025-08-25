# BAN Price API

## Data format

API responses are transmitted using JSON encoding, compressed using GZIP. Data uses the concept of unsorted dictionaries to represent a key:value pair.

There is a metadata `meta` section, containing the `date` of the API request and the `version` of the API.

* For `retail` and `buylist` entries, there is a dictionary of card objects, keys are encoded as STRING.
* For each card object, there is a dictionary of store objects, keys are encoded as STRING.
  * To know which keys are support, you may query the `/stores.json` endpoint.
* For each store object, there three optional keys, `regular`, `foil`, and `etched` STRING.
  * The presence of these keys depends on the card properties and on the id output requested
* For each price object, there is a price value in FLOAT64.
  * This value represent the highest available price on the platform.
  * The condition of the price is represented by the `cond`
  * (optional) The store object may contain additional keys, namely `qty`, `qty_foil`, and `qty_etched` STRING.
    * Each qty object is a quantity value in INT.
    * This value is tied to the highest available price reported.
  * (optional) The store object may contain an additional dictionary for condition prices.
    * Keys for condition can be `NM`, `SP`, `MP`, `HP`, and `PO` STRING, or `NM_foil`, `SP_foil`, `MP_foil`, `HP_foil`, and `PO_foil` STRING or `NM_etched`, `SP_etched`, `MP_etched`, `HP_etched`, and `PO_etched` STRING.
    * For each condition key, there is a price value in FLOAT64.

A null object (missing store, missing card, or missing price) will not be represented, and thus will simply be left out of the response.

The price values are in USD.

```json
{
    "error": "",
    "meta": {
        "date": "STRING",
        "version": "STRING",
        "base_url": "STRING"
    },
    "retail": {
        "STRING": {
            "STRING": {
                "regular": 0.0,
                "cond": "NM"
            },
            "STRING": {
                "regular": 0.0,
                "foil": 0.0
            },
            "STRING": {
                "foil": 0.0,
                "qty_foil": 0
            },
            "STRING": {
                "regular": 0.0,
                "conditions": {
                     "NM": 0.0
                },
                "quantities": {
                     "NM": 0
                }
            },
        }
    },
    "buylist": {}
}
```

## Options

### Change output ID

It is possible to change the output id of the returned card objects from the default MTGBAN UUID.

This is done by setting the `id` query parameters to one of the following options:

| id value   | description               |
|------------|---------------------------|
| `tcg`      | Use TCGplayer Product Ids |
| `scryfall` | Use Scryfall hashes       |
| `mtgjson`  | Use MTGJSON UUID          |
| `mkm`      | Use Cardmarket ids        |
| `ck`*      | Use Cardkingdom ids       |
| `mtgban`*  | Use MTGBAN UUID           |

* = Note that these values separate foil and regular prices under two different ids.

### Quantities details

It is possible to request quantities to be embedded in the response: set `qty` to `true`.
The returned value corresponds to the entire inventory available across conditions (if retail) or the amount requested for purchase. 
Note that only a few stores export this kind of information, and buylists will typically only provide the NM price.

It `conds` is also set, it is possible to export the `quantities` with per condition quantities, under a single edition, single vendor, or set of cards modes. 

### Single vendor details

It is possible to request detailed information of a single vendor: set `vendor` to the desired vendor tag.
The response will contain an additional dictionary (`conditions`) with per condition prices always.

### Single card details

When requesting single card prices, it is possible to obtain the a detailed dictionary of per-condition prices.
Set the `conds` query parameter to `true`.

## Endpoints

### Edition snapshot

You can select a subset of the data, filtering a single edition only. We follow [Scryfall](https://scryfall.com/sets) naming convention as a reference. You can also query the `sets` endpoint and retrieve the list of set codes currently supported.

* https://www.mtgban.com/api/mtgban/retail/ZEN.json
* https://www.mtgban.com/api/mtgban/buylist/10E.json
* https://www.mtgban.com/api/mtgban/all/AER.json

This mode supports JSON by default, but also CSV by replacing the extension, such as https://www.mtgban.com/api/mtgban/buylist/10E.csv.

### Sealed products

The sealed endpoint operates essentially in the same way as above, except that both retail and buylist results are provided in a single call.

* https://www.mtgban.com/api/mtgban/sealed/ROE.json

This mode supports JSON by default, but also CSV by replacing the extension.

### The sets endpoint

* https://www.mtgban.com/api/mtgban/sets.json

```json
[
  "10E",
  "2ED",
  "2X2"
]
```

By querying this endpoint, you will retrieve an array of strings listing all the supported edition, that can be subsequently queried with the syntax above. This endpoints supports a `filter` query parameter accepting `sealed` or `singles` to only retrieve the set codes containing sealed and singles data respectively.

This mode supports JSON by default, but also CSV by replacing the extension.

### The stores endpoint

* https://www.mtgban.com/api/mtgban/stores.json

```json
[
  "CK",
  "TCGDirect",
  "SCG"
]
```

This endpoint lists all the available tags you can use to parse the stores data. It supports a `filter` query parameter accepting `sealed` or `singles` to only retrieve the stores containing sealed and singles data respectively.

By default, the store tags will be displayed, same format as you'd find in a default API call, but also the full names are available, by setting the `tag` query parameter to `names`. In both cases, the order will be the same.

This mode supports JSON by default, but also CSV by replacing the extension.

### Single card price

You can select a single card too. Both `foil` and `regular` prices will be provided.

The API supports MTGBAN ids, MTGJSON UUIDs, Scryfall hashes, or TCGplayer ids.

* https://www.mtgban.com/api/mtgban/retail/7da23b15-dfb8-4267-9b33-d7a4c035c434.json
* https://www.mtgban.com/api/mtgban/buylist/5a59d111-6137-5f00-8448-81269da4900d.json

This mode supports JSON by default, but also CSV by replacing the extension.

### Full snapshot (deprecated)

The default endpoint provides a full snapshot of the data you were given access to.
You can request `retail`, `buylist`, or `all` for both types of pricing.

* https://www.mtgban.com/api/mtgban/retail.json
* https://www.mtgban.com/api/mtgban/buylist.json
* https://www.mtgban.com/api/mtgban/all.json

Note that full snapshots only offer JSON output. This endpoint is deprecated, and should not be used.

## Redirect

MTGBAN offers a free to use redirect endpoint. Any single card page can be reached by building the url using data present in the response. The URL is built by concatenating the `Metadata.BaseURL` value with the vendor tag, followed by the card hash. The hash format can be any of MTGBAN ids, MTGJSON UUIDs, Scryfall hashes, or TCGplayer ids.

Example:

> https://www.mtgban.com/go/CK/7da23b15-dfb8-4267-9b33-d7a4c035c434

## CSV Output

It is possible to change the output of the API from JSON to CSV - simply replace `.json` with `.csv` in the examples above.
Note however that the output is meant to be human-readable, and not machine usable, and some features too complex to represent will be absent from the export.
Also note that this feature is not available when making a full snapshot request.

## Authentication

All requests need to have the `sig` query parameter passed through.
The signature will grant access to one mode of operations (`retail`/`buylist`/`all`) according to the access level you were granted.

## Response codes

| code | description | action |
|------|-------------|--------|
| 301  | Moved permanently | Request was made over an insecure channel, use https |
| 492  | Too many requests | Perform fewer requests at the same time |
| 502  | Bad gateway | Server boostrap, try again later |
| 503  | Service unavailable | Server loading, try again later |
| 200  | Success     | JSON is returned |

Please note that when JSON is returned you should check the `error` field for any problem reported while parsing the request.

## Rate limits

Each user is granted a maximum of 10 requests per second.


## Changelog

### 2025-08-25

* Added option to retrieve store names
* Removed compatibility layer for store names, now tags are provided by default

### 2024-09-03

* You can set store name display style with `tag` query parameter.
* Sealed and Index scrapers do not initialize the condition field to a constant "NM"

### 2024-07-04

* New endpoint to retrieve available store keys

### 2024-05-01

 * The `quantities` dictionary is available
 * The generic `cond` field is available
 * Per-condition pricing requirements are relaxed
 * New endpoint to retrieve available set codes

### 2024-04-10

 * The API supports reporting sealed prices

### 2022-08-10

 * Quantity and conditions query parameters are decoupled and can be requested at the same time.
 * The condition dictionary for buylist data returns a full map, containing the 

### 2021-10-04

 * It is possible to export data as csv.

### 2021-08-17

 * You can obtain condition prices from single card requests too.

### 2021-07-07

 * You can request data from a single vendor. The output will include per condition prices as available

### 2021-07-01

 * You can use TCG IDs in singles input requests
 * You can request quantities available by setting `qty=true` query parameter (only available for selected vendors)
 * You can go to the vendor retail page by concatenating the `Metadata.BaseURL`, the vendor tag, and the id/hash of the card

### 2021-06-01

 * Initial public version