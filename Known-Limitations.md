# Known limitations

- **NeoForge 1.21.1 only** for now, and **Curios is required**.
- **Ctrl is also the sprint key.** With *Sprint: Toggle* every sip switches sprinting on or off. The controls screen shows the flask keys in red because the keys are used twice; in game they work. Rebinding to Alt+1 to Alt+5 avoids both.
- **Flask definitions and affix files** are world data: changes take effect when the world is loaded again, not with `/reload`.
- **Number of slots:** a pack has to change both slot files (Curios and Accessories); there are keys for slots 1 to 5.
- **Chest loot cut afterwards:** mods like Loot Integrations remove random stacks from chests after the loot is rolled, so flasks and shards are rarer there.
- **RarityCore 1211.14.9** drops item data rules from data packs. Flaskborne sets the tier itself; a pack's own rules belong in `config/raritycore/`. Without Apotheosis or Iron's Spells RarityCore caches the tier per item, then copy Flaskborne's rules into `config/raritycore/item_data_matches/` (see [docs/DATAPACKS.md](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md)).
- **Red arrow without a reason:** if a template does not fit a flask, the smithing table only shows vanilla's red arrow ("Item can't be upgraded this way"); the template's tooltip says which flasks it fits ("Only for over-time flasks").
- **Bead outline:** if a pack changes the material of the affix recipe, the empty addition slot still shows the bead outline; the hint text names the new material.
- **Templates on the cursor or on the ground** have no roll yet ("Not rolled yet"); they roll as soon as they are in a player's inventory, and the smithing table does not take them before.
- **JEI info pages** of flasks and templates are longer than JEI's box; scroll them.
- **Bosses that blow up their drops:** a boss that destroys the items around it when it dies (the Gauntlet of Bosses of Mass Destruction) also destroys a dropped flask or template. Packs give such bosses a chest rule instead (see [docs/DATAPACKS.md](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/DATAPACKS.md#bosses-that-place-a-chest)).
- **Small window with five slots:** with the smallest window and five flask slots, the HUD element can touch the offhand slot; move it with the layout editor.
- **An item on the ground** created by another mod with an old rarity keeps that color until it is picked up.

## Planned for later versions

I want to keep working on Flaskborne. These are the next ideas, in no fixed order and without dates:

- **Hudscope:** the flask slots, with their charges and the effect window, drawn right inside [Hudscope](https://www.curseforge.com/minecraft/mc-mods/hudscope)'s HUD through the [[API]].
- **A status effect for the effect window:** maybe a display effect while a suffix works, so HUD mods and the inventory show it too. I want to play with the affixes first before I decide.
- **Balance:** the ranges, weights and chances of the affixes after more playtesting.
- **Utility flasks or charms:** flasks with other effects than life and mana, and charms that trigger on their own without a key.
- **Unique flasks:** maybe a few flasks with their own special effect.
- **Own sounds** for drinking and for an empty flask.
- **Other loaders:** maybe Forge, or Fabric if people ask for it.

Done in 0.2.0: affixes on flasks, and the bosses of Apotheosis and Brutal Bosses as a source of charges, flasks and templates.

Ideas and wishes are welcome in the [issues](https://github.com/Drehverschluss/Flaskborne/issues).
