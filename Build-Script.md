# Build Script (`recipes/ports/<port>/build.sh`)

`build.sh` runs inside the builder container for each architecture. The workflow `source`s it from the repo root (mounted at `/workspace`), as your runner user, with `HOME=/tmp`:

```bash
source recipes/ports/<port>/build.sh '<port_folder>' '<port_build>' '<port_exe>' '<arch>'
```

| Arg | Value |
|---|---|
| `$1` `PORT_FOLDER` | port folder name (`items[1]` of port.json) |
| `$2` `PORT_BUILD` | `source.port_build` from the recipe |
| `$3` `PORT_EXE` | `source.port_exe` |
| `$4` `ARCH` | `aarch64` or `x86_64` |

The source has already been extracted to `new_ports/<port>/source` by `fetch_source.sh`.

## Contract

The script must produce **`/workspace/<port>-linux-<arch>.tar.gz`**. The package job extracts it straight into `new_ports/<port>/<port>/<port>/`, so its contents mirror the port data folder:

```text
<exe>.<arch>            required
libs.<arch>/…           only libraries ldd proves are missing on target CFWs
anything else the game needs at runtime (data/, assets/ …)
```

## Default template

`recipes/templates/scripts/build.sh`, which `new_recipe.sh` copies:

```bash
#!/bin/bash
PORT_FOLDER="$1"
PORT_BUILD="$2"
PORT_EXE="$3"
ARCH="$4"
DEST_DIR="dist/libs.${ARCH}"

cd "new_ports/${PORT_FOLDER}/source"
${PORT_BUILD}
mkdir -p dist/libs.${ARCH}
cp "${PORT_EXE}" "dist/${PORT_EXE}.${ARCH}"
strip "dist/${PORT_EXE}.${ARCH}" || true

tar -czf "/workspace/${PORT_FOLDER}-linux-${ARCH}.tar.gz" -C dist .
```

`recipes/templates/scripts/build_todo.sh` is a variant that also copies a `data/` folder and a list of system libraries from `/usr/lib/<arch>-linux-gnu/` into `dist/libs.<arch>/`.

## Rules

* Keep it to the build command plus whatever is unavoidable. Patches to upstream code go here (`sed`, `patch`), never in `source/`.
* **Never bundle or static-link** SDL2, libc/libstdc++/libpthread/librt/libgcc_s, libGL/libEGL/libgbm/libdrm/mesa, Mali or Vulkan. CFWs ship their own. `check_port.sh` fails the build on these, and on SDL2 linked statically into a binary.
* Bundle only libraries that `ldd` shows are missing on target devices (`test_port.sh` writes the `ldd` output for every device).
* The aarch64 container is Ubuntu 20.04 (glibc 2.31) on purpose. If the binary needs a newer glibc, `check_port.sh` requires `attr.min_glibc` in port.json to match.
* Strip binaries (`strip … || true`).

## Debugging a build locally

You can reproduce a CI build with the builder images from ghcr.io (`docker login ghcr.io` first if the package is private):

```bash
recipes/templates/scripts/fetch_source.sh <port>
docker run --rm -it -v "$PWD":/workspace -w /workspace -e HOME=/tmp --user $(id -u):$(id -g) \
  ghcr.io/monkeyx-net/portmaster-build-templates/portmaster-builder:x86_64-latest \
  bash -c "source recipes/ports/<port>/build.sh <port> '<port_build>' <exe> x86_64"
```

On an x86_64 host the `aarch64-latest` image needs qemu binfmt (`docker run --platform linux/arm64 …`) and is slow.
