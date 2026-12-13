<p align="center">
  <img src="https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/banner.png" alt="Flaskborne - RPG Potions">
</p>

# Flaskborne - RPG Potions

Flaskborne brings action-RPG style life and mana flasks to Minecraft. Your flasks sit in their own slots, every slot has its own key (Ctrl+1, Ctrl+2), and one sip costs a part of the flask's charges. The charges come back as you kill monsters. Minecraft 1.21.1, NeoForge, client and server, Curios required. The flask mechanics are inspired by the flasks in Path of Exile.

**New in 0.2.0: affixes.** Flask Templates from chests and bosses give a flask a prefix and a suffix. See [[Affixes]].

I built it mainly for my modpack [ImmersiveRPG & MineColonies](https://www.curseforge.com/minecraft/modpacks/immersiverpg-minecolonies), but it works in any pack with Curios, and every other integration is optional.

![A sip of a Gilded Life Flask in a fight](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/flaskborne-title.png)

## At a glance

- **Never used up:** flasks have charges and get them back from kills. See [[Flasks]].
- **Two kinds, four tiers:** Flask (over 5 s) and Vial (at once), from Corked to Gilded, for life and (with RunelessRPG) mana.
- **Crafted, dropped, found:** tier 1 is crafted, higher tiers and templates come from bosses, special mobs and chests. See [Where flasks come from](Where-Flasks-Come-From).
- **Affixes:** one prefix (recovery and charges) and one suffix (a short effect window after each sip) per flask, from Flask Templates you find. See [[Affixes]].
- **Recycling:** shards, beads and quality up to +20 % in the smithing table. See [[Recycling]].
- **One key per slot** and a movable HUD element. See [HUD and keys](HUD-and-Keys).
- **Made for modpacks:** definitions, affixes, recipes, loot, charges and slots are data. See [For pack makers](For-Pack-Makers).

## Quick start

1. Install NeoForge 21.1.265 or newer for Minecraft 1.21.1 and Curios API 9.5.1 or newer.
2. Download Flaskborne from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/flaskborne-rpg-potions) and put the jar into the `mods` folder of the **server and every client**.
3. Craft a Corked Life Flask, put it into a flask slot and press Ctrl+1. See [Getting started](Getting-Started).

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Installation, the first flask, the first sip |
| [[Flasks]] | Kinds, tiers, charges, quality, rarity |
| [[Affixes]] | Prefixes and suffixes, Flask Templates, smithing, the effect window, colors |
| [Where flasks come from](Where-Flasks-Come-From) | Crafting, bosses, special mobs, chests (flasks and templates) |
| [[Recycling]] | Shards, beads, the smithing table |
| [HUD and keys](HUD-and-Keys) | Keys, the HUD element, layout editor, status effects |
| [[Configuration]] | All keys of `server.json` and `client.json` |
| [For pack makers](For-Pack-Makers) | Definitions, affixes, recipes, mob drops, chest rules, charges, slots |
| [[API]] | For HUD mods that draw the flasks themselves |
| [[Compatibility]] | Curios, Accessories, RunelessRPG, JEI, Lootr, Statscope, RarityCore, Apotheosis, Brutal Bosses and more |
| [Known limitations](Known-Limitations) | What Flaskborne cannot do (yet), and what is planned |
| [[FAQ]] | Common questions |
| [[Credits]] | Mods, art, inspiration, license |
