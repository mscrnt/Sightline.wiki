# Getting Started

Sightline v0.6.1 runs on 64-bit Windows 10 or 11. You need your own compatible GoldenEye 007 (USA) `.z64` game file. Sightline does not include the game or optional artwork. [[ROM Setup|ROM-Setup]] lists the supported file and its checksum.

## Install Sightline

1. Download `Sightline-v0.6.1-setup.exe` from the [current release](https://github.com/mscrnt/Sightline/releases/tag/v0.6.1).
2. Run setup and point it to your game file. Leave the file where it is, or choose to copy or move it into Sightline. Setup checks a moved copy before removing the original.
3. Choose optional Community HD or XBLA artwork if you have the required source. Community HD is fetched from its maintainers; XBLA requires your own remaster archive. You can skip both and play with Original.
4. Start Sightline from its installed shortcut. The Sightline Launcher lets you choose display and starting options. Checking for updates is optional.

Updates currently download and verify the full signed installer. Saves and settings are kept when you update.

## Play without installing

Download `Sightline-v0.6.1-win64-portable.zip` from the same release page, extract the whole ZIP, and double-click `Sightline.exe`. The included `README.txt` covers ROM placement and optional artwork preparation. Portable saves and settings stay in `player-data` inside the extracted folder. This copy does not update itself. For a later release, extract the new ZIP to a new folder and copy `player-data` into it, as its `README.txt` explains.

The plain `Sightline-v0.6.1-win64.zip` is for advanced setups. Extract it and double-click `Sightline.cmd`. It asks for your `.z64` file if it cannot find one and remembers the path. Its saves and settings live under `%LOCALAPPDATA%\sightline`. The older 32-bit v0.5.0 packages remain on their historical release page.

For the three downloads and their SHA-256 files, see [[Releases]]. For controls, presentation and settings, see [[Running the Game|Running-the-Game]].

## Build from source

The [public README](https://github.com/mscrnt/Sightline/blob/master/readme.md) and [[Building]] cover the developer toolchain. Building is not needed to play a release.
