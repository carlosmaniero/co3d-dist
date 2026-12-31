# co3d Distribution

This repository hosts binary releases for [co3d](https://git.maniero.me/co3d) (Linux, macOS, and Windows).

Source code is maintained at <https://git.maniero.me/co3d>.

## Installation

Download the latest release from the [Releases](https://github.com/carlosmaniero/co3d-dist/releases) page.

### Linux

* **Debian / Ubuntu (`.deb`):**
  ```bash
  curl -fLO https://github.com/carlosmaniero/co3d-dist/releases/latest/download/co3d-linux-x64.deb
  sudo apt install ./co3d-linux-x64.deb
  ```
* **AppImage (`.AppImage`):**
  ```bash
  curl -fLO https://github.com/carlosmaniero/co3d-dist/releases/latest/download/co3d-linux-x64.AppImage
  chmod +x co3d-linux-x64.AppImage
  ./co3d-linux-x64.AppImage
  ```

### macOS

1. Download the `.dmg` (or `.zip`) and drag `co3d.app` into `/Applications`.
2. Because the app is not notarized with an Apple Developer certificate, macOS Gatekeeper may block it with a *"damaged"* or *"unverified developer"* warning. Remove the quarantine attribute once:
   ```bash
   xattr -cr /Applications/co3d.app
   ```
3. Open `co3d` normally from Applications.

### Windows

* **Installer (`.exe`):** Run the installer. If Windows SmartScreen warns about an unrecognized app, click **More info → Run anyway**.
* **Portable (`.zip`):** Extract the archive and run `co3d.exe`.

## Creating a Release

1. Tag and push the release in the source repo (`co3d`), e.g. `make release VERSION=minor` followed by `git push origin HEAD v0.2.0`.
2. In this repository, go to **Releases → Draft a new release**, use the same tag name, and publish.
3. GitHub Actions will clone `https://git.maniero.me/co3d` at that tag, build Linux (`.AppImage`, `.deb`), macOS (`.dmg`, `.zip`), and Windows (`.exe`, `.zip`) artifacts, and attach them to the release.
