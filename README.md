# 🐝 BSS Utils

**Bee Swarm Simulator companion for Windows x64** · English & Русский

See your buff stacks, star timers and collection rates while you follow tokens around the field. Keep some indicators near your cursor and pin others to the edges of the screen.

**[Download BSS Utils 1.9 for Windows](https://github.com/kondrackijmark-alt/BSS-Utils/releases/download/v1.9/BSS-Utils-1.9.exe)** · [Release notes](https://github.com/kondrackijmark-alt/BSS-Utils/releases/latest) · [All trackers](TRACKERS.md) · [Default keys](#default-keys)

![Choose a buff from the Bee abilities category](overlay.png)

## Build your overlay

1. Run **BSS-Utils-1.9.exe** and open Bee Swarm Simulator in Roblox Player. No installer is required.
2. In **Overlay**, click **Categories**. Expand a group, then click the gear beside a buff. Choose **Add to HUD** or pick one of the eight direction arrows directly.
3. Set the anchor, size and background for that tracker. Choose whether to show stacks and a timer where available. **Preview** shows your layout for five seconds.
4. Find everything you selected in **On my HUD**. Use **Remove** to take an indicator off the overlay. **Original trackers** keeps all twelve earlier indicators together.
5. Return to the game with the buff bar visible. Switch languages in **Settings**.

> **Updating from 1.6–1.8?** Choose **Settings → Exit BSS Utils** in the previous version first. Closing its window sends it to the system tray. The new trackers start disabled so your existing layout stays in place.

<details>
<summary>See the enabled list and per-buff controls</summary>

![The On my HUD list](my-hud.png)

![Blue Boost position, size, background, stacks and timer](tracker-settings.png)

</details>

## What to watch

| During a boost | Trackers |
| --- | --- |
| Short buffs and combos | Focus, Melody, Rage, Blue Boost, Bomb Combo, Gummyball Combo |
| Timed items | Stinger, Oil, Enzymes, Glue, extracts and Super Smoothie |
| Nectar and field bonuses | Five nectar types, Field Winds, Cloud Boost and Market Boost |
| Long boosts and events | Balloon Blessing, Wealth Clock, Sticker Stack and Mondo Chick Blessing |
| Collection rates | Pollen and honey per second, with separate precision settings from 2 to 6 digits |

The [full catalog](TRACKERS.md) includes 109 effect trackers and two collection rates. Tracking runs locally against the visible game HUD. The app uses the icon to identify an effect and the fill boundary to estimate time remaining. A dash means the boundary is unreadable. Some effects only show an icon or stack count because their duration varies.

**Try this layout** — Put your star timer above the cursor, Precision to the left, and honey per second below. Hide the rest for a clearer view of tokens.

## Default keys

| Key | Action |
| --- | --- |
| **Z** / **X** | Rotate left / right |
| **C** | Toggle auto stingers |
| **F6** | Toggle the auto clicker |
| **F8** | Pause or resume keybinds |
| **Ctrl + Alt + F12** | Stop automation and keybinds |

Change shortcuts or add custom mappings in **Keybinds**. In **Automation**, choose a stinger slot from **1–7** and either one or three uses every **29.5 seconds**. The three-use burst spaces presses **1.2 seconds** apart. The schedule runs independently of visual detection. Hold the left mouse button to pause the auto clicker.

## Laptop power controls

Use **Quiet** for a lower CPU power target during long sessions, **Balanced** for the Windows balanced plan, or **Maximum** to favor performance. You can also set a CPU limit and toggle turbo boost manually.

Power changes apply across Windows and persist after you exit. **Restore** returns to saved settings when available. Hardware support varies. Your laptop controls its own fans and temperature.

## Troubleshooting

- **Missing or incorrect buffs?** Keep the HUD unobstructed and open the gear next to that effect. Choose **Calibrate**, select its tile in the game capture and click **Save sample**. The sample stays on your PC.
- **Windows rejected a power setting?** Open **Power → Diagnostics → Copy report** immediately after the error. Review the report before sharing it in a [bug report](https://github.com/kondrackijmark-alt/BSS-Utils/issues).
- **Can’t find the window?** Double-click the BSS Utils icon in the Windows system tray.

## References

Effect names, timing references and icon samples come from the [Bee Swarm Simulator Wiki contributors](https://bee-swarm-simulator.fandom.com/wiki/Buffs_%26_Debuffs), including the [Nectar](https://bee-swarm-simulator.fandom.com/wiki/Nectar) and [Jelly Beans](https://bee-swarm-simulator.fandom.com/wiki/Jelly_Beans) pages. Reference images are cropped or simplified for small tiles and detection. Bee Swarm Simulator artwork belongs to its respective owners.

---

Independent community utility. BSS Utils is unaffiliated with Roblox or the creators of Bee Swarm Simulator. Check the game and platform rules before using automation.
