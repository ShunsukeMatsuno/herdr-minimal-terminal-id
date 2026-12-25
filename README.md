# Minimal Terminal ID

Double-click a Herdr terminal's ID to copy it, then paste it into another agent's prompt.

![Double-clicking t128 on Claude Code's pane copies host1/t128, which is pasted into Codex as "read host1/t128 and tell me if you agree", and Codex replies](demo.gif)

A single click focuses the pane and leaves your clipboard alone. After a double-click, a checkmark replaces the ID for 0.9 seconds.

| Terminal | Header | Clipboard |
| --- | --- | --- |
| Local | `t128` | `t128` |
| On a machine named `host1` | `t128` | `host1/t128` |

Two machines can have the same short ID. Hover over it to check the full address before copying.

## Install with an agent

Paste this into an agent running in the Herdr desktop app.

```text
Read the AGENTS.md in my Herdr app home. Review the recipe and files at
https://github.com/ShunsukeMatsuno/herdr-minimal-terminal-id
and add the pane-with-id mod to a copy of my layout. Change only the
terminal pane header. Preserve my original layout, keys and panels.
Check the mod and verify it in the app.
```

## Install by hand

These steps use Herdr's default `main` layout. The app home is normally `~/.config/herdr-app`. If you set `HERDR_APP_HOME`, use that directory instead.

1. With Herdr running, create a personal copy. This switches to the copy. Choose another unused name if needed.

   ```sh
   herdr-app do layout.clone '{"name":"main","as":"main-terminal-id"}'
   ```

2. In the app home, create `mods/pane-with-id/`. Copy [mod.json](mods/pane-with-id/mod.json) first, then [main.js](mods/pane-with-id/main.js). If the folder already exists, use a fresh name throughout. The manifest keeps the mod from docking as a panel.
3. In `layouts/main-terminal-id.json`, find the block where `content.tab` is `"active"`. Change only `content.pane.header.content.mod` from `"sheet-pane"` to `"pane-with-id"`. Save the file. The default layout already shows the header in a single pane.
4. Run these checks from the app home. Herdr reloads the layout automatically.

   ```sh
   herdr-app check mods/pane-with-id
   herdr-app status
   ```

5. Double-click the ID and paste into an empty text field to verify the address.

If your custom layout already uses a different header, switching the header replaces its features. To keep them, use the [recipe](RECIPE.md) to add the ID to a copy of your existing header instead.

## Scope and compatibility

This community mod reads pane metadata and writes the terminal address to the clipboard on double-click. It never reads clipboard contents, sends keystrokes, runs external programs or accesses the network. It adds no keybindings or sidebar panels.

Tested on Linux with Herdr App 0.1.21 and herdr-core 0.1.23, including split panes and a second local core configured as a remote machine. The header is a copy of Herdr's [sheet-pane](https://github.com/herdrdev/herdr-app/tree/v0.1.21/defaults/mods/sheet-pane). It uses Herdr's built-in icons and does not automatically pick up future header changes.

## Remove

Switch back to your original layout, or restore the previous header mod in your copy. Remove the mod folder only after no layouts reference it.

## License

[Apache-2.0](LICENSE). See [NOTICE](NOTICE) for attribution and icon credits.
