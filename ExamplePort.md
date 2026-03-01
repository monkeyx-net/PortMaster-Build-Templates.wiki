# Working Example

## Recipe File

Manic Miner is an existing port bit does not have a recipe file. 
```bash
cd recipes
./new_recipe.sh


*******************************************
* Welcome to the PortMaster recipe system *
*******************************************


This script should be run from the recipes folder to ensure correct paths are used. 


Enter port name or part name: Manic
Available ports with Manic in the title:
1 Manic Miner
2 Multi Player Manic Miner
Enter choice: 1
Enter port executable name: manicminer
Enter build command(s): make
Enter Project and Repo Name ie HarbourMasters/Shipwright do not include https://github.com/
Enter URL for code: fawtytoo/ManicMiner
Now processing: Manic Miner
```

This creates recipes/ports/manicminer/recipe.json
port_checksum and port_version will be created by [this task.](https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/check_recipe_updates.yml) Which will also download the latest release of source code and latest port file. 
```json
{
  "recipe_version": 1,
  "name": "manicminer.zip",
  "port_json": "new_ports/manicminer/manicminer/manicminer/port.json",
  "source": {
    "date_updated": "2026-03-01",
    "port_exe": "manicminer",
    "port_build": "make",
    "port_checksum": "",
    "port_url": "fawtytoo/ManicMiner",
    "port_version": ""
  }
}
```
and create the following build file.
```bash
#!/bin/bash

set -e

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

Once the [Check Recipe Update](https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/check_recipe_updates.yml) has run as this was anew recipe it will have download the source and port file to new_ports/manicminer

