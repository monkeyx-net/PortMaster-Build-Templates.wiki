# Working Example

## Recipe File Creation

Manic Miner is an existing port but does not have a recipe file. So if we create a recipe it will become part of the auto update process if a new release is detected.
```bash
cd recipes
./new_recipe.sh


*******************************************
* Welcome to the PortMaster recipe system *
*******************************************


This script should be run from the recipes folder to ensure correct paths are used. 


Enter port name or part port name: Manic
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

## Recipe File
This creates recipes/ports/manicminer/recipe.json
port_checksum, port_download and port_version will be filled in by [this task.](https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/check_recipe_updates.yml) Which will also download the latest release of source code and latest port file. 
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
    "port_download": "",
    "port_version": ""
  }
}
```
## Build File Creation
and creates the following build file. As this is a simple build. The port_build make command is all that is needed to build the port.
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

Once the [Check Recipe Update](https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/check_recipe_updates.yml) has run as this is a new recipe it will have downloaded the source and port file to new_ports/manicminer

## Build the port

[Portmaster - Build Recipe v01](https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/build_recipe.yml)

![Run Action](images/run_action.png)

Pick `manicminer` in the **Select port** dropdown. The port appears there after the recipe is pushed to `main` (the Sync Recipe List workflow adds it), and the screenshots below show an older version of the form.

Run workflow

![Workflow](images/worflow.png)


Creates x86_64 and aarch64 binaries and 

![Workflow Result](images/workflow_result.png)

The build commits the binaries and `version.json` back to `new_ports/manicminer/`, publishes `manicminer.zip` as release `manicminer-<version>`, and attaches it to the run as the `manicminer-portmaster` artifact. Test it on devices with `recipes/templates/scripts/test_port.sh manicminer` (see [Testing](Testing)).
