# Configuration

Two JSON files in `config/flaskborne/`, each value with a comment in the file. Missing values are added, unknown ones removed. An invalid value (wrong type, out of range) falls back to its default with a warning in the log; a broken file is saved as `.bak` and replaced by the defaults. A modpack can ship both files as its defaults.

What is data (flask definitions, affixes, recipes, loot, tags) is not in the config but in data packs: [For pack makers](For-Pack-Makers).

## server.json

Read at server start (also in single player) and again with `/flaskborne reload` (permission level 2), which lists every change in the chat. On a server only the server's file counts.

| Key | Default | Range | Meaning |
|---|---|---|---|
| `charges.perKill` | `2` | 0 to 10000 | charges every equipped flask gets when its wearer kills a monster |
| `charges.perAnimalKill` | `1` | 0 to 10000 | per animal without an owner; an animal that is also a monster (hoglin) gives `perKill`; 0 = animals give nothing |
| `charges.perMinibossKill` | `15` | 0 to 10000 | per miniboss (entity tag `flaskborne:minibosses`) |
| `charges.perBossKill` | `30` | 0 to 10000 | per boss (entity tag `flaskborne:bosses`; a type in both tags counts as a boss) |
| `charges.perBossHit` | `2` | 0 to 10000 | per hit on a boss that deals damage (after armor and damage caps) |
| `charges.bossHitCooldownTicks` | `40` | 0 to 72000 | boss hits give charges at most once per this many ticks per player, over all bosses together |
| `charges.maxPerSecondFromKills` | `10` | 0 to 10000 | most charges per player and second from monsters and animals; bosses and minibosses are never capped; 0 = no cap |
| `charges.fakePlayers` | `false` | | kills and hits of fake players (deployers, colony workers, mob farms) also give charges |
| `charges.markers` | `true` | | *New in 0.2.0.* Apotheosis invaders and Brutal Bosses count as bosses (`perBossKill`, `perBossHit`), Apotheosis elites as minibosses, only if those mods are installed; `false`: they count like the mob they are. Only for the charges, not for the mob drop rules |
| `flasks.refillOnRespawn` | `true` | | all equipped flasks are full after a respawn (not after leaving the End) |
| `flasks.keepOnDeath` | `true` | | flasks stay in their slots on death; `false`: Curios/Accessories and the game rules decide |
| `flasks.onePerEffect` | `false` | | a player cannot equip two flasks with the same effect; if two are equipped already, only the one in the lower slot works |
| `recovery.stepTicks` | `5` | 1 to 200 | effects over time pay out every this many ticks |
| `recovery.maxEntries` | `32` | 1 to 1024 | most running sips per player; one more pays the rest of the oldest at once |
| `drink.particles` | `6` | 0 to 100 | particles of a sip, in the color of the effect |
| `affixes.instantWindowTicks` | `100` | 1 to 1200 | *New in 0.2.0.* Length of a suffix's effect window after a sip that is instant as a whole (a Vial, or a sip that Desperate made instant), in ticks (20 = 1 s). A sip over time opens the window for the duration of its part over time |
| `display.mobEffect` | `true` | | set the status effects Life Recovery and Mana Recovery while a sip over time runs |

Example: twice the charges per kill and no cap.

```json
{
  "charges": { "perKill": 4, "maxPerSecondFromKills": 0 }
}
```

(The file keeps all other keys; only change the values you want.)

## client.json

Changed with the settings screen and the layout editor (*Mods → Flaskborne → Config*); every change shows at once and is saved when the screen closes.

| Key | Default | Values | Meaning |
|---|---|---|---|
| `hud.enabled` | `true` | | show the flask slots in the HUD |
| `hud.anchor` | `BOTTOM_LEFT` | 9 anchors (corners, edges, center) | point the position is measured from |
| `hud.offsetX` | `2` | -10000 to 10000 | GUI pixels to the right (negative: left) |
| `hud.offsetY` | `0` | -10000 to 10000 | GUI pixels down (negative: up) |
| `hud.frameStyle` | `HUDSCOPE` | `HUDSCOPE`, `VANILLA` | frame of a slot |
| `hud.chargeStyle` | `FILL` | `FILL`, `COUNT`, `BAR`, `NONE` | how the charges are shown |
| `hud.durationStyle` | `BAR` | `BAR`, `TEXT`, `NONE` | how the remaining time is shown |
| `hud.keyHint` | `true` | | key above every slot |
| `hud.hideWithoutFlask` | `false` | | no slots in the HUD while no flask is equipped |
| `effect.showIcon` | `true` | | icon of Life Recovery and Mana Recovery in the HUD and the inventory |
| `sound.emptySlot` | `true` | | dull sound for an empty slot, too few charges or an unknown flask |
| `tooltip.affixesInName` | `true` | | *New in 0.2.0.* The name of a flask shows its affixes ("Generous Gilded Life Flask of Clean Blood"); `false`: only the flask's own name, the affixes stay in the tooltip. A name from an anvil always stays |
| `tooltip.prefixColor` | `#E8B04A` | `#RRGGBB` | *New in 0.2.0.* Color of all prefixes: their tooltip lines, the "Prefix" line and the icon of prefix templates |
| `tooltip.suffixColor` | `#48D1C4` | `#RRGGBB` | *New in 0.2.0.* Color of all suffixes. An affix file of a data pack can set a color of its own, which then wins |

The two colors can be typed in the settings screen, with a color preview next to the field:

![Settings screen, top and bottom](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/config-screen.png)

![The template icons in the default colors and in other colors](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/affix-colors.png)
