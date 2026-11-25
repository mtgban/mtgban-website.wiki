# Porting from v1 to v2

Version 2 of the BAN Price API serves the same data as version 1, keyed differently: by finish first, then by store, with every condition a store prices as an entry of its own. It also prices graded cards, which version 1 does not. This page maps each version 1 field to its version 2 equivalent. [API Documentation](API-Documentation) describes both formats in full.

## URLs

Only the prefix changes. Paths, set codes and card ids stay the same, and so do the query options but the three listed below.

| | Version 1 | Version 2 |
|---|---|---|
| Gateway, with an API key | `https://api.mtgban.com/v1/{game}/...` | `https://api.mtgban.com/v2/{game}/...` |
| Game site, with `sig` | `https://www.mtgban.com/api/mtgban/...` | `https://www.mtgban.com/api/v2/...` |

For example, `retail/ZEN.json?id=tcg` becomes `https://api.mtgban.com/v2/magic/retail/ZEN.json?id=tcg`.

What stays the same:

* `sets.json`, every price endpoint, and the `id`, `vendor`, `finish` and `filter` options.
* CSV output: `.csv` under version 2 returns the version 1 CSV.
* `error`, `meta.date` and `meta.base_url`, and the store redirect (`base_url` + store tag + card id).

What changes:

* `meta.version` is `"2"`.
* `qty` and `conds` are not options any more: version 2 always returns every condition and every quantity a store reports. Drop them from your requests.
* `tag` is not an option any more: prices are always keyed by store tag (`CK`, `TCGLow`). If you used `tag=names`, look each tag's name up in `stores.json`.
* `stores.json` returns objects instead of an array of tags: `{"sellers": [...], "vendors": [...]}`, each store with its `shorthand` (the key in price lists), `name`, `country`, and whether it is `sealed`, an `index` (its prices carry no condition) or carries `qty`, a vendor's `credit_multiplier`, and when its prices were `updated`. The tags are the `shorthand` fields.
* `finishes.json` is new: the finish keys the game's prices use, each with a `label` and a `count`.
* MTGBAN ids are `id=ban`, not `id=mtgban`. They are still the default, so a request that leaves `id` out needs no change; one that sends `id=mtgban` sends `id=ban` instead.
* An `id` value version 2 does not know is an error, `mtgban` included. Version 1 answers it with MTGBAN ids, so a misspelt `id` that went unnoticed there now fails.
* `singles` is new, the same as `all` under the name that goes with `sealed` and `graded`. `all` still works.
* Graded cards are new: `graded.json`, `graded/{SET}.json`, `graded/{id}.json`, and `search/retail/graded/...`. Version 1 no longer prices them at all, so stores such as `CKGraded` and `ABUGraded` can only be read here. See [Graded cards](API-Documentation#graded-cards).
* Search is under version 2 too, `search/...` with the version 2 response shape. Its cards are keyed by Scryfall id (MTGJSON UUID for sealed) unless `id` says otherwise, as in version 1.

## Response shape

A version 1 store object holds one field per finish:

```json
"retail": {
    "<card id>": {
        "CK": {
            "regular": 12.99, "foil": 39.99, "cond": "NM",
            "qty": 8, "qty_foil": 1,
            "conditions": { "NM": 12.99, "SP": 10.50, "NM_foil": 39.99 },
            "quantities": { "NM": 6, "SP": 2, "NM_foil": 1 }
        }
    }
}
```

Version 2 moves the finish above the store and lists one entry per condition, best condition first:

```json
"retail": {
    "<card id>": {
        "nonfoil": {
            "CK": [
                { "condition": "NM", "price": 12.99, "qty": 6 },
                { "condition": "SP", "price": 10.50, "qty": 2 }
            ]
        },
        "foil": {
            "CK": [
                { "condition": "NM", "price": 39.99, "qty": 1 }
            ]
        }
    }
}
```

## Field by field

`list` below is `retail[id][finish][store]` (or `buylist[...]`), and `list[0]` is its first entry.

| Version 1 | Version 2 |
|---|---|
| `[id][store].regular` | `[id]["nonfoil"][store][0].price` |
| `[id][store].foil` | `[id]["foil"][store][0].price` |
| `[id][store].etched` | `[id]["etched"][store][0].price` |
| `[id][store].sealed` | `[id]["sealed"][store][0].price` |
| `cond` | `list[0].condition` |
| `qty`, `qty_foil`, `qty_etched`, `qty_sealed` | the sum of `qty` over the finish's `list` |
| `conditions["SP"]`, `conditions["SP_foil"]` | `price` of the entry whose `condition` is `"SP"`, under `nonfoil` or `foil` |
| `quantities["SP"]`, `quantities["SP_foil"]` | `qty` of the same entry |
| (none) | `available`: every copy in the condition on sale at any price, where it is counted |

An index price (TCGLow, Cardmarket trends and the like) is a one-entry list with no `condition`, such as `[{ "price": 11.25 }]`, as a sealed product's is.

## Differences to watch for

**Absent means unknown, not zero.** A missing `qty` or `available` means the store does not say. On a buylist, a missing `qty` means no limit.

**Each condition's price is the best one.** In version 1, `conditions` held the last listing seen in each condition, which could be a store's most expensive copy in that condition, and `quantities` held that listing's count only. In version 2 each condition has the best price there (the lowest for retail, the highest offer for buylist) and the copies of every listing at it added up. Per-condition numbers can therefore move when you switch. For an id that covers one printing, the headline price, `list[0].price`, matches version 1's.

**Ids that group printings no longer overwrite.** With `id=tcg`, `id=mkm` or `id=name`, one id can cover several printings. Version 1 kept only the last printing's price for each finish; version 2 keeps the best price and sums the quantities of all of them.

**`id=mkm` reads Cardmarket's own catalog.** Version 1 keys a card by the Cardmarket id our card database holds, which only Magic and Lorcana cards reliably have, and leaves out a card without one. Version 2 keys it by the product Cardmarket prices it under, and falls back to the database's id only where Cardmarket does not price it. Expect Pokemon, Yu-Gi-Oh, Flesh and Blood and One Piece cards under `id=mkm`, which version 1 almost never returns, and a few Magic cards under a different id than version 1 gives them.

**A game's own finishes have their own keys.** Version 1 only has `regular`, `foil` and `etched`, so other games' finishes, such as `holofoil`, `reverseholofoil` or `coldfoil`, were filed under `foil` or `regular`. Version 2 keys them by their own name, so iterate over the finishes a card has rather than looking up `"foil"` alone.

**`qty` and `available` are different counts.** `qty` is the copies a store's own listings in that condition hold. `available` is every copy in the condition on sale there at any price, where something counts it: TCGplayer's listed copies, TCGplayer Direct's own stock, and the copies some stores report beside their price. TCGplayer Direct's stock, which version 1 used to report as `qty`, is `available` in version 2. A store can carry one, both or neither.

**Responses are larger.** Every condition of every store is always included, where version 1 never put per-condition data in a full snapshot of several stores. Prefer edition or single-card requests over full snapshots.

## A version 1 view of a version 2 response

If your code reads version 1 objects, this Python function rebuilds them from a version 2 section (`response["retail"]` or `response["buylist"]`), so you can switch the URL first and port the rest later. It is not for the graded endpoints, whose conditions are grades. Finishes version 1 has no field for are left out, and `available` has no version 1 equivalent.

```python
V1_FIELDS = {"nonfoil": "regular", "foil": "foil", "etched": "etched", "sealed": "sealed"}
V1_SUFFIX = {"nonfoil": "", "foil": "_foil", "etched": "_etched", "sealed": ""}
V1_QTY = {"nonfoil": "qty", "foil": "qty_foil", "etched": "qty_etched", "sealed": "qty_sealed"}

def v1_view(section):
    out = {}
    for card_id, finishes in section.items():
        for finish, stores in finishes.items():
            field = V1_FIELDS.get(finish)
            if field is None:
                continue
            for store, entries in stores.items():
                obj = out.setdefault(card_id, {}).setdefault(store, {})
                obj[field] = entries[0]["price"]
                if "condition" in entries[0]:
                    obj["cond"] = entries[0]["condition"]
                qty = sum(g.get("qty", 0) for g in entries)
                if qty:
                    obj[V1_QTY[finish]] = qty
                for g in entries:
                    if "condition" not in g:
                        continue
                    tag = g["condition"] + V1_SUFFIX[finish]
                    obj.setdefault("conditions", {})[tag] = g["price"]
                    if "qty" in g:
                        obj.setdefault("quantities", {})[tag] = g["qty"]
    return out
```

For example, the best nonfoil price at each store for one card:

```python
for store, entries in response["retail"][card_id].get("nonfoil", {}).items():
    print(store, entries[0]["price"], entries[0].get("condition", "index"))
```
