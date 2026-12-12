# FAQ

**My flask does not get charges.**
Only flasks in a flask slot charge, not flasks in the inventory. Kills of villagers, fish or tamed animals give nothing, and normal kills are capped at 10 charges per second. Kills by fake players (deployers, colony workers, mob farms) do not count.

**Pressing Ctrl+1 does nothing.**
Is a flask in slot 1, and does it have enough charges for a sip (it is grey in the HUD if not)? Check the key in *Options → Controls → Flaskborne*. With *Sprint: Toggle*, the same press also switches sprinting.

**Why are the flask keys red in the controls screen?**
Ctrl is also the sprint key and the number keys are also the hotbar keys. The screen marks that as a conflict, but in game Ctrl+1 only drinks and does not select hotbar slot 1.

**Can I drink at full life?**
Yes, and it costs charges. A Flask (over time) can be drunk ahead of a hit.

**Do sips stack?**
Yes. Every sip runs on its own; the limit is the charges.

**Where do I get better flasks?**
From bosses killed by a player and from chests, also in structures of other mods. See [Where flasks come from](Where-Flasks-Come-From).

**What do I do with flasks I do not need?**
Break them down into shards, make Tempered Beads and raise the quality of your best flask. See [[Recycling]].

**There are no mana flasks.**
Mana flasks need RunelessRPG. Without it, only life flasks and life recipes exist.

**I lose my flasks when I die.**
By default they stay in their slots. A server may have set `flasks.keepOnDeath` to `false`; then Curios, Accessories and the game rules decide.

**The HUD element is in the way.**
Move it: *Mods → Flaskborne → Config → Edit layout*. Or switch it off (`hud.enabled`) if another HUD mod shows the flasks.

**Can I have more than two slots?**
Yes, a pack changes both slot files. See [For pack makers](For-Pack-Makers#number-of-slots).

**I changed a flask definition and nothing happened.**
Definitions are loaded with the world. Leave the world and open it again (or restart the server); `/reload` is not enough.

**Does it work on a server?**
Yes. Install it on the server and on every client, together with Curios.

**Is this Path of Exile?**
No. The mechanics are inspired by its flasks, but Flaskborne uses no names, texts or graphics of the game and is not affiliated with Grinding Gear Games.
