# EMCOM-GoBox

EMCOM-GoBox is a free, offline emergency communications (emcomm) suite for ham radio operators on Windows 11. One installer sets up a dashboard and the free ham radio programs it runs: rig control, digital modes, FT8, JS8Call, packet and APRS, and Winlink. You control all of them from one dashboard, so you don't have to hunt down each download or remember which program does what. Once it's set up, the PC works with no internet.

Website and manual: https://emcom-gobox.dirtymaxjack.com

This repository holds the installers. Download the newest one from [Releases](https://github.com/jberwin1/EMCOM-GoBox-releases/releases/latest).

## Install

1. Download `EMCOM-GoBox-Setup.exe` from the newest release.
2. Double-click it. There's nothing to type and no PowerShell to run.
3. If Windows says it protected your PC, choose **More info**, then **Run anyway**. The installer isn't code-signed yet, so Windows shows an "unknown publisher" warning.
4. Follow the setup pages. The website's manual covers first-time setup step by step.

You need Windows 11 (64-bit). Installing for all users, and JS8Call's own installer, ask Windows for administrator permission.

## License and source code

EMCOM-GoBox is free software under the GNU General Public License v3.0 (GPL-3.0). Each release includes:

- `EMCOM-GoBox-source.zip`: the source code of EMCOM-GoBox itself.
- `EMCOM-GoBox-bundled-sources.zip`: the source code of the programs the installer bundles. Each program keeps its own license.

If you share the installer, share the source zips with it.
