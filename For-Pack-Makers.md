# For pack makers

Everything about flasks is data or config, nothing is tied to one pack. This page is the overview with examples; all fields and the full lists are in [docs/DATAPACKS.md](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md). All paths are inside a data pack (`data/<namespace>/...`), KubeJS writes the same files. The numbers (charges, caps, death, respawn, the effect window) are in the [[Configuration]].

> **Updating from 0.1.0:** the boss drops moved from loot modifiers to the mob drop rule `bosses.json` (see [Boss drops](#boss-drops)), and chest rules of your pack need `templates` if their chests should give Flask Templates (see [Chest rules](#chest-rules)). Worlds load as they are.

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

## Affixes

*New in 0.2.0.* One file per affix in `data/<ns>/flaskborne/affix/<id>.json` (registry `flaskborne:affix`). Only the 12 **types** are code; everything else is data. Full fields, all types and the shipped files: [docs/DATAPACKS.md, Affixes](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md#affixes).

```json
{ "slot": "prefix", "type": "flaskborne:amount", "min": 10, "max": 20, "step": 1, "weight": 100 }
```

- **Fields:** `slot` (`prefix` or `suffix`, must match the type), `type`, `weight` (required), `min`/`max`/`step` (for types with a value), optional `applies_to` (`effects`, `variants`, `min_tier`), `color` (`#RRGGBB`, wins over the players' colors) and `model` (`<ns>:item/affix_template/<name>`).
- **Types:** prefixes `amount`, `recovery_rate`, `instant_share`, `max_charges`, `charges_per_use`, `charge_gain`, `charge_regen`, `low_life_instant`; suffixes `cleanse`, `extinguish`, `attribute`, `damage_reduction`. A new affix from these types needs no code, for example spell power on mana flasks:

```json
{ "slot": "suffix", "type": "flaskborne:attribute", "attribute": "spell_power:arcane", "operation": "add_multiplied_base", "min": 5, "max": 10, "step": 1, "weight": 60, "applies_to": { "effects": ["flaskborne:mana"] } }
```

- **Switch off** an affix of the mod: the same file with `"weight": 0` (no longer drawn, still works where it is). **Remove** it: the same file with `"neoforge:conditions": [{"type": "neoforge:false"}]`.
- **Names and texts:** language keys `affix.<ns>.<id>` (the word in names) and `affix.<ns>.<id>.desc` (the effect, `%s` for the value).
- **Effect tags** `flaskborne:cleanse/poison`, `wither`, `slowing`, `sight` decide what the cleansing suffixes remove; add effects of other mods with `"required": false`.
- Affixes are world data like the definitions: changes take effect when the world is loaded again. A mistake in a file gives one WARN line; the affix is never drawn and the world still loads.

## Recipes

In `data/flaskborne/recipe/`: the four tier 1 recipes, breaking down (`flaskborne:flask_salvage` with `shards_per_tier`, one file for all tiers), the bead recipes, quality (`flaskborne:flask_quality` with `quality_step` and `max_quality`), the affix recipe (`flaskborne:flask_affix` with `template`, `base` and `addition`, the material) and breaking down a template (`flaskborne:template_salvage` with `shards`, default 2). Override a file with the same path, or switch it off with `{"neoforge:conditions": [{"type": "neoforge:false"}]}`. The recipe book unlocks are in `data/flaskborne/advancement/recipes/misc/`.

## Boss drops

Put your bosses into the entity tags `flaskborne:drops/tier_2`, `tier_3`, `tier_4`:

```json
{ "replace": true, "values": ["#mypack:boss_tier_1", { "id": "somemod:big_boss", "required": false }] }
```

The chances are in the mob drop rule file `data/flaskborne/flaskborne/mob_drops/bosses.json` (flask and template per tier, see [Where flasks come from](Where-Flasks-Come-From)). An empty tag switches a tier off.

**Moved in 0.2.0:** in 0.1.0 the boss drops were the loot modifiers `flaskborne:boss_drops_tier_2..4` with the loot tables `flaskborne:boss_drops/tier_N`. They are gone. If your pack replaced them, move your chances to a file that replaces `bosses.json`; if your pack lists the modifier ids in its own `global_loot_modifiers.json`, take them out, otherwise bosses can drop twice. Tag files keep working. Details: [docs/DATAPACKS.md, Moving from 0.1.0](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md#moving-from-010).

## Mob drops

*New in 0.2.0.* Rules in `data/<ns>/flaskborne/mob_drops/*.json` give flasks, shards and templates when chosen mobs die, once per death and only for kills by a player (never fake players). They work like the chest rules (one rule per file or `{"rules": [...]}`, priority, replace a file by its id).

- **Pick mobs** by `entities` (ids and `#tags`), `require` (tags, all needed), `exclude` and `markers`: `apotheosis:invader`, `apotheosis:elite`, `brutalbosses:boss` for mobs that are no entity type of their own.
- **Results:** `flasks`, `shards`, `templates` (`chance`, `roll_min`, `roll_max`, `slot`) or `none`.
- **The mod's files:** `bosses.json`, and only with their mod `apotheosis.json`, `brutalbosses.json`, `renegades.json`. Switch one off with a file of the same path: `{"rules": []}` (with KubeJS in `kubejs/data/flaskborne/flaskborne/mob_drops/`).

Half the chances for minibosses among the tier 3 bosses:

```json
{ "priority": 10, "entities": ["#flaskborne:drops/tier_3"], "require": ["#flaskborne:minibosses"], "flasks": { "chance": 0.15, "tiers": { "3": 1 } }, "templates": { "chance": 0.2, "roll_min": 0.25, "roll_max": 1 } }
```

Bosses that destroy the drops around them (the Gauntlet of Bosses of Mass Destruction) get a chest rule for their reward chest instead. All fields: [docs/DATAPACKS.md, Mob drops](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md#mob-drops).

The loot functions `flaskborne:random_flask {"tier": N}` and `flaskborne:random_affix_template {"slot": "any", "roll_min": 0, "roll_max": 1}` work in any loot table and pack script.

## Chest rules

Files in `data/<ns>/flaskborne/chest_loot/`. Per chest only the matching rule with the highest `priority` counts.

A rule of your pack **replaces** the mod's rule for its chests, so give it `templates` (*new in 0.2.0*) if those chests should give Flask Templates. Rule files from 0.1.0 stay valid and give no templates.

Higher tiers and better templates in a big structure mod:

```json
{ "priority": 600, "patterns": ["^dungeons_arise:"], "flasks": { "chance": 0.06, "tiers": { "3": 2, "4": 1 } }, "shards": { "chance": 0.15, "min": 1, "max": 3 }, "templates": { "chance": 0.1, "roll_min": 0.25, "roll_max": 1 } }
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

*New in 0.2.0:* single mob types get their own number of charges with the data map `flaskborne:kill_charges`, in `data/flaskborne/data_maps/entity_type/kill_charges.json`:

```json
{ "values": { "renegades:warrior": { "charges": 10 }, "#minecraft:skeletons": { "charges": 3 } } }
```

The order is: `no_charges`, the markers (Apotheosis invaders and Brutal Bosses as bosses, elites as minibosses; server option `charges.markers`), the data map, the boss tag, the miniboss tag, monsters, animals. Other mods and pack scripts can give charges with the [[API]] (`grantCharges`).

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
