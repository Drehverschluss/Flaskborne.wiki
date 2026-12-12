# Known limitations

- **NeoForge 1.21.1 only** for now, and **Curios is required**.
- **Ctrl is also the sprint key.** With *Sprint: Toggle* every sip switches sprinting on or off. The controls screen shows the flask keys in red because the keys are used twice; in game they work. Rebinding to Alt+1 to Alt+5 avoids both.
- **Flask definitions** are world data: changes take effect when the world is loaded again, not with `/reload`.
- **Number of slots:** a pack has to change both slot files (Curios and Accessories); there are keys for slots 1 to 5.
- **Chest loot cut afterwards:** mods like Loot Integrations remove random stacks from chests after the loot is rolled, so flasks and shards are rarer there.
- **RarityCore 1211.14.9** drops item data rules from data packs. Flaskborne sets the tier itself; a pack's own rules belong in `config/raritycore/`. Without Apotheosis or Iron's Spells RarityCore caches the tier per item, then copy Flaskborne's rules into `config/raritycore/item_data_matches/` (see [docs/DATAPACKS.md](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md)).
- **No affixes** on flasks yet; they are planned for a later version (the template slot of the smithing table is kept free for them).
- **Bosses of Apotheosis and Brutal Bosses** count as normal monsters (they are no entity types of their own).
- **Small window with five slots:** with the smallest window and five flask slots, the HUD element can touch the offhand slot; move it with the layout editor.
- **An item on the ground** created by another mod with an old rarity keeps that color until it is picked up.
