# Bentley's Fast Food & Useful Stuff — Legacy Complete Build

<p align="center">
  <img src="https://img.shields.io/badge/BentleyPlayz-Creator-8B5CF6?style=for-the-badge" alt="BentleyPlayz Creator" />
  <img src="https://img.shields.io/badge/Stardew%20Valley-1.6-2EA44F?style=for-the-badge" alt="Stardew Valley 1.6" />
  <img src="https://img.shields.io/badge/SMAPI-4.x-2563EB?style=for-the-badge" alt="SMAPI 4.x" />
  <img src="https://img.shields.io/github/actions/workflow/status/bentleyplayz59-creator/Bentleys_FastFoodUsefulStuff_3_14_0/build.yml?branch=main&style=for-the-badge&label=build" alt="Build status" />
</p>

<p align="center">
  <a href="https://nightly.link/bentleyplayz59-creator/Bentleys_FastFoodUsefulStuff_3_14_0/workflows/build/main/BentleysFastFood-Complete.zip"><img src="https://img.shields.io/badge/DOWNLOAD-Latest%20Build-16A34A?style=for-the-badge&logo=githubactions" alt="Download latest complete build artifact" /></a>
  <a href="https://github.com/bentleyplayz59-creator/Bentleys_FastFoodUsefulStuff_3_14_0/releases"><img src="https://img.shields.io/badge/RELEASES-GitHub-7C3AED?style=for-the-badge&logo=github" alt="GitHub Releases" /></a>
  <a href="https://discord.gg/g88sJZpdq9">Discord Support</a>
</p>

This repository preserves the 3.14.0-era complete Bentley's Fast Food & Useful Stuff build. It is a legacy project; use the newer maintained Bentley's Fast Food repository for current development unless you specifically need this historical package.

## Build contents

The workflow builds the kiosk component and assembles the complete mod folder, including the original Code and Content components. It verifies the expected manifests and DLLs, checks that the original DLLs remain byte-identical, and creates BentleysFastFood_Complete.zip.

## Download and install

1. Select **Download Latest Build** above, or use the GitHub Releases page.
2. Extract the ZIP into the Stardew Valley Mods directory.
3. Keep the included BentleyPlayz FastFoodUsefulStuff folder intact; do not flatten its contents.
4. Launch the game through SMAPI.

The archive is packaged with the mod folder at its root. Do not place the ZIP itself inside Mods.

## Build and releases

GitHub Actions creates the complete ZIP as an Actions artifact on successful builds. Pushing a version tag matching v* publishes the complete installable ZIP as a GitHub Release asset.

## Support

For help, join the [BentleyPlayz Discord Support Server](https://discord.gg/g88sJZpdq9). Include your game version, SMAPI version, and SMAPI log when reporting an issue.
