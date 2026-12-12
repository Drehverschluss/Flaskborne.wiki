# Where flasks come from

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

## Bosses (tiers 2 to 4)

When a **player** kills a boss, it drops a flask with a chance; looting does not matter. Which flask of the tier is random (life and mana, Flask and Vial equally likely; without RunelessRPG only life).

| Boss (default) | Tier | Chance |
|---|---|---|
| Elder Guardian | 2 | 25 % |
| Wither, Ender Dragon | 3 | 30 % |
| Warden | 4 | 35 % |

Modpacks put their own bosses into these tiers with the entity tags `flaskborne:drops/tier_2` to `tier_4` ([For pack makers](For-Pack-Makers)).

## Chests

Flasks and Flask Shards also lie in chests, **also in chests of structure mods**, without anything to do for a pack. Every chest gets exactly one roll from Flaskborne:

| Chests | Flask | Shards |
|---|---|---|
| Dungeon, mineshaft, desert and jungle temple, shipwreck treasure, buried treasure, pillager outpost | 8 %, tier 2 | 8 %, 1 to 2 |
| Stronghold, nether fortress, bastion (not the treasure room), woodland mansion, ancient city, trial chamber vault | 6 %, tier 3 | 15 %, 1 to 3 |
| End city, bastion treasure room, ominous vault | 5 %, tier 4 | 15 %, 1 to 3 |
| Any other chest in the Overworld | 4 %, tier 2 or 3 (3 : 1) | 8 %, 1 to 2 |
| Any other chest in the Nether | 5 %, tier 3 or 4 (7 : 3) | 15 %, 1 to 3 |
| Any other chest in the End | 5 %, tier 4 | 15 %, 1 to 3 |
| Any chest in other dimensions | 5 %, tier 3 or 4 (6 : 4) | 12 %, 1 to 3 |

Never in village chests, the spawn bonus chest, decorated pots or dispensers. With Lootr, every player rolls on their own the first time they open a chest.

![A desert pyramid chest with a Silvered Mana Vial and a Flask Shard](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/chest-loot.png)

JEI sums it up on the info page of every flask:

![JEI info page of a flask](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/jei-info.png)

Mods that cut chest loot afterwards (for example Loot Integrations) make flasks and shards rarer in those chests. Packs change all of this with chest rules ([For pack makers](For-Pack-Makers)).
