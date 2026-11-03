# PortMaster-Build-Templates

This repo builds [PortMaster](https://portmaster.games/) ports for **aarch64** and **x86_64** with GitHub Actions, and keeps the metadata and assets for each port. Finished ports are submitted to [PortMaster-New](https://github.com/PortsMaster/PortMaster-New).

## Why build with GitHub Actions

* Any PC with git and a browser will do. You don't need a VM, cross-compiler or local Docker.
* aarch64 and x86_64 build in parallel on native GitHub runners, using the same `build.sh` for both.
* The aarch64 builder is Ubuntu 20.04 (glibc 2.31), so binaries run on older CFWs.
* Every build is logged, checked (`check_port.sh`), zipped and published as a GitHub release.
* A daily job watches upstream repos and updates the recipes when a new release or commit appears.

## Pages

| Page | What it covers |
|---|---|
| [Quick Start](Quick-Start) | Adding a port from start to finish |
| [Repo Layout](Repo-Layout) | Where the files live and how the names fit together |
| [Recipe Format](Recipe-Format) | Every field in `recipe.json` |
| [Build Script](Build-Script) | Writing `recipes/ports/<port>/build.sh` |
| [Workflows](Workflows) | Build Recipe, Check Recipe Updates, Sync Recipe List |
| [Scripts Reference](Scripts-Reference) | Usage, inputs and outputs of every script in `recipes/templates/scripts/` |
| [Launcher Scripts](Launcher-Scripts) | The `.sh` launcher, the PortMaster rules, and the shared includes (`swap.txt`, the Love2D settings launcher) |
| [Controls Images](Controls-Images) | Generating a controls image from the README and `.gptk` |
| [Screenshots and Covers](Screenshots-and-Covers) | Xvfb capture, placeholders, device screenshots |
| [Testing](Testing) | `check_port.sh`, `test_port.sh` on real devices, the PR report |
| [Example Port](ExamplePort) | Worked example: Manic Miner |
| [Build Flow](PortMaster-Automated-Build-System) | Flowchart of the whole process |

## The short version

```text
recipes/new_recipe.sh                       scaffold recipe + port folder
  -> commit + push                          Sync Recipe List adds it to the build dropdown
  -> Check Recipe Updates (Actions)         fills port_version / port_checksum / port_download
  -> Build Recipe (Actions, pick the port)  builds both arches, checks, zips, releases
  -> test_port.sh <port>                    run it on real devices, get report.md
  -> PR to PortMaster-New                   paste report.md
```

> PortMaster-New reviewers reject verbose, badly built AI-generated ports without discussion. Read their [AGENTS.md](https://github.com/PortsMaster/PortMaster-New/blob/main/AGENTS.md) and the repo's `CLAUDE.md` before submitting.
