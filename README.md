# U-Said Scoop bucket

[![Tests](https://github.com/U-Said/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/U-Said/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/U-Said/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/U-Said/scoop-bucket/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for Windows apps published by U-Said.

| App | Description | Windows builds |
| --- | --- | --- |
| [dupanel](bucket/dupanel.json)<br><sub>Version 1.22</sub><!--v:dupanel--> | Dual-pane file manager with F3-F8 keyboard shortcuts ([dupanel.dev](https://dupanel.dev)) | x64, ARM64 |
| [noteforce](bucket/noteforce.json)<br><sub>Version 1.7.0</sub><!--v:noteforce--> | Colour notes and checklists with sync ([noteforce.app](https://noteforce.app)) | x64, ARM64 |

Scoop downloads the official zip from the GitHub release, checks its SHA-256 hash and adds a Start menu shortcut under "Scoop Apps". On Windows on ARM, Scoop picks the native ARM64 build.

## Add the bucket and install

```pwsh
scoop bucket add u-said https://github.com/U-Said/scoop-bucket
scoop install u-said/dupanel
scoop install u-said/noteforce
```

NoteForce needs the Microsoft Visual C++ Redistributable (x64 or ARM64). Most PCs already have it; if NoteForce does not start, install it from [Microsoft](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) or with `scoop bucket add extras` and `scoop install extras/vcredist2022`.

## Update and uninstall

```pwsh
scoop update dupanel
scoop uninstall dupanel        # keeps settings in ~\scoop\persist\dupanel
scoop uninstall -p dupanel     # also deletes the saved settings
```

Close the app before `scoop update` or `scoop uninstall`. Scoop skips apps that are still running.

## Where settings are kept

- DuPanel keeps `DuPanel.json` next to `DuPanel.exe`. Scoop copies this file to `~\scoop\persist\dupanel` before an update or uninstall and copies it back on install. DuPanel saves settings by writing a new file and renaming it, so the usual `persist` hard link would not keep them.
- NoteForce keeps notes and settings in `%APPDATA%\U-Said\NoteForce`, outside the Scoop folder. `scoop uninstall noteforce` does not delete them.

## Good to know

- DuPanel and NoteForce are not code-signed.
- DuPanel has no built-in updater. NoteForce shows when a new version is out. Update both with `scoop update`.
- `noteforce` follows the release marked "latest" on GitHub.

## Problems

- Problems with the manifest (download, hash, install): [open an issue here](https://github.com/U-Said/scoop-bucket/issues).
- Problems with DuPanel itself: [DuPanel issues](https://github.com/U-Said/DuPanel-releases/issues).
- Problems with NoteForce itself: [NoteForce issues](https://github.com/U-Said/NoteForce-releases/issues).

## For maintainers

- `.github/workflows/readme-versions.yml` writes the current version under each app name in this README (cells marked `<!--v:<app>-->`). It runs after manifest changes and every 4 hours.
- `.github/workflows/excavator.yml` runs every 4 hours. It checks for new versions and commits updated manifests with new URLs and hashes. Hashes come from the GitHub release asset digests.
- **DuPanel version rule.** Each OS has its own version line: Windows 1.xx, Android 2.xx, Linux 3.xx, macOS 4.xx. A release for another OS may also carry older Windows zips. So `checkver` does not use the latest release. It takes the first release in the GitHub API list (newest first, not a pre-release) whose tag is `v1.<n>` or `v1.<n>.<n>` and which has the asset `DuPanel-Windows.zip`. The Windows version is the number in that tag. Each Windows release therefore needs such a tag and both `DuPanel-Windows.zip` and `DuPanel-Windows-arm64.zip`. Scoop updates whenever the found version differs, even to a lower one, so an older `v1.<n>` release must not be deleted and created again.
- If release assets are replaced under the same tag, the pinned hash no longer matches. Open an issue titled `<app>@<version>: hash check failed`. The Issues workflow downloads the file again and commits the new hash to `main`; it opens a pull request only if the direct push is refused.
- Local checks need Scoop. Run `.\bin\checkver.ps1`, `.\bin\checkhashes.ps1` and `.\bin\formatjson.ps1`. Run `.\bin\test.ps1` with the Pester and BuildHelpers modules installed.

The manifests in this repository are released under the [Unlicense](LICENSE). DuPanel and NoteForce have their own terms ([dupanel.dev/terms](https://dupanel.dev/terms), [noteforce.app/terms](https://noteforce.app/terms)).
