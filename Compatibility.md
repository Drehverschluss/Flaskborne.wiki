# Compatibility

Flaskborne needs **NeoForge 21.1.265+** for Minecraft 1.21.1 and **Curios API 9.5.1+**, on the server and on every client. Everything else is optional; an optional mod that is missing never stops the game.

| Mod | Version | What happens |
|---|---|---|
| **Curios API** | 9.5.1+ (required; also tested with 9.6.1) | The slot type `flask` with 2 places and its own icon. Flasks are kept in the slot on death (configurable). |
| **Accessories** + **Accessories Compatibility Layer** | tested with 1.1.0-beta.54 and 0.1.13 | The Curios slots show up in the Accessories screen, in their own group "Flasks" (with the empty flask icon). Gearscope shows them as their own tab. |
| **RunelessRPG** | 0.5.0+ | Mana flasks and their recipes. Mana flasks pay back mana debt first and never cause mana sickness. Without it there are no mana flasks. |
| **JEI** | 19.76.1.484+ | Every flask definition is its own entry; tier 1 recipes, breaking down with examples, beads, the smithing upgrade and an info page. |
| **Lootr** | tested with 1.21.1-1.11.38.127 | Every player rolls Flaskborne's loot on their own the first time they open a Lootr chest; nothing is rolled twice. |
| **Statscope** | tested with 0.1.2 and 0.1.4 | Flasks get Statscope's item card: tier, slot, effect, charges, quality, the affix lines and the drink key. Ctrl shows Statscope's breakdown and Flaskborne's affix details together. |
| **RarityCore** | 1211.14.9+ | Tiers 1 to 4 show as Common to Epic. A pack's own RarityCore rules win. |
| **Spell Engine** | tested with 1.10.9 | Kills by summons count for their owner. Ctrl+number does not cast spells. |
| **Hudscope** | tested with 0.1.2 | Shows Life Recovery and Mana Recovery with its effects; Flaskborne's slots sit left of its belt. Drawing the flasks inside Hudscope through the [[API]] is *planned*. |
| **Apotheosis** | tested with 8.9.0 | *New in 0.2.0.* Invaders count as bosses (30 charges per kill, 2 per hit), elites as minibosses (15), and both drop flasks and templates (rule file `flaskborne:apotheosis`). Flaskborne's affixes are not Apotheosis affixes and never go on gear. |
| **Brutal Bosses** | tested with 8.7 | *New in 0.2.0.* Every Brutal Boss counts as a boss and drops flasks and templates (rule file `flaskborne:brutalbosses`). |
| **Renegades** | tested with 0.1.0 | *New in 0.2.0.* The ten renegade classes drop flasks and templates (rule file `flaskborne:renegades`). |
| **Gearscope** | tested with 0.5.1 | Shows the flask slots as their own tab (through Accessories) and counts the attribute bonuses of Wind, Bulwark and Anvil while their effect window runs, like those of a potion. |
| **Loot Integrations** | | Cuts chests down to a number of stacks after the loot is rolled, so flasks, shards and templates are rarer there. Boss drops are rolled once per death, also when Loot Integrations rolls more tables for a boss. |

![Accessories screen with the group "Flasks"](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/accessories.png)

In my modpack, with Hudscope, Statscope and Gearscope:

![Flaskborne next to Hudscope](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/pack-hudscope.png)

![Statscope tooltip of a flask with a prefix and a suffix, normal and with Ctrl](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/pack-statscope-affixes.png)

![Gearscope before the sip and during the window of the Bulwark](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/pack-gearscope-window.png)

![Statscope tooltip of a flask](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/pack-statscope.png)

## Healing mods

Life flasks heal through the normal healing of the game, so healing bonuses and anti-heal effects of other mods apply (for example Apothic Attributes' healing received, Spell Engine's healing taken, anti-heal effects of bosses).

## Effects of other mods

The cleansing suffixes (Clean Blood, Bloom, Unbinding, Clear Sight) refuse their effects during the window, whatever applies them: potions, mobs, commands and spells of other mods. Packs add effects of other mods to the effect tags `flaskborne:cleanse/*` (see [For pack makers](For-Pack-Makers)). Stone Skin works on the damage after armor, enchantments and the damage formulas of other mods (Apothic Attributes).

## Servers

Flaskborne runs its logic on the server and sends only what the client needs (slot contents through Curios/Accessories, timings of running sips, one server setting). A client without Flaskborne cannot join a server with it, and the other way round.

## Other loaders

Only NeoForge for now. The project is set up so that a Fabric version (with Accessories or Trinkets instead of Curios) could come later.
