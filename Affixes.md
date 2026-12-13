# Affixes

*New in 0.2.0.* A flask can carry **one prefix and one suffix**. **Prefixes** change the recovery and the charges of the flask; **suffixes** work for a short **effect window** after each sip. You put them on with **Flask Templates** in the smithing table.

![A Flask Template, a flask and a Tempered Bead in the smithing table, the result, then the tooltip with Ctrl](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/affix-smithing.gif)

## The affixes

"X" is the rolled value from the range; the weight decides how often an affix is drawn when a template drops (a weight of 100 is five times as likely as 20). Desperate is the rarest affix.

| Affix | Slot | What it does | Range | Weight | Only for |
|---|---|---|---|---|---|
| **Bulging** (`bulging`) | Prefix | +X maximum charges | 10-20 | 100 | all flasks |
| **Desperate** (`desperate`) | Prefix | Instant recovery below 35% life, but 15% less amount | - | 20 (rarest) | over-time flasks, life flasks |
| **Generous** (`generous`) | Prefix | +X% amount recovered | 10-20 | 100 | all flasks |
| **Quickened** (`quickened`) | Prefix | +X% recovery rate | 25-50 | 100 | over-time flasks |
| **Ravenous** (`ravenous`) | Prefix | +X% charges gained | 20-40 | 100 | all flasks |
| **Sparkling** (`sparkling`) | Prefix | X% of the recovery is instant, 20% less amount | 30-50 | 80 | over-time flasks |
| **Thrifty** (`thrifty`) | Prefix | X% fewer charges per use | 10-25 | 100 | all flasks |
| **Welling** (`welling`) | Prefix | +X charges per minute while equipped | 10-20 | 60 | all flasks |
| **of the Anvil** (`anvil`) | Suffix | +X% knockback resistance during the effect | 30-60 | 80 | all flasks |
| **of Bloom** (`bloom`) | Suffix | Removes Wither, immune during the effect | - | 100 | all flasks |
| **of the Bulwark** (`bulwark`) | Suffix | +X% armor during the effect | 15-30 | 80 | all flasks |
| **of Clean Blood** (`clean_blood`) | Suffix | Removes Poison, immune during the effect | - | 100 | all flasks |
| **of Clear Sight** (`clear_sight`) | Suffix | Removes Blindness, Darkness and Nausea, immune during the effect | - | 100 | all flasks |
| **of Rain** (`rain`) | Suffix | Puts out fire, can't burn during the effect | - | 100 | all flasks |
| **of Stone Skin** (`stone_skin`) | Suffix | X% less damage taken during the effect | 6-12 | 60 | all flasks |
| **of Unbinding** (`unbinding`) | Suffix | Removes Slowness, Weakness and Mining Fatigue, immune during the effect | - | 100 | all flasks |
| **of the Wind** (`wind`) | Suffix | +X% movement speed during the effect | 10-20 | 80 | all flasks |

- **Over-time flasks only** (Quickened, Sparkling, Desperate): a Vial already restores at once, so these prefixes would do nothing there.
- **Generous and quality add up:** amount x (1 + (quality + Generous) / 100).
- **Bulging** comes before quality: (charges + Bulging) x (1 + quality / 100).
- **Thrifty** never goes below 1 charge per sip (10 becomes 9 at 10 %, 8 at 25 %).
- **Ravenous** works on charges from kills and boss hits of this flask, not on charges from commands or the API.
- **Welling** only charges a flask in a flask slot, and nothing when it is full.
- **Desperate** looks at your life at the moment of the sip: below 35 % of your max life the whole sip comes at once, with 15 % less amount.
- Pack makers can change all of these numbers, switch affixes off and add their own (see [For pack makers](For-Pack-Makers)).

## Flask Templates

![A prefix and a suffix template with their rolled values and ranges](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/affix-templates.png)

- A template carries one affix. The **prefix templates** show a flask, the **suffix templates** a drop, so you can tell them apart without color.
- The **value is rolled when the template is found** and stands on it with its range, for example "+17% amount recovered (10-20)". Better places give better rolls (see [Where flasks come from](Where-Flasks-Come-From)).
- You can't craft, copy or reroll templates. Templates don't stack (each one has its own roll) and are uncommon (yellow name).
- A template without a roll (creative menu, `/give`, a quest reward) rolls as soon as it is in your inventory; one without an affix first draws one by weight. On the mouse cursor or on the ground it shows "Not rolled yet" with the range, and the smithing table does not take it.
- A template that only fits some flasks says so: "Only for over-time flasks", "Only for life flasks".

![Tooltips of templates: a prefix, a suffix with a value, a cleansing suffix and one that is not rolled yet](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/affix-template-tooltips.png)

## Smithing

Smithing table: **template + flask + Tempered Bead**.

- The flask gets the template's affix with the template's roll. The template and the bead are used up.
- A **prefix replaces the flask's prefix**, a **suffix its suffix**. The other affix, the quality and the charges stay. If the new affix lowers the highest number of charges (Bulging replaced), the charges are cut to the new maximum; they are never filled up.
- If the template does not fit the flask, or the flask already has exactly that affix with that roll, there is no result and the smithing table shows vanilla's red arrow.
- Quality and affixes don't get in each other's way: quality uses the smithing table with an **empty** template slot.

| The result | The empty slots with a template in it |
|---|---|
| ![Smithing table with a prefix template, a flask with a suffix and a Tempered Bead, the result with its tooltip](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/affix-smithing.png) | ![Flask outline in the base slot, bead outline in the addition slot](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/affix-smithing-slots.png) |

## The effect window

A suffix only works while its **effect window** is open:

- **Length:** as long as the part over time of the sip, so 5 seconds for a Flask (shorter with Quickened). An **instant sip** (a Vial, or a sip that Desperate made instant) opens the window for 5 seconds (`affixes.instantWindowTicks` in the [[Configuration]]).
- **The same suffix twice:** another sip with the same suffix, also from the other slot, extends the window and keeps the higher value; the values never add up.
- **Different suffixes** run side by side.
- **Cleansing suffixes** (Clean Blood, Bloom, Unbinding, Clear Sight) remove their effects at the moment of the sip and keep them away during the window, no matter where they come from (potions, mobs, spells of other mods). Other effects arrive as usual.
- **Rain** puts out fire and you can't burn during the window; standing in fire or lava still hurts.
- **Stone Skin** lowers the damage you take after armor.
- **Wind, Bulwark, Anvil** raise an attribute only during the window. The bonus is never saved; after the window, a death or a relog nothing is left. Gearscope and similar mods show it while it runs, like the bonus of a potion.
- The window ends when you die.

The HUD shows the window: the remaining time bar of a slot shows the later end of the recovery and the window, so a Vial with a suffix shows a bar too.

![HUD: a vial with a suffix shows the effect window as a bar](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/hud-window.png)

## Names, tooltips and colors

- The **name** of a flask shows its affixes: "Generous Gilded Life Flask of Stone Skin". You can switch that off in the settings (`tooltip.affixesInName`); a name given in an anvil always stays.
- The **tooltip** shows what each affix does, in its color. **Hold Ctrl** to see the slot, the name and the range of each affix ("Prefix: Generous (10-20)").
- All **prefixes are gold**, all **suffixes turquoise**, in tooltips and on the template icons. Change both colors in the settings (`tooltip.prefixColor`, `tooltip.suffixColor`); an affix of a data pack can bring its own color.

![Tooltip of a flask with a prefix and a suffix, normal and with Ctrl](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/affix-tooltips.png)

![The template icons in the default colors and in other colors](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/affix-colors.png)

## Where templates come from

From structure chests (every chest has a small chance, better places roll higher), from bosses, and with Apotheosis, Brutal Bosses or Renegades from their invaders, elites, bosses and renegades. All numbers are on [Where flasks come from](Where-Flasks-Come-From).

![A jungle pyramid chest with a Flask Template](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/chest-template.png)

## Breaking down

A template you don't need breaks down into **2 Flask Shards** alone in the crafting grid, rolled or not. A flask with affixes breaks down into the same shards as one without (see [[Recycling]]).

## JEI

JEI lists every template as its own entry, shows a smithing example for every affix, breaking down a template and an info page.

![JEI: all templates, a smithing example per slot, breaking down a template](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/jei-affixes.png)

![JEI info page of a template](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/jei-template-info.png)

## Commands

For admins (permission level 2):

- `/flaskborne template <affix> [roll] [players]`: gives a Flask Template, for example `/flaskborne template flaskborne:wind 0.8`. Without a roll the template rolls in the inventory.
- `/flaskborne affix set <prefix|suffix> <affix> [roll]`: puts an affix on the flask in your main hand (random roll without one); the charges stay.
- `/flaskborne affix clear [prefix|suffix]`: removes the affixes of the flask in your main hand.

The roll goes from 0 (lowest value of the range) to 1 (highest).
