# 🐝 BSS Utils 2.3.0

**A customizable Bee Swarm Simulator overlay for Windows x64** · English & Русский

Keep your eyes on the field. Put a Gummy Star timer beside your cursor, pin honey per second to the edge of your screen, and see how close your next passive ability is to activating.

**[Download BSS Utils 2.3.0 for Windows](https://github.com/kondrackijmark-alt/BSS-Utils/releases/download/v2.3.0/BSS-Utils-2.3.0.exe)** · [Release notes](https://github.com/kondrackijmark-alt/BSS-Utils/releases/tag/v2.3.0) · [163 trackers](TRACKERS.md) · [Default keys](#default-keys)

![Overlay with twelve selected trackers and individual field boosts](overlay.png)

## Set up your first overlay

1. If an older version is running, choose **Settings → Exit BSS Utils**. Closing the window sends it to the tray.
2. Run **BSS-Utils-2.3.0.exe** and open Bee Swarm Simulator in Roblox Player. No installer is required. Change the language in **Settings**.
3. In **Overlay**, press **Ctrl + F** and type a field name in English or Russian. Pick its boost, its winds, or both. Each of the 18 fields has separate trackers.
4. Click the gear to choose a position around your cursor or on the screen. Adjust size, background, stacks and timers individually. Use **Preview** to check the layout for five seconds.

**On my HUD** lists your selections. You can set the precision of pollen and honey per second independently from 2 to 6 significant digits.

## Type without triggering keybinds

**Keybinds → Pause while typing** is on by default. Press **/** for chat or click a recognized input field. The search detector looks for a magnifying glass and the edges of the box near your click. You can move the inventory without teaching the utility a screen position.

While typing, your shortcuts, clicker, automated items and Retro controls pause. **Enter**, **Esc** or a click outside the field resumes them. If a custom layout goes undetected, hold **Ctrl** while clicking the text box. You can turn the feature off in **Keybinds** if you use **/** as a game shortcut.

![Keybinds with Pause while typing enabled and a sample custom mapping](keybinds.png)

## Plan and record a boost

In **Boosts → Boost list**, create a named configuration, choose the buffs to watch and set the size and side of the checklist. Each buff stays checked for 60 seconds after detection. The list shows **Ready** when all the buffs have been seen within that window.

1. Open **Boosts → Boosts tracker** and switch on **Floating panel**.
2. In Roblox, drag the timer to a convenient place. Press **Play** before farming and **Stop** when you finish.
3. Open a saved session to see honey and pollen totals, average and peak rates, time to peak, per-minute results and time spent farming. Review every detected buff or filter for buffs lasting longer than three minutes.

![Boosts tracker with an example session from a test run](boosts.png)

Session reports are stored locally in `%LOCALAPPDATA%\BSS Utils\Boosts`. Totals are estimated from sampled rates. **Coverage** tells you how much of the session was measured. Keep Roblox in focus and the top bars visible. When a tiny rate is unreadable, the tracker can estimate honey per second from several consistent changes in the honey balance.

## Retro Challenge

Open **Retro Challenge** to configure enemy tracking, camera movement, automatic fire and movement assistance. Use the preview to check recognition on your display. Press **Esc** during play to stop Retro assistance.

## Follow passive abilities

**Abilities** reads the circular icons above the hotbar. White numbers show progress and red numbers show cooldowns. Search for a specific ability or use **Track all** to follow the visible ones across equipment changes.

![Abilities tab showing Supreme Star Amulet and mask passives](abilities.png)

## Automate hotbar items

In **Automation**, match each item to its in-game slot from **1–7**, then click the key box to assign a shortcut. The new item slots start empty. An **AUTO** badge marks each active slot while the overlay is visible.

| Item | When it runs |
| --- | --- |
| Stingers | Once every 29.5 seconds, or three uses spaced 1.2 seconds apart per cycle |
| Jelly Beans | Every 30.2 seconds |
| Bloom Shaker | Every 3 minutes and 1 second |
| Micro-Converter | Once when the red English “Pollen container full” notice appears in the lower right |

Timed items fire on activation when Roblox is in focus. Check your slots before enabling them. Only one mode can control a slot at a time. Hold the left mouse button to pause the auto clicker.

![Automation controls for slots, shortcuts and toggles](automation.png)

## Default keys

| Key | Action |
| --- | --- |
| **Z** / **X** | Rotate left / right |
| **C** | Toggle auto stingers |
| **F6** | Toggle the auto clicker |
| **F8** | Pause or resume keybinds |
| **Ctrl + Alt + F12** | Stop automation and keybinds |

Change shortcuts or add custom mappings in **Keybinds**. Use **Ctrl + F** in either tracker tab and **Esc** to clear a search.

## How detection works

BSS Utils reads the visible HUD locally. It estimates timers from the fill behind each icon. A dash means the boundary is unclear. Changes in UI scale, artwork or notification language can affect detection. The converter was tested against a sample notification at five sizes. Live results may vary.

## Laptop power controls

Use **Quiet** for a lower CPU power target during long sessions, **Balanced** for the Windows balanced plan, or **Maximum** to favor performance. You can also set a CPU limit and toggle turbo boost manually.

Power changes apply across Windows and persist after you exit. **Restore** returns to saved settings when available. Hardware support varies. Your laptop controls its own fans and temperature.

## Troubleshooting

- **Missing or incorrect buffs?** Keep the HUD unobstructed and open the gear next to that effect. Choose **Calibrate**, select its tile in the game capture and click **Save sample**. The sample stays on your PC.
- **Windows rejected a power setting?** Open **Power → Diagnostics → Copy report** immediately after the error. Review the report before sharing it in a [bug report](https://github.com/kondrackijmark-alt/BSS-Utils/issues).
- **Can’t find the window?** Double-click the BSS Utils icon in the Windows system tray.

## References

Effect names, timing references and icon samples come from the [Bee Swarm Simulator Wiki contributors](https://bee-swarm-simulator.fandom.com/wiki/Buffs_%26_Debuffs), including the [Nectar](https://bee-swarm-simulator.fandom.com/wiki/Nectar) and [Jelly Beans](https://bee-swarm-simulator.fandom.com/wiki/Jelly_Beans) pages. See also the [passive ability reference](https://beeswarmsimulatorwiki.com/wiki/passive-abilities/). Reference images are cropped or simplified for small tiles and detection. Bee Swarm Simulator artwork belongs to its respective owners.

---

Independent community utility. BSS Utils is unaffiliated with Roblox or the creators of Bee Swarm Simulator. Check the game and platform rules before using automation.
