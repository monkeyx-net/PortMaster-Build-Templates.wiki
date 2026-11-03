# Repo Layout

```text
recipes/
  new_recipe.sh                 interactive: scaffolds a recipe + new_ports/<port>/ from templates
  ports/<port>/recipe.json      source repo, build command, exe name, upstream version/checksum
  ports/<port>/build.sh         runs inside the builder container
  templates/port_template/      zz_port.sh launcher + zz_folder skeleton
  templates/includes/           shared launcher includes (swap.txt, launcher/*.lua)
  templates/scripts/            build/check/package/test scripts (see Scripts Reference)
  templates/Controls4PM/        Love2D controls-image creator/viewer
  templates/PM_MAPPINGS_TEMPLATE.svg   controls image template
new_ports/<port>/
  source/, source.tar.gz|zip    upstream source (gitignored)
  <port>/                       exactly what goes in <port>.zip
    Port Name.sh                launcher
    <port>/                     port data folder
      port.json, version.json, gameinfo.xml, README.md, screenshot.png, cover.png
      <exe>.gptk, licenses/, libs.<arch>/, conf/
      <exe>.aarch64, <exe>.x86_64   written by the build workflow
  test/                         test_port.sh results (gitignored)
releases/ports.json             PortMaster-Info ports.json, used by new_recipe.sh
.github/docker/pm_dockerfile.<arch>   builder images
.github/workflows/              build_recipe.yml, check_recipe_updates.yml, sync_recipe_list.yml
```

## Naming

The port folder name, the zip name (`<port>.zip`), the recipe folder and the `recipe_file` dropdown entry are **the same lowercase string**. `port.json` must be at `new_ports/<port>/<port>/<port>/port.json`, and the recipe's `port_json` must point there. `check_port.sh` checks this.

## What is committed

| Path | Committed? |
|---|---|
| `recipes/ports/<port>/` | yes |
| `new_ports/<port>/<port>/` | yes, and the build commits the binaries and generated files back |
| `new_ports/<port>/source*` | no; `fetch_source.sh` / `check_updates.sh` download it |
| `new_ports/<port>/test/` | no |

Patches to upstream code belong in the port's `build.sh`, never in `source/`.

## Builder images

`.github/docker/pm_dockerfile.x86_64` (Ubuntu 24.04) and `pm_dockerfile.aarch64` (Ubuntu 20.04, for glibc 2.31 compatibility) hold the toolchains: gcc, clang-18, cmake (Kitware), Go, Rust, D (ldc/dub), Allegro, Boost, and SDL2 built from source at the workflow's `sdl_version`. They are pushed to `ghcr.io/monkeyx-net/portmaster-build-templates/portmaster-builder:<arch>-latest` and only rebuilt when missing or when **Force rebuild** is ticked. If a port needs an extra `-dev` package, add it to both Dockerfiles and run the build once with Force rebuild.
