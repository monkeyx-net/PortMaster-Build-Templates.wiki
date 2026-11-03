# Scripts Reference

Every script lives in `recipes/templates/scripts/` (except `new_recipe.sh`) and is run **from the repo root** unless noted. All of them need `jq`.

| Script | Run by | Purpose |
|---|---|---|
| [`new_recipe.sh`](#new_recipesh) | you | Scaffold a recipe and port folder |
| [`check_updates.sh`](#check_updatessh) | Check Recipe Updates, you | Resolve upstream versions, update recipes, refresh sources |
| [`fetch_source.sh`](#fetch_sourcesh) | Build Recipe, you | Download and verify the pinned source |
| [`build.sh`](#buildsh--build_todosh) | Build Recipe (container) | Template build script |
| [`screenshot.sh`](#screenshotsh) | Build Recipe (x86_64 container) | Capture `screenshot.png` under Xvfb |
| [`make_images.sh`](#make_imagessh) | Build Recipe | Create missing screenshot/cover |
| [`package.sh`](#packagesh) | Build Recipe, `test_port.sh`, you | Includes, version.json, controls, checks, zip |
| [`make_controls.sh`](#make_controlssh) | `package.sh` | Controls image from README + .gptk |
| [`check_port.sh`](#check_portsh) | `package.sh`, you | Static checks against PortMaster-New rules |
| [`test_port.sh`](#test_portsh) | you | Test on real devices through DeviceHub |
| [`update_recipe_list.sh`](#update_recipe_listsh) | Sync Recipe List, you | Regenerate the build dropdown |

---

## new_recipe.sh

```bash
cd recipes && ./new_recipe.sh
```

Run it **from `recipes/`** (it does `cd ..` itself). Interactive. It downloads PortMaster-Info's `ports.json` to `releases/ports.json` and searches titles case-insensitively.

* **Match found:** choose a number, then enter the executable name, build command and GitHub `owner/repo`. Writes `recipes/ports/<port>/recipe.json` (folder name taken from the PortMaster zip name) and copies `build.sh`.
* **No match (new port):** asks for the title, porter name, executable, zip/folder name and launcher name, then:
  * copies `templates/port_template/zz_port.sh` to `new_ports/<port>/<port>/<Launcher>.sh`, replacing `zz_port` with the exe and `zz_folder` with the folder;
  * copies `templates/port_template/zz_folder/` to `new_ports/<port>/<port>/<port>/`, renames `zz_folder.gptk` to `<exe>.gptk` and the license to `licenses/LICENSE_<exe>.txt` (rename it to `LICENSE.<component>.txt`);
  * sets `name`, `items`, `attr.title` and `attr.porter[0]` in `port.json`;
  * writes the recipe with `"screenshot": {"delay": 8}`;
  * opens the Build Recipe workflow page with `xdg-open`.

## check_updates.sh

```bash
recipes/templates/scripts/check_updates.sh              # all recipes
recipes/templates/scripts/check_updates.sh soh shamogu  # just these
```

Needs `jq curl wget sha256sum bsdtar` (`libarchive-tools`). For each recipe it resolves the upstream archive from `port_url` (see [Recipe Format](Recipe-Format#port_url-formats)), downloads it and compares version and sha256 with the recipe.

Output per port: `[OK]`, `[INFO]` (fields not populated yet), `[UPDATE]`, `[ERROR]`, `[SKIP]` (no `port_url`).

On `UPDATE`/`INFO` it:

1. replaces `new_ports/<port>/source.*` and `new_ports/<port>/source/` with the new archive;
2. if `new_ports/<port>/<port>/` doesn't exist, downloads the published zip listed in PortMaster's `ports.json` and extracts it there (an existing folder is never overwritten);
3. writes `port_version`, `port_checksum`, `port_download`, `date_updated` into the recipe (rolling tags become `<tag>-<date>`).

On `OK` it only fills in `port_download` if it's missing or different. Finally it rewrites the Port Status table in `README.md`.

Internal helpers: `gh_latest_release`, `gh_default_branch`, `gh_branch_sha`, `cb_branch_sha`, `cb_latest_release` (GitHub/Codeberg API), `fetch` (wget), `pm_zip_download` (seed from PortMaster), `check_port` (one recipe), `generate_report` (README table). GitHub API calls are unauthenticated, so a large local run can hit the 60 requests/hour limit.

## fetch_source.sh

```bash
recipes/templates/scripts/fetch_source.sh <port>
```

Downloads `source.port_download` (`.tar.gz`, `.tgz` or `.zip`) to `new_ports/<port>/source.<ext>`, checks it against `port_checksum` and extracts it to `new_ports/<port>/source` with the top-level folder stripped. Exits 1 on a missing URL, an unsupported archive type or a checksum mismatch ("run the Check Recipe Updates workflow first").

## build.sh / build_todo.sh

Templates for `recipes/ports/<port>/build.sh`. See [Build Script](Build-Script).

## screenshot.sh

```bash
recipes/templates/scripts/screenshot.sh <port>     # inside the x86_64 builder container, as root
```

Only runs if the recipe has a `screenshot` object. It copies the port data folder to a temp dir, extracts `/workspace/<port>-linux-x86_64.tar.gz` over it, and starts `./<exe>.x86_64` on a 640x480 Xvfb display (installing `xvfb`/`xdotool` if missing), with `HOME`/`XDG_DATA_HOME` in the temp dir, `SDL_AUDIODRIVER=dummy` and `LD_LIBRARY_PATH=libs.x86_64`. After `delay` seconds it presses `keys`, then grabs the screen, letterboxes it to 640x480 and writes `/workspace/<port>-linux-screenshot.tar.gz`. If the game exits early or the capture is blank (stddev < 0.02), it prints a warning and writes nothing. See [Screenshots and Covers](Screenshots-and-Covers).

## make_images.sh

```bash
recipes/templates/scripts/make_images.sh <port data folder> "<Port Title>"
# e.g. make_images.sh new_ports/recwars/recwars/recwars "Rec Wars"
```

If both `screenshot.png` and `cover.png` exist, it does nothing. If only one exists, it copies it to the other. If neither exists, it generates a 640x480 title card with ImageMagick, tagged with the PNG comment `PortMaster placeholder` (which `check_port.sh` flags), and prints a `::warning::`.

## package.sh

```bash
recipes/templates/scripts/package.sh <port> [out.zip]      # default ./<port>.zip
```

Packages exactly the same way in CI and locally. The binaries must already be in the port folder.

1. copies each `includes` entry from `recipes/templates/includes/` into the port data folder;
2. writes `version.json` from the recipe;
3. runs `make_controls.sh <port>`;
4. runs `check_port.sh <port>` (stops on errors);
5. zips `new_ports/<port>/<port>/` without `.gitkeep` files (falls back to Python's `zipfile` if `zip` is missing).

## make_controls.sh

```bash
recipes/templates/scripts/make_controls.sh <port>
```

Does nothing unless the recipe has `"controls"`. Otherwise it needs the `| Button | Action |` table in the port's `README.md`, `lua` (`lua5.4`/`lua`/`luajit`) and `inkscape`. It runs Controls4PM's `converter.lua` with `PM_MAPPINGS_TEMPLATE.svg`, the README, `port.json` (title) and the first `*.gptk`, and copies the PNG to the `controls` path. Any failure is an error. See [Controls Images](Controls-Images).

## check_port.sh

```bash
recipes/templates/scripts/check_port.sh <port>
```

Static checks for the problems PortMaster-New rejects ports for. Errors (`::error::`) exit 1; everything else is a `::warning::`. See [Testing → check_port.sh](Testing#check_portsh) for the full list.

## test_port.sh

```bash
recipes/templates/scripts/test_port.sh <port> [--zip FILE|URL] [--screenshot DEV] [DEV...]
```

Runs the port on real handhelds through DeviceHub's `devhub` (on `PATH` or `DEVHUB=/path/to/devhub`). See [Testing → test_port.sh](Testing#test_portsh).

Exit codes: `0` all passed, `1` a device failed / packaging failed / no devices, `2` devhub not found, `3` DeviceHub not reachable, `130` interrupted (devices are still cleaned up and the report written).

## update_recipe_list.sh

```bash
recipes/templates/scripts/update_recipe_list.sh
```

GitHub reads `workflow_dispatch` choice options statically from the YAML, so the dropdown has to be written into the file. The script replaces the lines between `# recipe-list-start` and `# recipe-list-end` in `.github/workflows/build_recipe.yml` with one `- '<port>'` per `recipes/ports/*/recipe.json`, sorted. It exits non-zero without touching the file if the markers are missing, duplicated or out of order, or if no recipes are found.
