# Code signing policy

**Status:** PortHub releases are **not code-signed yet**. We plan to apply to the SignPath Foundation program for open source projects. No application has been accepted, and SignPath does not sign any PortHub file today.

If the application is accepted, signed releases will carry this notice:

> Free code signing provided by SignPath.io, certificate by SignPath Foundation

## What gets signed

- Only PortHub's own installers and binaries, built from this repository by GitHub Actions from a tagged commit (see [`release.yml`](../.github/workflows/release.yml)).
- Port builds that PortHub downloads are not signed or modified by PortHub. They come from each port's official GitHub Releases.
- Every signing request needs manual approval.

## Team roles

PortHub currently has one maintainer, [@DrummingBird1](https://github.com/DrummingBird1), who holds all roles:

| Role      | Meaning                                  | Member                                             |
| --------- | ---------------------------------------- | -------------------------------------------------- |
| Authors   | May change the source                    | [@DrummingBird1](https://github.com/DrummingBird1) |
| Reviewers | Review every change from other people    | [@DrummingBird1](https://github.com/DrummingBird1) |
| Approvers | Approve each release before it is signed | [@DrummingBird1](https://github.com/DrummingBird1) |

## Privacy

PortHub has no telemetry and no accounts, and your ROM never leaves your computer. It connects to the network only to GitHub (`api.github.com` and GitHub's download hosts):

- when you install a port or check for updates;
- at startup, to check installed ports for updates. This is on by default and you can turn it off in Settings.

Third parties involved: [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) serves the release data and downloads. On Windows the user interface runs on Microsoft Edge WebView2, which the installer may download from Microsoft if it is missing ([Microsoft privacy statement](https://privacy.microsoft.com/privacystatement)). The ports you install are separate programs with their own behavior.

## Changes to your system and uninstalling

- PortHub installs ports only when you ask. "Add to Steam" changes Steam's `shortcuts.vdf` only when you click it, and backs the file up first.
- Uninstall a port from its game page. Uninstall PortHub from Windows Settings, or remove the `.deb` package or AppImage on Linux.
