# NoteGen for Arch Linux

[![AUR 版本][version-badge]][aur]
[![构建状态][build-badge]][builds]
[![NoteGen 许可证][license-badge]][license]

[English](README.md) · **简体中文** · [维护指南](MAINTAINING.md)

[NoteGen][upstream] 是一款本地优先的 Markdown 笔记应用。你可以随手收集零散信息，再用 AI 把它们整理成条理清晰的笔记。

本仓库维护 Arch Linux（`x86_64`）的 [`note-gen` AUR 包][aur]。安装时会在本机编译 NoteGen 源码。

## 安装

用 `yay` 或 `paru` 安装，以下两条命令任选其一。

```sh
yay -S note-gen
```

```sh
paru -S note-gen
```

<details>
<summary>用 makepkg 手动构建并安装</summary>

```sh
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/note-gen.git
cd note-gen
```

检查 `PKGBUILD` 和 `note-gen.install` 的内容，确认无误后以普通用户身份构建并安装。

```sh
makepkg -si
```

</details>

安装完成后，从应用菜单打开 **NoteGen**，或在终端运行 `note-gen`。

## 更新与反馈

GitHub Actions 每小时检查一次[上游发布记录][releases]。发现新版本后，[发布工作流][builds]会自动构建软件包，成功后再发布到 AUR。

- 编译或安装失败时，请[在本仓库反馈][issues]，附上软件包版本和日志中的第一条报错。
- 应用本身的问题和功能建议，请提交到 [NoteGen 上游仓库][app-issues]。

## 许可证

打包文件采用 MIT 许可证。NoteGen 应用采用 [GPL-3.0-only][license] 许可证。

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
