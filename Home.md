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
   
   ## First Step
   
   * Create clone/fork of the repo that you want to port.
   * cd into the cloned repo folder.
   * Download the latest meta folder from the [PortMaster Template Repo.](https://github.com/monkeyx-net/PortMaster-Build-Templates)
   ```
    curl -L https://codeload.github.com/monkeyx-net/PortMaster-Build-Templates/tar.gz/main | tar -xz --strip=1 PortMaster-Build-Templates-main/latest 
   ```
   * After completing this step check the folder latest in the repo:-
   
```
      latest/
      ├── shamogu
      │   ├── cover.png
      │   ├── gameinfo.xml
      │   ├── port.json
      │   ├── screenshot.png
      │   ├── shamogu.gptk
      │   ├── shamogu_LICENSE.txt
      │   └── shamogu.md
      └── Shamogu.sh
```
   * The first file to edit should be the `latest/shamogu/port.json` file.
   * Minimum changes required to build the port. See items highlighted below which are required by the GitHub actions yaml file. 
     * "name" : "**shamogu.zip**" (Change to your bash script name)
     * "items" : [
         "**Shamogu.sh**", (Change to your bash script name)
         "**shamogu**" (Change to your bash script name)
    ]
     * "title": "**Shamogu**"
   * Rename the Shamogu.sh file in the latest folder to name you want to give in the ports. 
   * Rename port folder within the latest folder to match what you will set in port.json
   * Only the minumum information is set here to build the port for initil testing. 
   * See the PortMaster [packaging](https://portmaster.games/packaging.html) docs for further information.

## Second Step

   * Download latest GitHub action file.
```
curl -L https://codeload.github.com/monkeyx-net/PortMaster-Build-Templates/tar.gz/main | tar -xz --strip=1 PortMaster-Build-Templates-main/.github
```
   
   * Should produce:-

```
    .github/
    └── workflows
        └── build.yml
```
   * Edit the `.github/workflows/build.yml` file.
   * Change env Vars GAME_EXE and PORT_FILE path
```
      name: Build Multi-Architecture for PortMaster

      on:
        push:
          branches: [ main ]
        pull_request:
          branches: [ main ]
        workflow_dispatch:

      env:
        GO_VERSION: 1.23
        SDL_VERSION: 2.30.2
        GAME_EXE: "shamogu"
        PORT_FILE: "latest/shamogu/port.json"
```
    * Check folder for GAME_EXE after build
```
  - name: Strip and package binary
        run: |
          GAME_EXE="${{ steps.parse-json.outputs.game_exe }}"
          GAME_FOLDER="${{ steps.parse-json.outputs.game_folder }}"
          mkdir -p dist
          cp ${GAME_EXE} dist/${GAME_EXE}-${{ matrix.arch }}
          strip dist/${GAME_EXE}-${{ matrix.arch }} || true
          tar -czf ${GAME_FOLDER}-linux-${{ matrix.arch }}.tar.gz -C dist ${GAME_EXE}-${{ matrix.arch }}
          ls -lh *.tar.gz
```
    * Check need libs/packages for the build add new packages/libs after jq 
```
 - name: Install dependencies and Go
        run: |
          sudo add-apt-repository -y ppa:longsleep/golang-backports
          sudo apt-get update
          sudo apt-get install -y build-essential cmake pkg-config wget tar golang-go \
            libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev \
            libsdl1.2-dev libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev \
            libpipewire-0.3-dev libfuse2 appstream make patchelf jq ldc dub \
            pkgconf liballegro5-dev liballegro-acodec5-dev liballegro-audio5-dev \
            liballegro-image5-dev liballegro-ttf5-dev libenet-dev

          echo "GOROOT=$(go env GOROOT)" >> $GITHUB_ENV
          echo "$(go env GOROOT)/bin" >> $GITHUB_PATH

```
    
    * Check build command and change to buid commands as specified.
```
     - name: Build binary
        run: |
          make
```
    * Add data files/folders for levels etc to /latest/portfolder/
