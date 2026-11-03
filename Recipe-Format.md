# Recipe Format (`recipes/ports/<port>/recipe.json`)

```json
{
  "recipe_version": 1,
  "name": "starship.zip",
  "port_json": "new_ports/starship/starship/starship/port.json",
  "source": {
    "date_updated": "2026-10-28",
    "port_exe": "Starship",
    "port_build": "cmake",
    "port_checksum": "e96e03c5…",
    "port_url": "HarbourMasters/Starship",
    "port_version": "v2.0.0",
    "port_download": "https://github.com/HarbourMasters/Starship/archive/refs/tags/v2.0.0.tar.gz"
  },
  "includes": ["swap.txt", "launcher/main.lua", "launcher/osk.lua", "launcher/conf.lua"],
  "controls": "launcher/controls.png",
  "screenshot": { "delay": 8 },
  "test": { "delay": 15, "keys": "start 3" }
}
```

## Top level

| Field | Required | Meaning |
|---|---|---|
| `recipe_version` | yes | Always `1`. |
| `name` | yes | `<port>.zip`. Also used for `version.json` and the PortMaster `ports.json` lookup. |
| `port_json` | yes | `new_ports/<port>/<port>/<port>/port.json`. |
| `source` | yes | See below. |
| `includes` | no | Files under `recipes/templates/includes/` that `package.sh` copies into the port data folder at the same relative path. See [Launcher Scripts](Launcher-Scripts#shared-includes). |
| `controls` | no | Path in the port data folder where `make_controls.sh` writes the controls PNG (`launcher/controls.png` or `controls/controls.png`). See [Controls Images](Controls-Images). |
| `screenshot` | no | Xvfb screenshot capture during the build. See [Screenshots and Covers](Screenshots-and-Covers). |
| `test` | no | Settings for `test_port.sh`. See [Testing](Testing#the-test-object). |

## `source`

| Field | Set by | Meaning |
|---|---|---|
| `port_url` | you | Upstream location (formats below). |
| `port_exe` | you | Binary name. `build.sh` must leave `dist/<port_exe>.<arch>`. |
| `port_build` | you | Build command handed to `build.sh` as `$2` (e.g. `make`, `make DATA_DIR=./ -j$(nproc)`, `cmake`). |
| `port_version` | `check_updates.sh` | Release tag, `commit:<sha7>` for branch builds, or `<tag>-<date>` for rolling tags. |
| `port_checksum` | `check_updates.sh` | sha256 of the source archive. `fetch_source.sh` refuses to build if it doesn't match. |
| `port_download` | `check_updates.sh` | Exact archive URL `fetch_source.sh` downloads (tag or commit-pinned). |
| `date_updated` | `check_updates.sh` | Date the recipe last changed upstream. |

Leave the four generated fields blank in a new recipe.

## `port_url` formats

| Format | Behaviour |
|---|---|
| `owner/repo` | GitHub. Uses `releases/latest`; if there is no release, uses the default branch pinned to its HEAD commit (`archive/<sha>.zip`, version `commit:<sha7>`). |
| `https://github.com/O/R/archive/refs/tags/V.zip` (or `.tar.gz`) | That tag. Reports if a newer release exists, but checksums the stored tag. |
| `https://github.com/O/R/archive/refs/heads/B.zip` | Branch `B`, pinned to its HEAD commit. |
| `https://github.com/O/R/tree/B` | Branch `B`, pinned to its HEAD commit. |
| `https://codeberg.org/O/R/archive/REF.zip` | Codeberg: latest release/tag, otherwise the branch commit. |
| any other `https://…` | Direct download, compared by checksum. |

Rolling tags (`continuous`, `nightly`, `latest`, `rolling`) keep the same name, so they are compared by checksum only and stored as `<tag>-<date>`, e.g. `continuous-2026-02-25`.

## Related generated file

`version.json` in the port folder (`{"name": "<port>.zip", "version": "<port_version>"}`) is written by `package.sh` from the recipe. Don't edit it by hand. To regenerate it locally:

```bash
jq '{name, version: .source.port_version}' recipes/ports/<port>/recipe.json > new_ports/<port>/<port>/<port>/version.json
```
