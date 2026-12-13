# Where flasks come from

Flasks of tier 1 are crafted; higher tiers and all **Flask Templates** (see [[Affixes]]) are found. A template's value is rolled when it drops or when the chest is rolled; the roll range below goes from 0 (lowest value of the affix) to 1 (highest), so better places give better templates.

## Crafting (tier 1)

Shapeless, only vanilla items from the Overworld:

| Result | Ingredients |
|---|---|
| Corked Life Flask | glass bottle + glistering melon slice + redstone |
| Corked Life Vial | glass bottle + glistering melon slice + sugar |
| Corked Mana Flask | glass bottle + lapis lazuli + redstone (only with RunelessRPG) |
| Corked Mana Vial | glass bottle + lapis lazuli + sugar (only with RunelessRPG) |

Redstone stands for "longer" like in brewing, sugar for "faster". The recipes show up in the recipe book as soon as you have a glass bottle. Higher tiers cannot be crafted and a flask cannot be upgraded to the next tier.

![Tier 1 recipe in JEI](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/jei-recipes.png)

## Bosses and special mobs

When a **player** kills one of these mobs (also with arrows, spells, tamed animals and summons), it can drop a flask and a template, rolled **once per death**; looting does not matter. Which flask of the tier is random (life and mana, Flask and Vial equally likely; without RunelessRPG only life), and so is the affix of a template (by weight).

| Mob (default) | Flask | Flask Template (roll) |
|---|---|---|
| Elder Guardian | 25 %, tier 2 | 30 % (0 to 1) |
| Wither, Ender Dragon | 30 %, tier 3 | 40 % (0.25 to 1) |
| Warden | 35 %, tier 4 | 50 % (0.5 to 1) |
| Apotheosis invader (only with Apotheosis) | 25 %, tier 3 | 25 % (0.25 to 1) |
| Apotheosis elite | 10 %, tier 2 | 4 % (0 to 1) |
| Brutal Boss (only with Brutal Bosses) | 15 %, tier 3 | 25 % (0.25 to 1) |
| Renegade, all ten classes (only with Renegades) | 10 %, tier 2 | 3 % (0 to 1) |

Modpacks put their own bosses into the first three rows with the entity tags `flaskborne:drops/tier_2` to `tier_4`, and add rules for any other mob ([For pack makers](For-Pack-Makers)).

## Chests

Flasks, Flask Shards and Flask Templates also lie in chests, **also in chests of structure mods**, without anything to do for a pack. Every chest gets exactly one roll from Flaskborne:

| Chests | Flask | Shards | Template (roll) |
|---|---|---|---|
| Dungeon, mineshaft, desert and jungle temple, shipwreck treasure, buried treasure, pillager outpost | 8 %, tier 2 | 8 %, 1 to 2 | 6 % (0 to 1) |
| Stronghold, nether fortress, bastion (not the treasure room), woodland mansion, ancient city, trial chamber vault | 6 %, tier 3 | 15 %, 1 to 3 | 10 % (0.25 to 1) |
| End city, bastion treasure room, ominous vault | 5 %, tier 4 | 15 %, 1 to 3 | 12 % (0.5 to 1) |
| Any other chest in the Overworld | 4 %, tier 2 or 3 (3 : 1) | 8 %, 1 to 2 | 3 % (0 to 1) |
| Any other chest in the Nether | 5 %, tier 3 or 4 (7 : 3) | 15 %, 1 to 3 | 4 % (0.25 to 1) |
| Any other chest in the End | 5 %, tier 4 | 15 %, 1 to 3 | 5 % (0.5 to 1) |
| Any chest in other dimensions | 5 %, tier 3 or 4 (6 : 4) | 12 %, 1 to 3 | 4 % (0.25 to 1) |

Never in village chests, the spawn bonus chest, decorated pots or dispensers. With Lootr, every player rolls on their own the first time they open a chest.

| A template in a jungle pyramid | A flask and a shard in a desert pyramid |
|---|---|
| ![A jungle pyramid chest with a Flask Template](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/chest-template.png) | ![A desert pyramid chest with a Silvered Mana Vial and a Flask Shard](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/chest-loot.png) |

JEI sums it up on the info page of every flask and every template:

![JEI info page of a flask](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/jei-info.png)

Mods that cut chest loot afterwards (for example Loot Integrations) make flasks, shards and templates rarer in those chests. Packs change all of this with chest rules ([For pack makers](For-Pack-Makers)).
