# Controls Images

The build can draw a controls image (a gamepad with each button's action) from the port's own files, so it never drifts from the real mapping.

## Enabling it

1. Add the output path to `recipe.json`:
   ```json
   "controls": "launcher/controls.png"
   ```
   * `launcher/controls.png`: ports using the shared settings launcher get a **Controls** item in the menu.
   * `controls/controls.png`: other ports show it before the game with `controls.love` (see [Launcher Scripts](Launcher-Scripts#controls-image-before-the-game-non-launcher-ports)).
2. Add a controls table to the port's `README.md` (`new_ports/<port>/<port>/<port>/README.md`):
   ```markdown
   | Button | Action |
   |--|--|
   | A | Jump |
   | B | Inventory |
   | L1 | Attack |
   | Start | Pause |
   ```
   Button names are case-insensitive: `A B X Y L1 L2 R1 R2 Up Down Left Right Select Start`.
3. Build. `package.sh` runs `make_controls.sh`, and CI installs `inkscape` and `lua5.4` only for recipes with `controls`.

## How it's made

`make_controls.sh` runs `recipes/templates/Controls4PM/src/converter.lua` (plain Lua) with:

| Input | Used for |
|---|---|
| `recipes/templates/PM_MAPPINGS_TEMPLATE.svg` | the template |
| `README.md` table | the action text for each button (takes priority) |
| first `*.gptk` in the port folder | the keyboard key each button sends (fallback text) |
| `port.json` `attr.title` | the title |

The converter fills the SVG placeholders (`ZAD1`…`ZR2D1` actions, `ZA`…`ZSTART` keys, `ZTITLE`), wraps text longer than 15 characters and exports a PNG with Inkscape. A missing table, `lua` or `inkscape`, or a failed export fails the build.

Run it locally (with `lua` and `inkscape` installed):

```bash
recipes/templates/scripts/make_controls.sh <port>
```

## Controls4PM by hand

`recipes/templates/Controls4PM/` is also a Love2D app with two modes (see its README):

```bash
# Viewer: show an image fullscreen, auto-exit after N seconds or on any button
love controls.love [image] [seconds] [width] [height]

# Creator: same as make_controls.sh, writes controls.svg/png to the current dir
love . create -i PM_MAPPINGS_TEMPLATE.svg -r README.md [-c game.gptk] [-p port.json]
```
