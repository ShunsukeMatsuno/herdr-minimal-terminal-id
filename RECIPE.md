# Minimal Terminal ID

A small terminal ID sits beside the program name in each Herdr pane. Hover to see the full address. Double-click to copy it, including the machine name for remote terminals. A checkmark briefly takes the ID's place.

![Minimal Terminal ID](preview.png)

## What you see

The header keeps the standard Herdr layout. At normal zoom it is 32 px high, with 14 px of horizontal padding and 8 px between items.

- From the left, the program icon and name are followed by the terminal ID, the zoom indicator when active, then the folder and Git branch when available.
- The program name uses 12.5 px medium text. The ID uses 10.5 px text in the theme's dim color. It shows only the last part of the address, so both a local `t1` and a remote `demo/t1` display as `t1`.
- The folder gives up space first. Agent status and the usual pane controls sit at the right. The header follows the program background and adjusts contrast when Herdr supplies a background color.

## How it behaves

- Hovering over a header reveals split right, split down, zoom or unzoom, and close. The zoom badge also returns to the split view.
- Hovering over the ID brightens it and shows a pointer and a tooltip such as "Double-click to copy demo/t1".
- A single click focuses the pane. A double-click on the ID copies the full address. The ID retains its width while an accent-colored checkmark appears in its place for 900 ms. Copying again restarts the timer.
- A working agent has a spinner, a blocked agent has a "Needs you" badge, a done agent has a dot, and an idle agent has no extra marker.
- A pane without a terminal address has no ID or copy target. There are no new shortcuts and nothing is pasted or submitted automatically.

## Built from

Start with Herdr App 0.1.21's [sheet-pane](https://github.com/herdrdev/herdr-app/tree/v0.1.21/defaults/mods/sheet-pane) in a personal mod folder named `pane-with-id`. Keep the original header controls and contrast logic. Set `place` to `"none"` in `mod.json`. In a copy of the layout, locate the block with `content.tab` equal to `"active"` and set only `content.pane.header.content.mod` to the mod folder name.

1. In the view's render method, find the live pane in `panes()` by matching its `pane` field to `props().pane`. Use `theme()` for colors and `home()` to abbreviate the home folder.
2. Immediately after the name, if `p.terminal` is present, insert a nonshrinking, relatively positioned `div` with a stable per-pane ID. Display `p.terminal.split("/").pop()` and use the original string in the tooltip.
3. In the ID's click handler, return unless `e.click_count === 2`. On the second click call `cx.stop_propagation()` and `cx.write_to_clipboard(p.terminal)`. Leave the first click free to reach the header's `pane.focus` handler.
4. Cancel the previous timer for this view. Use `cx.timer.after(900, ...)` to clear the feedback state. Call `cx.notify()` when feedback begins and again with the timer callback's context when it ends. With feedback active, set the ID text's opacity to zero and center a `✓` over it using absolute positioning.
5. Retain the stock `run` calls for `pane.focus`, `pane.split`, `pane.zoom` and `pane.close`. The program icon comes from the pane. The controls and spinner use the shipped `mods/pane/` and `mods/workspace-chrome/` SVG files. No external programs or additional artwork are needed.

## Watch out

- Copy the original terminal address. The displayed suffix alone cannot distinguish machines. Pane IDs, tab IDs and agent session IDs identify different things.
- Copy `mod.json` before `main.js` so Herdr knows this is a header. Use a fresh folder name if one already exists, and update the layout reference to match.
- Leave shipped files intact. A custom layout with `content.pane.lone` set to `false` hides the header when only one pane is visible. A header set to reveal on hover stays hidden until the pointer enters the pane.
- Narrow panes have less room for the folder, especially when controls appear. Keep the ID's width stable during feedback.

## Done when

- `herdr-app check mods/pane-with-id` passes from the app home and `herdr-app status` reports no mod or layout errors.
- Two split terminals show their own IDs. Clicking once on the other ID focuses that pane and leaves the clipboard unchanged.
- Double-clicking a local ID copies that ID. A remote address such as `demo/t1` displays as `t1` and appears in full in both the tooltip and the clipboard.
- The checkmark clears without shifting the folder. Header controls still work, and the rest of the layout is unchanged.
