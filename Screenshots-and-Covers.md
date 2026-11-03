# Screenshots and Covers

PortMaster needs `screenshot.png` (640x480) and `cover.png` in the port data folder, and `gameinfo.xml` must reference files that exist. There are three ways to get them.

## 1. Build-time capture (Xvfb)

Add a `screenshot` object to `recipe.json`:

```json
"screenshot": {
  "delay": 8,
  "keys": "Return Return",
  "args": "--fullscreen",
  "env": "FB_DATA_DIR=./share"
}
```

| Field | Default | Meaning |
|---|---|---|
| `delay` | 8 | Seconds to wait after starting the game. |
| `keys` | none | `xdotool` key names, pressed 1 s apart, then a 2 s wait. |
| `args` | none | Extra arguments for the game. |
| `env` | none | Extra environment variables. |

The x86_64 build job runs `screenshot.sh`, which starts the freshly built binary on a 640x480 Xvfb display and **replaces** `screenshot.png` on every build. `new_recipe.sh` adds `"screenshot": {"delay": 8}` (a title-screen capture) only for ports that aren't in PortMaster yet; existing ports keep their published screenshot. Tune `delay`/`keys` after the first build.

This doesn't work for GLES-only games, or for games that need user-supplied data (soh, starship, lighthouse). Leave `screenshot` out for those, and for ports with a hand-taken screenshot.

## 2. Device screenshot (preferred for submission)

```bash
recipes/templates/scripts/test_port.sh <port> --screenshot <DEV>
```

Runs the normal device test, and if `<DEV>` passes, writes its screenshot (letterboxed to 640x480) as `screenshot.png`. It replaces `cover.png` too if that is still a placeholder, and **removes the recipe's `screenshot` config** so CI doesn't overwrite it. Pick a 4:3 640x480 device. This works for GLES ports and ports that need game data.

## 3. Placeholders

If after extracting the build there is still no `screenshot.png` or `cover.png`, `make_images.sh` copies one to the other, or generates a title card for both. Placeholders carry the PNG comment `PortMaster placeholder`. `check_port.sh` warns about them, and also warns if the screenshot isn't 640x480. **Replace placeholders before submitting.**
