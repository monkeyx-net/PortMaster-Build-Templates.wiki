Welcome to the PortMaster-Build-Templates wiki!

# Intro

This wiki is dedicated to explain how to build x86_64 and aarch64 games/ports for [PortMaster](https://portmaster.games/) using GitHub Actions.

   ## Why

Ports are built using Github Actions to produce binaries for aarch64/arm64 and x86_64.Using Github actions allows leveraging Github runners to compile and produce the ports on both architectures and builds them in parallel. 

   ## Advantages

   * Building in parallel, 
   * Unified build scriot
   * Build fully logged
   * Access to port json
   * Creates individual binaries and full PortMaster build

The github actions are being used to creat the binaries and meta data for PortMaster.

One advantage of this approach is that ports can be produced on a much wider variety of machines without having to leverage virtual machines or docker images to create binaries of aarch64 on an x86_64 device or vice versa on aarch64 device.

All builds are fully logged which actually helps troubleshooting the build process.