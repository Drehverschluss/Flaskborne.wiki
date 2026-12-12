# HUD and keys

## Keys

| Key | Drinks from |
|---|---|
| Ctrl+1 | flask slot 1 |
| Ctrl+2 | flask slot 2 |
| Ctrl+3 to Ctrl+5 | slots 3 to 5, if a pack adds them |

- **Rebind** them in *Options → Controls → Flaskborne*, for example to Alt+1 to Alt+5. The HUD and the tooltips show the real key.
- Ctrl+1 does **not** select hotbar slot 1, and no spell of Spell Engine is cast.
- **Ctrl is also the sprint key.** With *Sprint: Toggle* every sip switches sprinting on or off. With *Sprint: Hold* nothing changes.
- The controls screen shows the five keys in **red**, because Ctrl and the number keys are used twice. That is only the display; in game everything works.
- A key on an empty slot, a slot that does not exist, a flask with too few charges or an unknown flask gives a short dull sound (can be switched off).
- Right-click with a flask in your hand puts it into a free flask slot. With Accessories and both slots full, it swaps with slot 1, like armor; to swap slot 2 use the screen.

## The HUD element

Bottom left, below the chat. Every flask slot with its flask, its key above it ("C1" for Ctrl+1, "A1" for Alt+1), the charges and the remaining time of a running sip.

![HUD looks](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/hud-looks.png)

- **Frame:** in the style of Hudscope (default) or a vanilla hotbar cell, which follows resource packs.
- **Charges:** fill level of the flask (default), number of sips left, a bar at the right edge with a mark per sip, or nothing.
- **Remaining time:** a bar at the bottom of the slot (default), the time below the slot, or nothing. With several sips running, the one that ends last counts.
- **Grey:** the flask cannot be drunk (too few charges, blocked by "one flask per effect", unknown flask).
- It can hide itself while no flask is equipped.

## Layout editor and settings

Open them from the mod list: *Mods → Flaskborne → Config*. *Edit layout* lets you drag the element anywhere (it snaps to the edges and the middle, Shift for no snapping, arrow keys move it by 1 pixel). *Settings* has every option of `client.json` ([[Configuration]]); changes show at once.

![Layout editor](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/layout-editor.png)

![Settings](https://raw.githubusercontent.com/Drehverschluss/Flaskborne/main/docs/images/config-screen.png)

The element keeps its place relative to its corner when the window or the GUI scale changes, and it never leaves the screen.

## Status effects

While a sip over time runs, you have the status effect **Life Recovery** or **Mana Recovery** with the remaining time of the sip that ends last. It does nothing itself, milk and totems do not remove it, and it is there so that HUD mods (like Hudscope) and the vanilla HUD show the running flask. A server can switch it off (`display.mobEffect`), a player can hide its icon (`effect.showIcon`).

## Other HUD mods

A HUD mod can take over the flask slots through the [[API]]; then Flaskborne's own element is off, and the layout editor names the mod that draws the flasks.
