# Testing

Test on several CFWs and SoCs (rk3326, rk3566, h700, a133p, sm8250/Adreno), not just one device. A port tested on a single device gets rejected by PortMaster-New.

## check_port.sh

```bash
recipes/templates/scripts/check_port.sh <port>
```

Static checks on `new_ports/<port>/<port>/`. `package.sh` runs it, so every CI build runs it, and **errors fail the build**.

| Area | Errors | Warnings |
|---|---|---|
| recipe / port.json | `port_json` path wrong; port.json missing or invalid; `name` ≠ `<port>.zip`; `items[0]` not a `.sh`; `items[1]` ≠ `<port>`; an item missing on disk; a top-level file not in `items`/`items_opt`; nested `<port>/<port>/<port>` folder | |
| launcher | CRLF in `.sh`/`.gptk`/included `.txt`; `sudo`; `pkill`/`killall gptokeyb`; no `pm_finish`; launcher missing; shellcheck errors | `trap`; doesn't end with `pm_finish`; no `get_controls`; committed as 755; shellcheck warnings (SC1090/1091/2154/2164/2034 ignored) |
| libraries | bundled SDL2, libc/libm/libdl/libpthread/librt, libstdc++/libgcc_s, ld-linux, libGL*/libEGL/libgbm/libdrm/libglapi, Mali, Vulkan, Wayland; SDL2 linked statically into a binary | |
| glibc | aarch64 binaries/libs need glibc > 2.31 and `attr.min_glibc` is blank, or `min_glibc` is lower than needed | `min_glibc` higher than needed; no aarch64 binaries yet |
| runtimes | `attr.runtime` not an array, or a name not in PortMaster's `runtimes.json` | `love_11.5` listed (it ships with PortMaster); `runtimes.json` couldn't be downloaded |
| gameinfo.xml | missing; invalid XML; no `<game>`; `<path>` ≠ `./<launcher>`; `<image>`/`<video>`/`<thumbnail>`/`<marquee>` file missing | |
| licenses | no `licenses/`; empty; subfolders | names not `LICENSE.<component>.txt` |
| images | | missing `screenshot.png`/`cover.png`; screenshot not 640x480; placeholder image |

`shellcheck` is optional locally (skipped with a note if it isn't installed).

## test_port.sh

```bash
recipes/templates/scripts/test_port.sh <port> [--zip FILE|URL] [--screenshot DEV] [DEV...]
```

Needs DeviceHub's `devhub` command on `PATH`, or `DEVHUB=/path/to/devhub`, plus `jq` and ImageMagick.

| Option | Meaning |
|---|---|
| `DEV…` | Device ids to test. Default: every online, enabled device that isn't out of service. |
| `--zip FILE\|URL` | Test this zip (e.g. a release URL) instead of packaging `new_ports/<port>/<port>/` with `package.sh`. |
| `--screenshot DEV` | Use `DEV`'s screenshot as the port's `screenshot.png` (see [Screenshots and Covers](Screenshots-and-Covers#2-device-screenshot-preferred-for-submission)). `DEV` is added to the device list if needed. |

It first asks for a 30-minute lock on every device at once (each may wait up to 20 minutes for approval), then tests one device at a time:

1. install the zip with the device's PortMaster;
2. check whether the `needs_data` files are present;
3. stop the front end, open a virtual gamepad if there are keys, and start FPS recording;
4. start the launcher the way the front end does (`setsid bash './<Launcher>.sh'` in the ports folder, with the test `env`);
5. wait `delay` seconds, press `keys`, wait 2 s;
6. check the launcher is still running, take a screenshot, check it isn't blank;
7. run `ldd` on `<exe>.<arch>` with the launcher's library path (`libs.<arch>` first, `libs.<arch>/fallback` last);
8. pull `log.txt` and the launch output, stop FPS recording;
9. clean up: kill the game's session, restart the front end, release the lock (marked dirty if the front end doesn't come back).

**PASS** = launcher still running, screen not blank, no missing libraries. Without the game data (`needs_data`), the result is "launcher only (no game data)": the launcher is allowed to exit, but a blank screen or missing libraries still fail.

Ctrl-C still cleans up the current device and writes the report.

### Results (`new_ports/<port>/test/`, gitignored, emptied at the start of each run)

| File | Content |
|---|---|
| `report.md` | One row per device: device, CFW, SoC/GPU, resolution, result, avg FPS, 1% low, screenshot link |
| `<dev>.png` | Screenshot |
| `<dev>.ldd.txt` | `ldd` output |
| `<dev>.log.txt` | The port's `log.txt` |
| `<dev>.launch.txt` | stdout/stderr of the launcher |
| `<dev>.lock.txt` | Lock request output |

Paste `report.md` into the PortMaster-New PR.

### The `test` object

Optional, in `recipe.json`:

```json
"test": { "delay": 15, "keys": "a 3 start", "env": "FOO=1", "needs_data": "oot.o2r baseroms/*.z64" }
```

| Field | Default | Meaning |
|---|---|---|
| `delay` | 15 | Seconds after launch before the keys and the screenshot. |
| `keys` | none | `devhub input` tokens: `a b x y l1 r1 start select up down left right key:enter` …; a number waits that many seconds. They go to a virtual gamepad, so through gptokeyb and the `.gptk`. |
| `env` | none | Extra environment for the launcher. |
| `needs_data` | none | User-supplied files (globs relative to the port folder). If they aren't on the device, only the launcher's error path is tested. `true` = can't be checked, always treated as missing. |

Button names are positional (Xbox layout, `a` = bottom button). Nintendo-layout devices may swap A/B and X/Y, so prefer `start`, the D-pad and `key:` tokens.
