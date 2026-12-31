# NoteGen for Arch Linux

[![AUR version][version-badge]][aur]
[![Build status][build-badge]][builds]
[![NoteGen license][license-badge]][license]

**English** · [简体中文](README.zh-CN.md) · [Maintainer guide](MAINTAINING.md)

[NoteGen][upstream] is a local-first Markdown app that helps you collect scattered information and organize it into clear notes with AI.

This repository maintains the [`note-gen` AUR package][aur] for Arch Linux (`x86_64`). Installing it compiles NoteGen from source on your machine.

## Installation

Choose the command for your AUR helper.

```sh
yay -S note-gen
```

```sh
paru -S note-gen
```

<details>
<summary>Build manually with makepkg</summary>

```sh
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/note-gen.git
cd note-gen
```

Review `PKGBUILD` and `note-gen.install`, then run `makepkg` as a regular user.

```sh
makepkg -si
```

</details>

Launch **NoteGen** from your application menu or run `note-gen` in a terminal.

## Updates and support

GitHub Actions checks for [upstream releases][releases] every hour. The [release workflow][builds] publishes each update to the AUR once the build passes.

- For build or installation failures, [open a packaging issue][issues]. Include the package version and the first error in the build log.
- For application bugs and feature requests, use the [NoteGen issue tracker][app-issues].

## License

The packaging files use the MIT license. NoteGen is licensed under [GPL-3.0-only][license].

[aur]: https://aur.archlinux.org/packages/note-gen
[upstream]: https://github.com/codexu/note-gen
[releases]: https://github.com/codexu/note-gen/releases
[builds]: https://github.com/ChHsiching/note-gen-aur/actions/workflows/deploy-aur.yml
[issues]: https://github.com/ChHsiching/note-gen-aur/issues
[app-issues]: https://github.com/codexu/note-gen/issues
[license]: https://github.com/codexu/note-gen/blob/dev/LICENSE
[version-badge]: https://img.shields.io/aur/version/note-gen?label=AUR&logo=archlinux&logoColor=white
[build-badge]: https://img.shields.io/github/actions/workflow/status/ChHsiching/note-gen-aur/deploy-aur.yml?branch=main&label=build&logo=githubactions&logoColor=white
[license-badge]: https://img.shields.io/aur/license/note-gen?label=NoteGen%20license&color=007ec6
