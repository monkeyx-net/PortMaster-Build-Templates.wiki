Welcome to the PortMaster-Build-Templates wiki!

# Intro

This wiki is dedicated to explain how to build x86_64 and aarch64 games/ports for [PortMaster](https://portmaster.games/) using GitHub Actions.

   ## Why

Ports are built using Github Actions to produce binaries for aarch64/arm64 and x86_64.Using Github actions allows leveraging Github runners to compile and produce the ports on both architectures and builds them in parallel. 

   * Use alomost any PC/device with git/browser installed for doing ports
   * No need for a VM. 
   * All operating systen and library files etc are pulled via GitHub Actions
   * Does not clutter up your system with build files, libraries etc
   * Building aarch64 and x86_64 binaries in parallel 
   * Unified build script for x86_64 and aarch64
   * Build fully logged and documented
   * Access to port json
   * Automates parts of the PortMaster build by referencing the port.json file.

# How does it work
   
   ## Steps required
   
   * Create a clone/fork of the repo.
   * Download the latest meta folder from the [PortMaster Template Repo.](https://github.com/monkeyx-net/PortMaster-Build-Templates)
   ```
   curl -L https://codeload.github.com/monkeyx-net/PortMaster-Build-Templates/tar.gz/main | tar -xz --strip=1 PortMaster-Build-Templates-main/latest 
   ```
   
   * After completing this step check the folder latest in the repo.
   * Items needed before PR submitted. Can also use this [Portmaster tool](https://portmaster.games/port-json.html) to create a port.json file.
     * "name" : zip file. This is what GitHub action will used to package the final zip file.
     * "items" : [
         "bash file to start the port.",
         "port folder that will hold binaries and game data"
    ]
     * "title": "Game name"
     * "    
   ```yml
   {
    "version": 4,
    "name": "shamogu.zip",
    "items": [
        "Shamogu.sh",
        "shamogu"
    ],
  "items_opt": [],
   "attr": {
    "title": "Shamogu",
    "porter": [
      "monkeyx-net"
    ],
    "desc": "Shamogu is a coffee-break roguelike game with a focus on tactical movement and careful timing of totemic spirit invocation and comestible consumption. Visibility and noise stealth mechanics also play an important role.",
    "desc_md": null,
    "inst": "ready to run",
    "inst_md": null,
    "genres": [
      "other"
    ],
    "image": null,
    "rtr": true,
    "exp": false,
    "runtime": [],
    "store": [],
    "availability": "full",
    "reqs": [],
    "arch": [
      "aarch64",
      "x86_64"
    ],
    "min_glibc": ""
    }
}

   
   
   * Edit the port.json file. or create your own here.
     * Update the fields Shamonu as an example
   * Check build/config for the port and any needed libs

   ## Download latest folder which is a holding folder for port info
   ```
   curl -L https://codeload.github.com/monkeyx-net/PortMaster-Build-Templates/tar.gz/main | tar -xz --strip=1 PortMaster-Build-Templates-main/.github
   ```
   
   ## Amend the port.json file.
   
   In this example a port called Shamogu.
   ### Needed Items to change to ensure the port builds
   
```
   
