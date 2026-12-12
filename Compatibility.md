# Compatibility

Flaskborne needs **NeoForge 21.1.265+** for Minecraft 1.21.1 and **Curios API 9.5.1+**, on the server and on every client. Everything else is optional; an optional mod that is missing never stops the game.

| Mod | Version | What happens |
|---|---|---|
| **Curios API** | 9.5.1+ (required; also tested with 9.6.1) | The slot type `flask` with 2 places and its own icon. Flasks are kept in the slot on death (configurable). |
| **Accessories** + **Accessories Compatibility Layer** | tested with 1.1.0-beta.54 and 0.1.13 | The Curios slots show up in the Accessories screen, in their own group "Flasks" (with the empty flask icon). Gearscope shows them as their own tab. |
| **RunelessRPG** | 0.5.0+ | Mana flasks and their recipes. Mana flasks pay back mana debt first and never cause mana sickness. Without it there are no mana flasks. |
| **JEI** | 19.76.1.484+ | Every flask definition is its own entry; tier 1 recipes, breaking down with examples, beads, the smithing upgrade and an info page. |
| **Lootr** | tested with 1.21.1-1.11.38.127 | Every player rolls Flaskborne's loot on their own the first time they open a Lootr chest; nothing is rolled twice. |
| **Statscope** | tested with 0.1.2 | Flasks get Statscope's item card: tier, slot, effect, charges, quality and the drink key. |
| **RarityCore** | 1211.14.9+ | Tiers 1 to 4 show as Common to Epic. A pack's own RarityCore rules win. |
| **Spell Engine** | tested with 1.10.9 | Kills by summons count for their owner. Ctrl+number does not cast spells. |
| **Hudscope** | tested with 0.1.2 | Shows Life Recovery and Mana Recovery with its effects; Flaskborne's slots sit left of its belt. |
| **Loot Integrations** | | Cuts chests down to a number of stacks after the loot is rolled, so flasks and shards are rarer there. |

![Accessories screen with the group "Flasks"](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/accessories.png)

In my modpack, with Hudscope and Statscope:

![Flaskborne next to Hudscope](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/pack-hudscope.png)

![Statscope tooltip of a flask](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/pack-statscope.png)

## Healing mods

Life flasks heal through the normal healing of the game, so healing bonuses and anti-heal effects of other mods apply (for example Apothic Attributes' healing received, Spell Engine's healing taken, anti-heal effects of bosses).

## Servers

Flaskborne runs its logic on the server and sends only what the client needs (slot contents through Curios/Accessories, timings of running sips, one server setting). A client without Flaskborne cannot join a server with it, and the other way round.

## Other loaders

Only NeoForge for now. The project is set up so that a Fabric version (with Accessories or Trinkets instead of Curios) could come later.
