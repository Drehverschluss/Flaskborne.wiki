# API

For HUD mods that want to draw the flask slots themselves. The full guide is [docs/API.md](https://github.com/Drehverschluss/Flaskborne/blob/main/docs/API.md) in the repository.

- Package `com.drehverschluss.flaskborne.api`, plain Java and vanilla types, marked `@ApiStatus.Experimental` (it may still change).
- `FlaskborneApi.setExternalFlaskDisplay(modId)` switches Flaskborne's own HUD element off while your mod shows the flasks; `null` gives it back.
- `getSlotCount(player)` and `getSlot(player, slot)` give a `FlaskView` per slot with everything already calculated: charges, max charges, charges per sip, drinkable, running effect with remaining share, amount of a sip (quality included).
- `getKeyLabel(slot)` and `getShortKeyLabel(slot)` give the real key ("CTRL + 1", "C1").
- `addFeedbackListener(...)` tells you about every key press: drunk, empty slot, not enough charges, unknown flask.
- Status effects `flaskborne:life_recovery` and `flaskborne:mana_recovery` run while a sip over time runs; respect `isVisibleInGui` if your HUD draws effects.

Use it only with Flaskborne 0.1.0 or newer, keep all Flaskborne types in one class that is loaded only when Flaskborne is there, and give the display back when your HUD is off. Hudscope will use this API to draw the flasks in its belt (*planned*).
