[![Store - GameSpice addon](https://raw.githubusercontent.com/gamespice-platform/store/main/docs/banner.png)](https://moddingcommunity.com/a/150-gs-store)

Godot 4.7+ addon for a catalogue and checkout of cosmetics, passes and bundles: prices, entitlements a dedicated server can check, and purchase intents handed to the TMC backbone. It never handles payment details. Part of the [GameSpice](https://github.com/gamespice-platform) addon family. It needs only [GameSpice Core](https://github.com/gamespice-platform/core).

This is a GameSpice addon, MIT licensed and built with Claude Code. `examples/store_selftest.tscn` is an offline headless test. The games in [Zee's Games](https://zeesgames.com) are built on GameSpice addons and run on live servers, but none of them vendors the store yet.

A catalogue is plain data. A player's entitlements are one small Dictionary (`owned`). Checkout turns a cart into a purchase intent: a priced, expiring, deterministic document the backbone settles. The game never sees a card number, and any request carrying one is refused.

## What it does

| Feature | State |
| --- | --- |
| Catalogue of cosmetics, passes and bundles with prices | Works |
| Cart and purchase intents handed to the TMC backbone (`GSStoreIntent`) | Works |
| Entitlements a dedicated server can check | Works |
| Sales, timed items (`duration`) and `requires` | Works |
| Refunds | Works |
| Cart line limit and intent expiry (`max_cart_lines`, `intent_ttl_seconds`) | Works |
| Handling payment details | Not provided, by design |

## Install / Getting started

1. Copy `addons/gs_store/` and `addons/gs_core/` into your project.
2. Enable gs-store in *Project > Project Settings > Plugins*.

```bash
git clone https://github.com/gamespice-platform/store
cp -r store/addons/gs_store your-project/addons/   # then enable the plugin; copy gs_core too
```

## Quick start

```gdscript
var cfg := GSStoreConfig.from_files().value      # defaults, cfg/addon/gs_store/*.yml, GS_STORE_*, --store-*
var cat := GSStoreCatalogue.from_dict({"items": [
    {"id": "skin_a", "kind": "cosmetic", "price": 300},
    {"id": "spray_b", "kind": "cosmetic", "price": 100},
    {"id": "starter", "kind": "bundle", "price": 350, "contents": ["skin_a", "spray_b"]}]}).value

var ent := GSStoreEntitlements.create()          # {owned: []}
var now := int(Time.get_unix_time_from_system())
var intent := GSStoreIntent.build(cfg, cat, ent, player_id, ["starter"], now)
if intent.ok:
    pass  # hand intent.value to the backbone; it settles payment on its own side

# the backbone re-prices it, then the game grants what was bought
if GSStoreIntent.verify(cat, intent.value, now).ok:
    ent = GSStoreEntitlements.fulfil(ent, cat, intent.value).value["entitlements"]

# a dedicated server gating a cosmetic
if GSStoreEntitlements.check(ent, ["skin_a"]).ok:
    pass
```

## Sales, timed items and refunds

An item may carry `sale: {price, from?, until?}`, `duration` (seconds the entitlement lasts; 0 is for good) and `requires: [ids]` that must already be owned. `price_at(id, now)` gives the price a cart pays; `GSStoreIntent.verify` checks a line against the price at the intent's creation time. `GSStoreEntitlements.grant(ent, cat, id, now)` starts the clock of a timed item (buying again extends it); `owns_at`, `prune` and `expiring` read it; `revoke` takes an item back for a refund. Pass `now` as 0 to grant timed items for good. See `examples/store_demo.gd`.

## Settings

Every number is a field on `GSStoreConfig`. A zero in a limit means unlimited.

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Off, no intent is built. |
| `currency` | `coins` | Label on every intent. |
| `max_cart_lines` | 0 | Most lines in a cart; 0 is unlimited. An over-limit cart is refused, never trimmed. |
| `intent_ttl_seconds` | 900 | How long an intent stays valid; 0 never expires. |
| `refuse_owned` | true | Refuse an intent for something already fully owned. |

## What it is not

- Not a payment processor: no card, bank or billing detail is accepted, stored or logged. `GSStoreIntent.check_request` refuses any request carrying such a key.
- Not round-based money: GameSpice Economy runs buy rounds inside a match. Store sells things between matches.
- Not inventory or loadouts: those consume entitlements. Store only says what a player owns.
- Not progression: GameSpice Progression names battle-pass rewards, the Store sells the pass.
- Not storage: keep entitlements with GameSpice Save or your own backend.

## Test

```bash
godot --headless --path . --import
godot --headless --path . res://examples/store_selftest.tscn
```

The self-test is offline and exits non-zero on any failure.

## Used by

### Zee's Games

Zee's Games is a collection of games I made on GameSpice, for demonstration and for fun. They show what the platform can do, and they run on live servers you can join. Anybody can create games on GameSpice, and each addon is its own repository and can be used separately from the games and from the rest of GameSpice.

No shipped game uses it yet; the example scene shows it.

The whole collection is at [zeesgames.com](https://zeesgames.com).

## Status

GameSpice is still a big work in progress and in active development. A lot of it works, but it is not ready yet.

GameSpice and the games built on it are now over 1.5 million lines of code as a whole. There is a lot to it, and that is a big part of why things take time. It is developed by one person right now, [gamemann](https://github.com/gamemann).

Expect rough edges and breaking changes. No dates are promised. Report problems on the [issue tracker](https://github.com/gamespice-platform/store/issues).

## Licence

MIT. See [LICENSE](LICENSE). Only the TMC back-end web infrastructure is not open source.
