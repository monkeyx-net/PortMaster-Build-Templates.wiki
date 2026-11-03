# Quick Start: adding a port

Commands are run from the repo root unless stated otherwise. You need `jq`. `zip`, `shellcheck`, `ImageMagick`, `lua` and `inkscape` are optional locally; CI installs what it needs.

## 1. Create the recipe

```bash
cd recipes
./new_recipe.sh
```

`new_recipe.sh` downloads PortMaster's `ports.json` to `releases/ports.json` and searches it for the title you type.

* **Existing PortMaster port:** pick it from the list and enter the executable name, the build command and the upstream `owner/repo`. Only the recipe is created; the port folder is seeded from the published PortMaster zip by Check Recipe Updates.
* **New port (no match):** you also enter the porter name, zip/folder name and launcher name. It copies `recipes/templates/port_template/` into `new_ports/<port>/<port>/` and fills in `port.json`, `gameinfo.xml`, `<exe>.gptk` and the launcher. It also adds `"screenshot": {"delay": 8}` to the recipe so the build captures a title-screen screenshot.

Either way it writes `recipes/ports/<port>/recipe.json` and copies `recipes/templates/scripts/build.sh` next to it.

You can also copy the recipe and port of an existing port of the same type (native SDL2, Rust/macroquad, Go, CMake…). Recently built ports make the best templates.

## 2. Review the files

* `recipe.json`: see [Recipe Format](Recipe-Format). Leave `port_version`, `port_checksum` and `port_download` blank.
* `build.sh`: just the build command plus whatever can't be avoided. See [Build Script](Build-Script).
* Launcher `.sh`: see [Launcher Scripts](Launcher-Scripts).
* `port.json`, `gameinfo.xml`, `README.md`, `licenses/`: the template license is named `LICENSE_<exe>.txt`. Rename it to `LICENSE.<component>.txt` (for example `LICENSE.manicminer.txt`), which `check_port.sh` expects.
* Run `recipes/templates/scripts/check_port.sh <port>` for a quick static check (some checks need the binaries, so warnings are expected before the first build).

## 3. Commit and push

```bash
git add recipes/ports/<port> new_ports/<port>
git commit -m "Add <port> recipe"
git push
```

When a `recipe.json` is pushed to `main`, the **Sync Recipe List** workflow adds the port to the Build Recipe dropdown. Locally you can run `recipes/templates/scripts/update_recipe_list.sh` yourself.

## 4. Fetch the upstream version

Run **Check Recipe Updates** from the Actions tab, or locally:

```bash
recipes/templates/scripts/check_updates.sh <port>
```

This fills in `port_version`, `port_checksum`, `port_download` and `date_updated`, downloads the source to `new_ports/<port>/source` (gitignored), and seeds the port folder from the published PortMaster zip if the folder doesn't exist yet.

## 5. Build

Actions → **PortMaster - Build Recipe v01** → *Run workflow* → pick the port in **Select port**. See [Workflows](Workflows).

The build commits the updated port folder (binaries, `version.json`, images) and publishes `<port>.zip` as release `<port>-<version>`. The zip is also attached to the run as the `<port>-portmaster` artifact.

## 6. Test on devices

```bash
git pull
recipes/templates/scripts/test_port.sh <port>                  # all online DeviceHub devices
recipes/templates/scripts/test_port.sh <port> --screenshot rg35xx   # also take the real screenshot
```

See [Testing](Testing). Test on several CFWs and SoCs (rk3326, rk3566, h700, a133p, sm8250); ports tested on a single device get rejected.

## 7. Submit

Open a PR in PortMaster-New from a per-port feature branch and paste `new_ports/<port>/test/report.md` into it. Push fixes to the same PR rather than opening a new one.
