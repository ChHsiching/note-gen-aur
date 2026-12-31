# Maintaining note-gen on the AUR

[English README](README.md) · [简体中文](README.zh-CN.md) · [AUR package][aur] · [Workflow runs][actions]

This repository tracks [NoteGen releases][releases] and publishes the Arch Linux packaging files to the AUR. Users build the application locally. The AUR receives `PKGBUILD`, `.SRCINFO` and `note-gen.install`.

## How releases reach the AUR

1. [Check Upstream Updates][check] runs on an hourly schedule or by manual dispatch. It compares the latest upstream release tag (`note-gen-vX.Y.Z`) with `pkgver`. When the version changes, it updates `pkgver` and the source checksum, resets `pkgrel` to `1` and pushes `PKGBUILD` to `main`.
2. [Deploy to AUR][deploy] runs on pushes that change `PKGBUILD` on `main`, or by manual dispatch on `main`. It compares `PKGBUILD` with the AUR copy. An exact match skips the build and publication. For a change to the same upstream version, it increments the AUR's current `pkgrel`.
3. The deploy job builds the package as an unprivileged user in an Arch Linux container. On success it regenerates `.SRCINFO`, commits any metadata changes back to GitHub and pushes the packaging files to the AUR.

A change to `.SRCINFO` or `note-gen.install` alone does not trigger deployment. For an install script change, bump `pkgrel` in [`PKGBUILD`](PKGBUILD) and regenerate `.SRCINFO` in the same commit. Documentation changes need no release.

## Test a packaging change

Work in a fresh checkout as a regular user. Install the build tools once.

```sh
sudo pacman -S --needed base-devel git pacman-contrib
git clone https://github.com/ChHsiching/note-gen-aur.git
cd note-gen-aur
```

Edit `PKGBUILD` to match the change.

- For a **new upstream version**, verify the [release tag][releases], set `pkgver` to its numeric version and reset `pkgrel` to `1`. Review the source URL, then run `updpkgsums` to update the checksum in place.
- For a **packaging fix**, keep `pkgver` and increment `pkgrel` from the value published on the [AUR][aur].

Verify the source, build the package and regenerate the metadata.

```sh
makepkg --verifysource
makepkg -s
makepkg --printsrcinfo > .SRCINFO
git diff --check
git diff -- PKGBUILD .SRCINFO note-gen.install
```

Review the diff and commit the relevant packaging files. A push that changes `PKGBUILD` on `main` starts publication. Follow the [deployment run][deploy] through **Deploy to AUR**, then verify the version and description on the [package page][aur].

## Troubleshoot a release

If GitHub already has the new `pkgver`, the hourly check sees no version change. Retry the deployment after resolving the failure.

| Symptom | What to check |
| --- | --- |
| The upstream version is newer than `pkgver` | Check the [upstream tag][releases] and the latest [version check][check]. The workflow expects a three-part numeric version. |
| The build stops with `exit status 4` | Look for the first error in the failed build step. For Cargo timeouts, check the download host. The CI build uses crates.io and local builds keep upstream's mirror settings. |
| pnpm reports `ERR_PNPM_IGNORED_BUILDS` | Compare the blocked package and version with upstream's `pnpm.onlyBuiltDependencies` and the generated `pnpm-workspace.yaml`. Keep the frozen lockfile and review any new build scripts. |
| The build passed but the AUR is behind | Check the GitHub metadata commit and the AUR push separately. Compare the published `PKGBUILD` with `main` and check the [AUR history][history]. |

For a transient failure, open [Deploy to AUR][deploy], choose **Run workflow** and select `main`. If a packaging change is needed, push the corrected `PKGBUILD` to trigger a new run. After a successful push, check the [AUR package page][aur] and run `yay -Si --aur note-gen`. The AUR API can briefly return the previous version.

## Repository configuration

The [version check](.github/workflows/check-upstream.yml) and [deployment](.github/workflows/deploy-aur.yml) use two GitHub Actions repository secrets.

| Secret | Purpose |
| --- | --- |
| `GH_TOKEN` | Allows the workflows to push version and metadata commits. The version check's push must be able to [trigger the deployment workflow][triggers]. |
| `AUR_SSH_KEY` | Authenticates the AUR maintainer account for pushes to the `note-gen` package repository. |

[aur]: https://aur.archlinux.org/packages/note-gen
[history]: https://aur.archlinux.org/cgit/aur.git/log/?h=note-gen
[releases]: https://github.com/codexu/note-gen/releases
[actions]: https://github.com/ChHsiching/note-gen-aur/actions
[check]: https://github.com/ChHsiching/note-gen-aur/actions/workflows/check-upstream.yml
[deploy]: https://github.com/ChHsiching/note-gen-aur/actions/workflows/deploy-aur.yml
[triggers]: https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow
