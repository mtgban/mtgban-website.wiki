# BAN Price API

API keys and the gateway at `https://api.mtgban.com/` are documented in the site guide's [API tab](https://www.mtgban.com/guide#api-getting-started), with an OpenAPI specification for each version. This page covers the same API on the game sites directly, with a `sig` signature.

This page documents version 2, under `/api/v2/`. Version 1, under `/api/mtgban/`, is still served; [Porting from v1 to v2](Porting-from-v1-to-v2) maps every version 1 field and option to its version 2 equivalent.

## Data format

Responses are JSON, compressed with GZIP. Every response has a `meta` section with the `date` of the request, the API `version` (`"2"`) and the `base_url` of the store redirect. A request that fails carries an `error` string instead of prices.

Prices are keyed by card id, then by finish, then by store tag, and each store lists its prices one per condition, best condition first, so the first entry is the store's best price for that finish.

* The finish is the one the card is sold in: `nonfoil`, `foil`, `etched`, a game's own such as `coldfoil` or `reverseholofoil`, or `sealed` for a sealed product. The `finishes` endpoint lists the ones a game uses.
* Each entry has a `price` in FLOAT64: the store's best price in that condition, the lowest for retail and the highest offer for buylist. Prices are in USD.
* `condition` is `NM` (Near Mint), `SP` (Slightly Played), `MP` (Moderately Played), `HP` (Heavily Played) or `PO` (Poor), and absent for an index price (such as TCGLow) and for sealed products. TCGplayer calls SP Lightly Played and PO Damaged; each store's own scale is read into these five.
* `qty` (INT) is the copies the store's own listings in that condition hold, or on a buylist the copies the store buys.
* `available` (INT) is every copy in that condition on sale at the store at any price, where it is counted.
* A missing `qty` or `available` means the store does not say, never zero; a missing `qty` on a buylist means no limit.
* A graded card's `condition` is its grade instead, and only the [graded endpoints](#graded-cards) price one.
* With an id that groups several printings, such as `tcg` or `mkm`, a condition holds the best price and the summed quantities of all of them.

A missing store, card or price is left out of the response rather than sent empty.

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

### Output id

Cards are keyed by their MTGBAN id unless the `id` query parameter asks for another one:

| id value   | description               |
|------------|---------------------------|
| `ban`      | MTGBAN ids (the default)  |
| `tcg`      | TCGplayer product ids     |
| `scryfall` | Scryfall ids              |
| `mtgjson`  | MTGJSON UUIDs             |
| `mkm`      | Cardmarket ids            |
| `ck`       | Card Kingdom ids          |
| `name`     | Card names                |

`ban` and `ck` give each finish its own id, so a card's foil prices sit under a second id (`<id>_f` for MTGBAN ids). `tcg`, `mkm` and `name` can cover several printings with one id; their prices are then the best of all of them, with the quantities summed. With `mkm`, a card is keyed by the product Cardmarket prices it under, and by our card database's Cardmarket id only where Cardmarket does not price it, so it covers every game Cardmarket sells. Any other `id` value is an error.

### Stores

Set `vendor` to one store tag, or several separated by commas, to get only those stores' prices. Only stores your signature can read are returned.

### Finish

Set `finish` to one finish key, such as `foil`, to get only that finish's prices. It does not apply to sealed products.

## Endpoints

The examples use `https://mtgban.com`, the Magic site; every game site serves the same endpoints for its own game.

### Edition snapshot

Prices for a single edition. Set codes follow [Scryfall](https://scryfall.com/sets)'s, and the `sets` endpoint lists the ones a game supports. Request `retail`, `buylist`, or `singles` for both. `all` is an alias of `singles`.

* https://mtgban.com/api/v2/retail/ZEN.json
* https://mtgban.com/api/v2/buylist/10E.json
* https://mtgban.com/api/v2/singles/AER.json

### Sealed products

The same for sealed products, with retail and buylist prices in a single call.

* https://mtgban.com/api/v2/sealed/ROE.json

### Graded cards

Prices for graded cards (slabs), which no other price endpoint includes: every one, one edition's, or one card's. They are retail prices, in JSON only.

* https://mtgban.com/api/v2/graded.json
* https://mtgban.com/api/v2/graded/LEA.json
* https://mtgban.com/api/v2/graded/7da23b15-dfb8-4267-9b33-d7a4c035c434.json

```json
"STRING": {
    "nonfoil": {
        "CKGraded": [
            { "condition": "PSA 9", "grader": "PSA", "score": 9, "price": 0.0, "qty": 0 },
            { "condition": "CGC 10 Pristine", "grader": "CGC", "score": 10, "label": "Pristine", "price": 0.0, "qty": 0 },
            { "condition": "Other slabs", "label": "SGC 9", "price": 0.0, "qty": 0 }
        ]
    }
}
```

* `condition` is the slab's grade, by grader (`PSA`, `BGS`, `CGC`, then `TAG`) and best grade first. `Other slabs`, last, holds the ones with no grader to file them under.
* `grader`, `score` (1 to 10, in half steps), and `label` are what the store says of the slab, each left out where it does not say. `label` is the rest of the grade, such as `Pristine` or `Black Label`, or the store's own wording for a slab that could not be read.
* Each grade and label is an entry of its own, with the lowest price and the summed quantities of its copies. Several `Other slabs` entries differ by `label`.

The stores endpoint marks the stores that sell them `graded`.

### Single card

Prices for one card, every finish included. The card can be named by its MTGBAN id, MTGJSON UUID, Scryfall id or TCGplayer product id.

* https://mtgban.com/api/v2/retail/7da23b15-dfb8-4267-9b33-d7a4c035c434.json
* https://mtgban.com/api/v2/buylist/5a59d111-6137-5f00-8448-81269da4900d.json

### Search

Prices for the cards a search finds, with the same query syntax as the site's search. URL-encode the query, `/` included.

* https://mtgban.com/api/v2/search/lightning%20bolt%20s%3Alea.json

Cards are keyed by Scryfall id, and sealed products by MTGJSON UUID, unless `id` asks for another. A store, condition or price filter in the query narrows the prices returned as well as the cards.

For the graded cards a search finds, request `search/retail/graded/`:

* https://mtgban.com/api/v2/search/retail/graded/black%20lotus.json

### The sets endpoint

* https://mtgban.com/api/v2/sets.json

```json
[
  "10E",
  "2ED",
  "2X2"
]
```

Every set code with prices, to use in an edition snapshot. `filter=sealed` or `filter=singles` keeps only the sets with sealed products or with singles.

### The stores endpoint

* https://mtgban.com/api/v2/stores.json

```json
{
  "sellers": [
    { "shorthand": "CKGraded", "name": "Card Kingdom Graded", "graded": true, "quantities": true, "updated": "STRING" },
    { "shorthand": "CT", "name": "Card Trader", "country": "EU", "quantities": true, "updated": "STRING" },
    { "shorthand": "TCGLow", "name": "TCG Low", "index": true, "updated": "STRING" }
  ],
  "vendors": [
    { "shorthand": "CK", "name": "Card Kingdom", "quantities": true, "credit_multiplier": 1.3, "updated": "STRING" }
  ]
}
```

* `shorthand` is the store's tag in price lists, and `name` its display name.
* `sealed` marks a store of sealed products, and `graded` a store of graded cards, which only the graded endpoints price.
* `index` marks a store whose prices index a market, which carry no `condition`; `quantities` a store whose prices carry `qty`.
* `credit_multiplier` is what a vendor's store credit is worth against its cash price, 1.3 for 30% more; `updated` is when the store's prices were collected.
* Only the stores you can read are listed. `filter=singles`, `filter=sealed`, or `filter=graded` keeps only the stores with that kind of prices.

### The finishes endpoint

* https://mtgban.com/api/v2/finishes.json

```json
[
  { "value": "nonfoil", "label": "Non-foil", "count": 0 },
  { "value": "foil", "label": "Foil", "count": 0 },
  { "value": "sealed", "label": "Sealed", "count": 0 }
]
```

The finish keys the game's prices use, commonest first. `count` is how many cards carry the finish, or products for `sealed`, and `filter` keeps singles or sealed.

### Full snapshot (deprecated)

Every price your signature can read, for `retail`, `buylist`, or `singles`:

* https://mtgban.com/api/v2/retail.json
* https://mtgban.com/api/v2/buylist.json
* https://mtgban.com/api/v2/singles.json

Full snapshots are large, need a signature and only come as JSON. This endpoint is deprecated and should not be used; request editions or cards instead.

## Redirect

MTGBAN offers a free redirect to any store's page for a card: concatenate the response's `meta.base_url`, the store tag and the card id, which can be an MTGBAN id, MTGJSON UUID, Scryfall id or TCGplayer product id.

> https://mtgban.com/go/CK/7da23b15-dfb8-4267-9b33-d7a4c035c434

## CSV output

Replace `.json` with `.csv` to get a CSV instead, for every endpoint but `singles`, `all`, the graded endpoints, and the full snapshots. The price CSV is the same as version 1's, one row per card and finish, and takes `tag=names` to name stores in full. It is meant to be read by people rather than parsed, and leaves out what a table cannot show.

## Authentication

Requests carry the `sig` query parameter, which grants the stores and modes (`retail`, `buylist`, `sealed`, `graded`) your access level includes.

Without a signature, a few demo stores can be tried within a daily limit per address:

| request | without a signature |
|---------|---------------------|
| One card, from `retail` or `buylist` | 5 a day |
| One edition, from `retail`, `buylist`, or `sealed` | 3 a day |
| `singles` and `all`, searches, and full snapshots, sealed and graded included | refused |
| The `sets`, `stores`, and `finishes` lists | not counted |

The day starts at midnight UTC. The [API plans page](https://mtgban.com/api-plans) has the ways to get full access.

## Response codes

| code | description | action |
|------|-------------|--------|
| 200  | Success | JSON or CSV is returned |
| 301  | Moved permanently | Request was made over an insecure channel, use https |
| 403  | Forbidden | The request needs a signature, or a plan that includes it |
| 429  | Too many requests | Perform fewer requests at the same time, or without a signature wait for the next day |
| 502  | Bad gateway | Server starting, try again later |
| 503  | Service unavailable | Server loading, try again later |

A 200 response can still carry an `error` field; check it before reading prices.

## Rate limits

Each user is granted a maximum of 10 requests per second.


## Changelog

### 2026-12-22

* Requests without a signature are limited to 5 cards and 3 editions a day per address; `singles`, `all`, searches, and the full sealed and graded snapshots now need one

### 2026-11-25

* Version 2 graded cards under `/api/v2/graded` and `/api/v2/search/retail/graded/`, with each slab's grader, score, and label, for access levels with the `graded` mode
* Graded cards are no longer in any other price endpoint or search, in either version, and version 1's `stores.json` no longer lists the stores that sell them
* Version 2 `singles`: retail and buylist prices in one call. `all` is now an alias of it
* Version 2's `stores.json` marks the stores that sell them `graded`, takes `filter=graded`, and has a `Graded` column at the end of its CSV

### 2026-10-07

* Version 2 search under `/api/v2/search/`

### 2026-10-06

* Version 2 under `/api/v2/`: prices by finish and by condition, with `qty` and `available`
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