# Amind — installers and updates

Amind is a personal AI assistant that runs entirely on your own computer: nothing you write or share leaves it.

This repository holds only the **Windows installers** and the **update feed** used by the app. The source code is not published here.

## Install

Download `Amind_<version>_x64-setup.exe` from the [latest release](https://github.com/Heney01/amind-releases/releases/latest) and run it. It installs for your account only (no administrator rights needed).

The installer is not code-signed yet: Windows SmartScreen may show "Windows protected your PC". Choose **More info**, then **Run anyway**.

## Updates

The app checks `releases/latest/download/latest.json` and installs new versions when it is closed. Every update is signed; the app refuses any file not signed with its key, and goes back to the previous version by itself if a new one does not start.
