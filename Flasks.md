# Flasks

![All 16 flasks by tier](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/flasks.png)

## Kinds

- **Flask:** restores its amount over 5 seconds.
- **Vial:** restores less, but at once.
- **Life** for everyone, **mana** only with [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg). Mana flasks pay back mana debt first and never cause mana sickness.

![Tooltip of a Silvered Mana Flask](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/tooltip-mana.png)

## Tiers

The cap shows the tier, the color of the name shows the rarity.

| Tier | Name | Rarity | Flask (over 5 s) | Vial (instant) | Charges | Per sip | Sips |
|---|---|---|---|---|---|---|---|
| 1 | Corked | Common | 25 % | 15 % | 30 | 10 | 3 |
| 2 | Silvered | Uncommon | 30 % | 18 % | 30 | 10 | 3 |
| 3 | Blacksteel | Rare | 35 % | 21 % | 40 | 10 | 4 |
| 4 | Gilded | Epic | 40 % | 24 % | 40 | 10 | 4 |

## Amount

A sip restores a **share of your maximum**: max life for life flasks, max mana for mana flasks. The maximum is read at the moment you drink and stays fixed for that sip. So a flask grows with your character and stays useful in any pack. The tooltip shows the share and what it means for you right now, for example "Restores 25% of max Life (5) over 5 s".

- Healing goes through the normal healing of the game: healing bonuses and anti-heal effects of bosses and other mods apply.
- **Sips stack:** every sip runs on its own. Drinking at full life is allowed and costs charges.
- There is no drinking animation and no slowdown.

![Tooltips](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/tooltips.png)

## Charges

Only flasks in a **flask slot** get charges, all of them the same amount.

| What | Charges (default) |
|---|---|
| Monster | 2 |
| Animal without an owner (pig, cow, chicken ...) | 1 |
| Miniboss | 15 |
| Boss | 30, plus 2 for the killing blow |
| Hit on a boss that deals damage | 2, at most every 2 seconds |

- Kills by your arrows, spells, tamed animals and summons (also Spell Engine summons) count for you, and so does a death by fire or falling right after your hit.
- Normal kills give at most **10 charges per second**, so one area spell does not fill all flasks at once. Bosses and minibosses are never capped.
- Fake players (deployers, colony workers, mob farms) give nothing.
- On death the flasks stay in their slots, and after a respawn they are full.
- A pack can change all numbers ([[Configuration]]) and what counts as a boss or a monster ([For pack makers](For-Pack-Makers)).

## Quality

Quality goes up by 1 % per Tempered Bead in the smithing table, up to +20 % ([[Recycling]]). It raises the amount of a sip and the highest number of charges by the same percentage: a Gilded Life Flask with +20 % restores 48 % over 5 s and holds 48 charges.

## Rarity

Every flask has the rarity of its tier (the color of its name). A flask always follows its definition, also flasks from older worlds, loot tables and `/give`. With RarityCore, the tiers show as RarityCore's Common to Epic.

## Unknown flasks

If a pack removes a definition, flasks with it stay in the world, but show "Unknown Flask" in red, cannot be drunk and get no charges.
