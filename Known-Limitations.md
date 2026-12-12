# Known limitations

- **NeoForge 1.21.1 only** for now, and **Curios is required**.
- **Ctrl is also the sprint key.** With *Sprint: Toggle* every sip switches sprinting on or off. The controls screen shows the flask keys in red because the keys are used twice; in game they work. Rebinding to Alt+1 to Alt+5 avoids both.
- **Flask definitions** are world data: changes take effect when the world is loaded again, not with `/reload`.
- **Number of slots:** a pack has to change both slot files (Curios and Accessories); there are keys for slots 1 to 5.
- **Chest loot cut afterwards:** mods like Loot Integrations remove random stacks from chests after the loot is rolled, so flasks and shards are rarer there.
- **RarityCore 1211.14.9** drops item data rules from data packs. Flaskborne sets the tier itself; a pack's own rules belong in `config/raritycore/`. Without Apotheosis or Iron's Spells RarityCore caches the tier per item, then copy Flaskborne's rules into `config/raritycore/item_data_matches/` (see [docs/DATAPACKS.md](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md)).
- **No affixes** on flasks yet; they are planned (see below), and the template slot of the smithing table is kept free for them.
- **Bosses of Apotheosis and Brutal Bosses** count as normal monsters (they are no entity types of their own); more for them is planned.
- **Small window with five slots:** with the smallest window and five flask slots, the HUD element can touch the offhand slot; move it with the layout editor.
- **An item on the ground** created by another mod with an old rarity keeps that color until it is picked up.

## Planned for later versions

I want to keep working on Flaskborne. These are the next ideas, in no fixed order and without dates:

- **Affixes on flasks:** smithing templates that you find in structures and get from bosses give a flask a prefix and a suffix. Prefixes change the recovery (amount, speed, the instant share, charges), suffixes add an effect while a sip runs, for example removing negative effects. The values are rolled when you find the template.
- **Utility flasks or charms:** flasks with other effects than life and mana, and charms that trigger on their own without a key.
- **Unique flasks:** maybe a few flasks with their own special effect.
- **Hudscope:** the flask slots drawn right inside [Hudscope](https://www.curseforge.com/minecraft/mc-mods/hudscope)'s HUD.
- **More bosses:** bosses of Apotheosis and Brutal Bosses as a source of charges and flask drops.
- **Own sounds** for drinking and for an empty flask.
- **Other loaders:** maybe Forge or Fabric later.

Ideas and wishes are welcome in the [issues](https://github.com/Drehverschluss/Flaskborne/issues).
