# BAN Price API

API keys and the gateway at `https://api.mtgban.com/` are documented in the site guide's [API tab](https://www.mtgban.com/guide#api-getting-started), with an OpenAPI specification for each version. This page covers the same API on the game sites directly, with a `sig` signature.

There are two versions. Version 1 is under `/api/mtgban/` and version 2 under `/api/v2/`; they take the same endpoints and options except where noted below.

## Data format

API responses are transmitted using JSON encoding, compressed using GZIP. Data uses the concept of unsorted dictionaries to represent a key:value pair.

There is a metadata `meta` section, containing the `date` of the API request and the `version` of the API.

* For `retail` and `buylist` entries, there is a dictionary of card objects, keys are encoded as STRING.
* For each card object, there is a dictionary of store objects, keys are encoded as STRING.
  * To know which keys are support, you may query the `/stores.json` endpoint.
* For each store object, there three optional keys, `regular`, `foil`, and `etched` STRING.
  * The presence of these keys depends on the card properties and on the id output requested
* For each price object, there is a price value in FLOAT64.
  * This value represents the best available price on the platform: the lowest for retail, the highest for buylist.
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

## Data format, version 2

Version 2 keys each card object by finish, then by store tag, and lists that store's prices one per condition, best condition first, so the first entry is the store's best price for that finish.

* The finish is the one the card is sold in: `nonfoil`, `foil`, `etched`, a game's own such as `coldfoil` or `reverseholofoil`, or `sealed` for a sealed product.
* Each entry has a `price` in FLOAT64: the store's best price in that condition, the lowest for retail and the highest offer for buylist.
* `condition` is `NM` (Near Mint), `SP` (Slightly Played), `MP` (Moderately Played), `HP` (Heavily Played) or `PO` (Poor), and absent for an index price (such as TCGLow) and for sealed products. TCGplayer calls SP Lightly Played and PO Damaged; each store's own scale is read into these five.
* `qty` (INT) is the copies the store's own listings in that condition hold, or on a buylist the copies the store buys.
* `available` (INT) is every copy in that condition on sale at the store at any price, where it is counted: TCGplayer's listed copies and TCGplayer Direct's own stock, from a daily scrape, and the copies some stores report beside their price.
* A missing `qty` or `available` means the store does not say, never zero; a missing `qty` on a buylist means no limit.
* With an id that groups several printings, such as `tcg` or `mkm`, a condition holds the best price and the summed quantities of all of them.

```json
{
    "meta": {
        "date": "STRING",
        "version": "2",
        "base_url": "STRING"
    },
    "retail": {
        "STRING": {
            "nonfoil": {
                "STRING": [
                    { "condition": "NM", "price": 0.0, "qty": 0 },
                    { "condition": "SP", "price": 0.0, "qty": 0 }
                ],
                "STRING": [
                    { "condition": "NM", "price": 0.0, "available": 0 }
                ],
                "STRING": [
                    { "price": 0.0 }
                ]
            },
            "foil": {
                "STRING": [
                    { "condition": "NM", "price": 0.0, "qty": 0 }
                ]
            }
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

With `mkm`, version 1 uses the Cardmarket id our card database holds, which only Magic and Lorcana cards reliably have; a card without one is left out of the response. Version 2 uses the product Cardmarket prices the card under, and the database's id only where Cardmarket does not price it, so it covers every game Cardmarket sells.

Version 2 takes every option below except `qty`, `conds` and `tag`: its responses always carry every condition and every quantity a store reports, and key prices by store tag, which its `stores.json` maps to each store's name. Version 2 spells the MTGBAN UUID `ban` instead of `mtgban`. Any other `id` value outside the table above (or `name`) is an error in version 2, `mtgban` included, where version 1 falls back to the MTGBAN UUID.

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

## Version 2

Every endpoint above is also served under `/api/v2/` with the version 2 data format, such as https://www.mtgban.com/api/v2/retail/ZEN.json. Its price CSV is the same as version 1's.

Version 2's stores endpoint, https://www.mtgban.com/api/v2/stores.json, describes each store instead of listing tags:

```json
{
  "sellers": [
    { "shorthand": "CT", "name": "Card Trader", "country": "EU", "quantities": true, "updated": "STRING" },
    { "shorthand": "TCGLow", "name": "TCG Low", "index": true, "updated": "STRING" }
  ],
  "vendors": [
    { "shorthand": "CK", "name": "Card Kingdom", "quantities": true, "credit_multiplier": 1.3, "updated": "STRING" }
  ]
}
```

* `shorthand` is the store's key in price lists, and `name` its display name.
* `index` marks a store whose prices index a market, which carry no `condition`; `quantities` a store whose prices carry `qty`.
* `credit_multiplier` is what a vendor's store credit is worth against its cash price, 1.3 for 30% more; `updated` is when the store's prices were collected.
* Only the stores you can read are listed, and `filter` narrows them as in version 1.

Version 2 also adds https://www.mtgban.com/api/v2/finishes.json, the finish keys the game's prices use, commonest first:

```json
[
  { "value": "nonfoil", "label": "Non-foil", "count": 0 },
  { "value": "foil", "label": "Foil", "count": 0 },
  { "value": "sealed", "label": "Sealed", "count": 0 }
]
```

`count` is how many cards carry the finish, or products for `sealed`, and `filter` keeps singles or sealed. Both endpoints support CSV by replacing the extension.

[Porting from v1 to v2](Porting-from-v1-to-v2) maps every version 1 field to its version 2 equivalent.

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

### 2026-10-06

* Version 2 under `/api/v2/`: prices by finish and by condition, with `qty` and `available`
* Version 1 `qty` no longer carries TCGplayer Direct's stock; version 2 reports it as `available`
* Version 2's `stores.json` describes each store, and `finishes.json` lists the finishes prices are keyed by
* Version 2 takes no `tag`: prices are keyed by store tag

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