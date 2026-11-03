# Launcher Scripts

The launcher is `new_ports/<port>/<port>/<Port Name>.sh`, `items[0]` in `port.json`. PortMaster-New reviewers read it line by line, so keep it as short as comparable ports and be able to explain every non-standard line.

## Template (`recipes/templates/port_template/zz_port.sh`)

```bash
#!/bin/bash

XDG_DATA_HOME=${XDG_DATA_HOME:-$HOME/.local/share}

if [ -d "/opt/system/Tools/PortMaster/" ]; then
  controlfolder="/opt/system/Tools/PortMaster"
elif [ -d "/opt/tools/PortMaster/" ]; then
  controlfolder="/opt/tools/PortMaster"
elif [ -d "$XDG_DATA_HOME/PortMaster/" ]; then
  controlfolder="$XDG_DATA_HOME/PortMaster"
else
  controlfolder="/roms/ports/PortMaster"
fi

source $controlfolder/control.txt
[ -f "${controlfolder}/mod_${CFW_NAME}.txt" ] && source "${controlfolder}/mod_${CFW_NAME}.txt"
get_controls

GAMEBINARY=zz_port
GAMEDIR=/$directory/ports/zz_folder
> "$GAMEDIR/log.txt" && exec > >(tee "$GAMEDIR/log.txt") 2>&1

cd $GAMEDIR
# Needed if config data binding to the conf folder
#bind_directories ~/.local/share/$GAMEBINARY $GAMEDIR/conf
# Needed if any extra libs added.
#export LD_LIBRARY_PATH="$GAMEDIR/libs.${DEVICE_ARCH}:$LD_LIBRARY_PATH"

$GPTOKEYB "$GAMEBINARY.${DEVICE_ARCH}" -c "./$GAMEBINARY.gptk" &
SDL_GAMECONTROLLERCONFIG="$sdl_controllerconfig" ./$GAMEBINARY.${DEVICE_ARCH}
pm_finish
```

`new_recipe.sh` replaces `zz_port` with the executable name and `zz_folder` with the port folder.

## Rules

* **LF line endings only** for `.sh` and `.gptk`. CRLF gives a black screen with no log. `check_port.sh` errors on CRLF.
* Use the PortMaster helpers: `$ESUDO` (never `sudo`), `$controlfolder`, `get_controls`, `$GPTOKEYB`, `$DEVICE_ARCH`, `bind_directories`/`bind_files` for saves (not raw symlinks), `pm_message`, `pm_platform_helper`.
* **End with `pm_finish`**. Don't add `trap … pm_finish` or `pkill gptokeyb`; `pm_finish` does that.
* No CFW-specific paths. The script must work on AmberELEC, ArkOS/dArkOS, muOS, ROCKNIX (libmali and panfrost) and Knulli, at every resolution from 640x480 up.
* Don't set environment variables the default behaviour already covers.
* Zip extraction drops the exec bit, so restore it at runtime: `$ESUDO chmod +x "$GAMEDIR/<exe>.${DEVICE_ARCH}"`.
* Commit `.sh` files as mode 644 (`check_port.sh` warns on 755).
* X11/OpenGL-only games run under the Westonpack runtime (see `new_ports/recwars`). Every name in `attr.runtime` must be a key in PortMaster's `runtimes.json`; `check_port.sh` downloads it and checks. `love_11.5` ships with PortMaster itself and must **not** be listed.

## Shared includes

Code that several launchers share lives once in `recipes/templates/includes/`. A port lists the files it needs in its recipe:

```json
"includes": ["swap.txt", "launcher/main.lua", "launcher/osk.lua", "launcher/conf.lua"]
```

`package.sh` copies them into the port data folder at the same relative path on every build. **Edit only the master copy**; per-port copies are overwritten.

### swap.txt

Temporary swap for ROM extraction on devices with 1 GB of RAM or less. Used by lighthouse, soh and starship.

```bash
source "$GAMEDIR/swap.txt"
ROMS=( … roms that need converting … )
swap_on
trap swap_off EXIT
# … extract …
swap_off
```

Needs `$GAMEDIR`, `$ESUDO`, `$DEVICE_RAM`, `pm_message` and the `ROMS` array. It does nothing if `ROMS` is empty or the device has more than 1 GB of RAM.

| Function | What it does |
|---|---|
| `swap_on` | Leaves an existing zram swap of at least 1 GB alone. Otherwise tries, in order: `swap_try_zramctl`, `swap_try_zram` (sysfs, for BusyBox systems), `swap_try_files`. Continues without swap if all fail. |
| `swap_off` | `swapoff`, detaches the loop device, deletes the swapfile, resets/removes the zram device. Safe to call twice. |
| `swap_try_zramctl` | Adds a 1 GB lz4 zram device with `zramctl --find` without touching the system's own zram. |
| `swap_try_zram` | The same through `/sys/block/zram*` and `zram-control/hot_add`. |
| `swap_try_files` | 1 GB swapfile: first on Linux filesystems (ext*, btrfs, xfs, f2fs) with direct `swapon`, falling back to a loop device; then on exFAT/vfat via a loop device. Tries `$GAMEDIR /storage /userdata $HOME /var/tmp /opt /`, each filesystem once. |
| `swap_try_dir DIR [direct]` | One swapfile attempt in `DIR` (needs 1.1 GB free). |
| `zram_reset`, `fs_type DIR` | Helpers. |

Sizes: `ZRAM_MB=1024`, `SWAP_MB=1024`.

### Love2D settings launcher (`launcher/main.lua`, `osk.lua`, `conf.lua`)

A generic 640x480 settings screen (scaled to any resolution) shown before the game, with text fields (on-screen keyboard), choice items, an optional Controls page and Play/Save/Exit. Needs the `love_11.5` runtime that ships with PortMaster.

Each port adds only `launcher/config.lua`:

```lua
local config = {
    title = "Starship",
    subtitle = "Star Fox 64 settings",
    help = "In game: press Select, then X to access the menu bar.",
    -- notice = "optional warning drawn in a large bold font",
    items = {
        { id = "gInterpolationFPS", label = "Frame rate", kind = "choice",
          choices = { { 30, "30 (original)" }, { 60, "60" } }, help = "…" },
        { id = "name", label = "Name", kind = "text", maxlen = 16, allowed = "…" },
    },
}
function config.load(path) --[[ -> table of values keyed by item id ]] end
function config.save(path, values) --[[ -> ok, err ]] end
return config
```

In the launcher `.sh`:

```bash
rm -f "$GAMEDIR/launch.cfg"
source $controlfolder/runtimes/"love_11.5"/love.txt
$LOVE_RUN "$GAMEDIR/launcher" "$GAMEDIR/<game config file>" "$GAMEDIR/launch.cfg"

LAUNCHER_PLAY=0
[ -f "$GAMEDIR/launch.cfg" ] && source "$GAMEDIR/launch.cfg"
if [ "$LAUNCHER_PLAY" != "1" ]; then
  echo "Launcher exited without starting the game"
  pm_finish
  exit 0
fi
```

* `main.lua` takes `<game_config> <launch_file>`. It calls `config.load`/`config.save` on the game config, and on exit writes `LAUNCHER_PLAY=1` (Play) or `0` to the launch file.
* `conf.lua` sets `LAUNCHER_AUTOSTART = 3`: seconds before Play is chosen automatically, cancelled by any button (`0` turns it off).
* If `launcher/controls.png` exists (generated when the recipe has `"controls": "launcher/controls.png"`), the menu gets a **Controls** item.

See `new_ports/starship` for a full example.

### Anchor co-op launcher (`launcher/anchor.lua`)

For HarbourMasters ports with Anchor online co-op (lighthouse, soh). Include it alongside the three files above. The port's `config.lua` is one line:

```lua
return require("anchor")("Lighthouse", { fps = 30, fpsDefault = 60 })
```

| Option | Meaning |
|---|---|
| `fps` | The game's original frame rate (offered as "<fps> (original)"; default 20). |
| `fpsDefault` | Frame rate when the config doesn't set one, if it differs from `fps`. |
| `o2r` | `{ "game.o2r", … }`: on ≤1 GB devices with none of these yet, warn the user to answer *No* after the ROM conversion and start the game again. |

It edits the game's pretty-printed JSON config line by line: Anchor `Name`/`RoomId`, frame rate (`InterpolationFPS`/`MatchRefreshRate`), `LowResMode`, and forces the menu closed and controller navigation on.

## Controls image before the game (non-launcher ports)

Ports without the settings launcher can show a controls image with Controls4PM's viewer (see `new_ports/edgar`):

```bash
source $controlfolder/runtimes/"love_11.5"/love.txt
$LOVE_RUN controls/controls.love controls/controls.png 30 $DISPLAY_WIDTH $DISPLAY_HEIGHT
```

Arguments: image, seconds before it closes (any button closes it earlier), width, height. See [Controls Images](Controls-Images).
