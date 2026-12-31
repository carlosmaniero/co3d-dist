# co3d Distribution

This repository hosts binary releases for [co3d](https://git.maniero.me/co3d) (Linux, macOS, and Windows).

Source code is maintained at <https://git.maniero.me/co3d>.

## Creating a Release

1. Tag and push the release in the source repo (`co3d`), e.g. `v0.1.0`.
2. In this repository, go to **Releases → Draft a new release**, use the same tag name, and publish.
3. GitHub Actions will clone `https://git.maniero.me/co3d` at that tag, build Linux (`.AppImage`, `.deb`), macOS (`.dmg`, `.zip`), and Windows (`.exe`, `.zip`) artifacts, and attach them to the release.
