# U-Said Scoop bucket

[![Tests](https://github.com/U-Said/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/U-Said/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/U-Said/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/U-Said/scoop-bucket/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for Windows apps published by U-Said.

| App | Description | Windows builds |
| --- | --- | --- |
| [dupanel](bucket/dupanel.json) | Dual-pane file manager with F3-F8 keyboard shortcuts ([dupanel.dev](https://dupanel.dev)) | x64, ARM64 |

DuPanel is portable: Scoop downloads the official zip from the GitHub release, checks its SHA-256 hash and adds a Start menu shortcut under "Scoop Apps". On Windows on ARM, Scoop picks the native ARM64 build.

## Add the bucket and install

```pwsh
scoop bucket add u-said https://github.com/U-Said/scoop-bucket
scoop install u-said/dupanel
```

## Update and uninstall

```pwsh
scoop update dupanel
scoop uninstall dupanel        # keeps settings in ~\scoop\persist\dupanel
scoop uninstall -p dupanel     # also deletes the saved settings
```

Close DuPanel before `scoop update` or `scoop uninstall`. Scoop skips apps that are still running.

## Where settings are kept

DuPanel keeps `DuPanel.json` next to `DuPanel.exe`. Scoop copies this file to `~\scoop\persist\dupanel` before an update or uninstall and copies it back on install. DuPanel saves settings by writing a new file and renaming it, so the usual `persist` hard link would not keep them.

## Good to know

- DuPanel is not code-signed.
- DuPanel has no built-in updater. Use `scoop update`.

## Problems

- Problems with the manifest (download, hash, install): [open an issue here](https://github.com/U-Said/scoop-bucket/issues).
- Problems with DuPanel itself: [DuPanel issues](https://github.com/U-Said/DuPanel-releases/issues).

## For maintainers

- `.github/workflows/excavator.yml` runs every 4 hours. It checks for new versions and commits updated manifests with new URLs and hashes. Hashes come from the GitHub release asset digests.
- **DuPanel version rule.** Each OS has its own version line: Windows 1.xx, Android 2.xx, Linux 3.xx, macOS 4.xx. A release for another OS may also carry older Windows zips. So `checkver` does not use the latest release. It takes the first release in the GitHub API list (newest first, not a pre-release) whose tag is `v1.<n>` or `v1.<n>.<n>` and which has the asset `DuPanel-Windows.zip`. The Windows version is the number in that tag. Each Windows release therefore needs such a tag and both `DuPanel-Windows.zip` and `DuPanel-Windows-arm64.zip`. Scoop updates whenever the found version differs, even to a lower one, so an older `v1.<n>` release must not be deleted and created again.
- If release assets are replaced under the same tag, the pinned hash no longer matches. Open an issue titled `<app>@<version>: hash check failed`. The Issues workflow downloads the file again and commits the new hash to `main`; it opens a pull request only if the direct push is refused.
- Local checks need Scoop. Run `.\bin\checkver.ps1`, `.\bin\checkhashes.ps1` and `.\bin\formatjson.ps1`. Run `.\bin\test.ps1` with the Pester and BuildHelpers modules installed.

The manifests in this repository are released under the [Unlicense](LICENSE). DuPanel itself is freeware with its own terms.
