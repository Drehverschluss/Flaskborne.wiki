# API

For HUD mods that want to draw the flask slots themselves. The full guide is [docs/API.md](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/API.md) in the repository.

- Package `com.drehverschluss.flaskborne.api`, plain Java and vanilla types, marked `@ApiStatus.Experimental` (it may still change).
- `FlaskborneApi.setExternalFlaskDisplay(modId)` switches Flaskborne's own HUD element off while your mod shows the flasks; `null` gives it back.
- `getSlotCount(player)` and `getSlot(player, slot)` give a `FlaskView` per slot with everything already calculated: charges, max charges, charges per sip, drinkable, running effect with remaining share, amount of a sip (quality and affixes included). *New in 0.2.0:* duration and instant share, the prefix and suffix (`FlaskAffixView`: id, value, tooltip text, color, active) and the effect window of a suffix (`windowRemainingTicks`, `windowTotalTicks`), with helpers for the later end of recovery and window (`timerRemainingShare()`), which Flaskborne's own HUD shows.
- `getKeyLabel(slot)` and `getShortKeyLabel(slot)` give the real key ("CTRL + 1", "C1").
- `addFeedbackListener(...)` tells you about every key press: drunk, empty slot, not enough charges, unknown flask.
- Status effects `flaskborne:life_recovery` and `flaskborne:mana_recovery` run while a sip over time runs; respect `isVisibleInGui` if your HUD draws effects.
- *New in 0.2.0, server:* `FlaskborneApi.grantCharges(player, amount, capped)` gives charges to a player's equipped flasks by the rules of a kill, for quests, shrines or mobs of your own; it returns the charges the flasks really got. KubeJS can call it directly (example in docs/API.md).

Use it only with Flaskborne 0.1.0 or newer (0.2.0 for the affix and window fields and `grantCharges`), keep all Flaskborne types in one class that is loaded only when Flaskborne is there, and give the display back when your HUD is off. Hudscope will use this API to draw the flasks in its belt (*planned*).
