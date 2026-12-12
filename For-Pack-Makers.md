# For pack makers

Everything about flasks is data or config, nothing is tied to one pack. This page is the overview with examples; all fields and the full lists are in [docs/DATAPACKS.md](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md). All paths are inside a data pack (`data/<namespace>/...`), KubeJS writes the same files. The numbers (charges, caps, death, respawn) are in the [[Configuration]].

## Flask definitions

One file per flask in `data/<ns>/flaskborne/flask/<id>.json`. A new flask needs a definition, a model in `assets/<ns>/models/item/flask/` and a texture.

```json
{
  "effect": "flaskborne:life",
  "tier": 2,
  "max_charges": 30,
  "charges_per_use": 10,
  "amount": 0.0,
  "amount_percent": 0.3,
  "duration_ticks": 100,
  "instant_share": 0.0,
  "model": "flaskborne:item/flask/life_overtime_t2"
}
```

- A sip restores `(amount + amount_percent x maximum) x (1 + quality / 100)`. `instant_share` 0 = all over `duration_ticks`, 1 = all at once.
- Optional `rarity` (`common` ... `epic` or a rarity of another mod); without it the rarity follows the tier.
- A definition with a mistake gets one WARN line and its flasks show as "Unknown Flask"; the world still loads.
- Definitions are world data: changes take effect when the world is loaded again, **not with `/reload`**.
- Name: language key `flask.<namespace>.<id>`. Give a flask: `/give @s flaskborne:flask[flaskborne:flask="mypack:my_flask"]`.

## Recipes

In `data/flaskborne/recipe/`: the four tier 1 recipes, breaking down (`flaskborne:flask_salvage` with `shards_per_tier`, one file for all tiers), the bead recipes and quality (`flaskborne:flask_quality` with `quality_step` and `max_quality`). Override a file with the same path, or switch it off with `{"neoforge:conditions": [{"type": "neoforge:false"}]}`. The recipe book unlocks are in `data/flaskborne/advancement/recipes/misc/`.

## Boss drops

Put your bosses into the entity tags `flaskborne:drops/tier_2`, `tier_3`, `tier_4`:

```json
{ "replace": true, "values": ["#mypack:boss_tier_1", { "id": "somemod:big_boss", "required": false }] }
```

Chances are in the loot tables `flaskborne:boss_drops/tier_N`. The loot function `flaskborne:random_flask {"tier": N}` works in any loot table and picks a random valid definition of that tier, your pack's included.

## Chest rules

Files in `data/<ns>/flaskborne/chest_loot/`. Per chest only the matching rule with the highest `priority` counts.

Higher tiers in a big structure mod:

```json
{ "priority": 600, "patterns": ["^dungeons_arise:"], "flasks": { "chance": 0.06, "tiers": { "3": 2, "4": 1 } }, "shards": { "chance": 0.15, "min": 1, "max": 3 } }
```

A boss that places a reward chest instead of dropping loot:

```json
{ "priority": 600, "tables": ["somemod:chests/boss_reward"], "flasks": { "chance": 0.35, "tiers": { "4": 1 } } }
```

Loot tables of the chest type that are no chests (trades, rewards): exclude them.

```json
{ "priority": 900, "patterns": ["^somemod:agreement/"], "none": true }
```

Switch one of Flaskborne's files off with a file of the same path containing `{"rules": []}`.

## Which kills give charges

| Entity tag | Effect |
|---|---|
| `flaskborne:no_charges` | never gives charges, wins over everything |
| `flaskborne:bosses` | boss kill and boss hits |
| `flaskborne:minibosses` | miniboss kill |
| `flaskborne:grants_charges` | counts as a monster |
| `flaskborne:animals` | counts as an animal (for animals of mods that are no vanilla `Animal`) |

Summons or companions of mods that are animals can go into `flaskborne:no_charges`.

## Number of slots

Two places by default. Change **both** files:

- `data/flaskborne/curios/slots/flask.json`: `"size": 3`
- `data/flaskborne/accessories/slot/flask.json`: `"amount": 3, "operation": "set"`

With Accessories, the Curios file alone gives the wrong number. Keep the player listed directly in `data/flaskborne/curios/entities/flask.json`, not through an entity tag. There are keys for slots 1 to 5.

## Accessories group

The slots have their own group "Flasks" (`data/flaskborne/accessories/group/flasks.json`). Switch it off with `{ "replace": true, "slots": [] }` in a file of the same path, then list `flask` in another group if you like.

## Statscope and RarityCore

- **Statscope:** Flaskborne ships the item tags and the rule file `assets/flaskborne/statscope/rules/flaskborne.json`. Change lines with a rule file in `config/statscope/rules/`.
- **RarityCore:** tiers follow the item rarity. RarityCore 1211.14.9 drops rules from data packs; Flaskborne sets the tier itself, and your own rules go into `config/raritycore/` (they win).

## Configs

Ship `config/flaskborne/server.json` and `client.json` with your pack to set your own defaults, for example the HUD position next to your HUD layout.
