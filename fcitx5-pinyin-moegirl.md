[English version](#en)

构建状态：![字典构建](https://github.com/outloudvi/mw2fcitx/workflows/Build%20dictionary/badge.svg)

关于萌娘百科 (zh.moegirl.org.cn) 字典构建的流程，请参阅[`pkg-moegirl`](https://github.com/outloudvi/mw2fcitx/tree/pkg-moegirl)分支。

## 额外字典

我们使用 [utils/pagelink.ext.py](https://github.com/outloudvi/mw2fcitx/blob/9c39b72dab1ac53ec53ec53eca106badf3d36f36fld1658abe58abe58abe5/utils/pagelink.ext.py) 扩展了字典内容：

* [extras/pcr.txt](https://github.com/outloudvi/mw2fcitx/commit/86d1313fe148907c0280de80de8be14c53fcc8a9346a) - 来自 [Template:公主连结Re:Dive/登场人物](https://zh.moegirl.org.cn/Template:公主连结Re:Dive/登场人物)
  * `python utils/pagelink.ext.py https://zh.moegirl.org.cn/api.php Template:公主连结Re:Dive/登场人物`

## 发布

-  **每月9日**左右更新 - 由于 zh.moegirl.org.cn 的 API 限制，自动更新 pipeline 处于暂停状态（[#13](https://github.com/outloudvi/mw2fcitx/sissues/13)）
- 在这里[下载字典最新版本](https://github.com/outloudvi/mw2fcitx/releases/latest)，包括适用于 fcitx5 的字典文件、适用于 RIME 的字典文件，及为 Arch Linux 用户设计的预构建包

## 各发行版的构建

> [!NOTE]
>
> 这些软件包是由相应发行版库的打包者构建。在个别情况下，我们无法解决与这些软件包有关的问题。

软件包版本状态（请注意：图中的发行版列表并不完整）：

| fcitx5 版本 | RIME 版本 |
|------------|-----------|
| [![Packaging status](https://repology.org/badge/vertical-allrepos/fcitx5-pinyin-moegirl.svg)](https://repology.org/project/fcitx5-pinyin-moegirl/versions) | [![Packaging status](https://repology.org/badge/vertical-allrepos/rime-pinyin-moegirl.svg)](https://repology.org/project/rime-pinyin-moegirl/versions) |


### plum（东风破） / rime-install

```sh
rime-install outloudvi/mw2fcitx@pkg-moegirl
```

### Arch Linux（通过 AUR 或 archlinuxcn 源）

感谢 Bryanliang、DeepChirp 和 Ryosuke，此字典可在 AUR 上获取： [`fcitx5-pinyin-moegirl`](https://aur.archlinux.org/packages/fcitx5-pinyin-moegirl) 及 [`rime-pinyin-moegirl`](https://aur.archlinux.org/packages/rime-pinyin-moegirl)。

感谢 [@imlonghao](https://github.com/imlonghao)（[archlinuxcn/repo@6ca3779](https://github.com/archlinuxcn/repo/commit/6ca3779c99fc1115dc1e9b1cfdf9ffbc67825b96)），此字典可在 [archlinuxcn](https://github.com/archlinuxcn/repo) 源获取。

安装步骤（通过 archlinuxcn ）：

1. [将 `archlinuxcn` 源添加到您的 `pacman.conf`](https://www.archlinuxcn.org/archlinux-cn-repo-and-mirror/)。
2. 运行安装命令：

``` sh
sudo pacman -S fcitx5-pinyin-moegirl
# sudo pacman -S rime-pinyin-moegirl # 对于 RIME
```

3. （对于 RIME）将此字典添加到您的配置中。

### AOSC

感谢 [@eatradish](https://github.com/eatradish)（[AOSC-Dev/aosc-os-abbs@4f4c619](https://github.com/AOSC-Dev/aosc-os-abbs/commit/4f4c619832569b2d999e37ef908bda991af16c86#diff-22682fd6b162c8861acf1fb62720b116)），此字典可在 AOSC 官方源获取。

安装步骤：

1. 运行安装命令（亦可用 `apt` 替代 `oma`）：

``` sh
sudo oma install fcitx5-pinyin-moegirl
# sudo oma install rime-pinyin-moegirl # 对于 RIME
```

2. （对于 RIME）将此字典添加到您的配置中。

### NixOS （仅 fcitx5）

感谢 [@Guanran928](https://github.com/Guanran928)（[NixOS/nixpkgs@74bc509](https://github.com/NixOS/nixpkgs/commit/74bc5097dd56009a06621a604084b236ee8d58e0)），此字典可在 Nixpkgs stable/unstable 源获取。

安装步骤：[参见 NixOS wiki](https://nixos.wiki/wiki/Nix_package_manager).

包名为 `fcitx5-pinyin-moegirl`。

### gentoo（透过 gentoo-zh overlay，仅 fcitx5）

感谢 gentoo-zh 的维护者，此字典可在 gentoo-zh overlay 获取。

安装步骤：（我对 Gentoo 了解浅薄；如果您需要安装此软件包，您一定比我更了解 Gentoo）

包名为 [`fcitx-pinyin-moegirl`](https://gpo.zugaina.org/app-dicts/fcitx-pinyin-moegirl) 或 [`fcitx-pinyin-moegirl-bin`](https://gpo.zugaina.org/app-dicts/fcitx-pinyin-moegirl-bin)。

### 我的发行版未列出！

1. [下载最新版本](https://github.com/outloudvi/mw2fcitx/releases/latest)
2. 将其复制到 `/usr/share/fcitx5/pinyin/dictionaries/` （对于 fcitx5）或 `/usr/share/rime-data/` （对于 RIME）。
3. （对于 RIME）将此字典添加到您的配置中。

---

<h1 id="en"></h1>

Build status: ![Build dictionary](https://github.com/outloudvi/mw2fcitx/workflows/Build%20dictionary/badge.svg)

See [`pkg-moegirl`](https://github.com/outloudvi/mw2fcitx/tree/pkg-moegirl) branch for the process of building the dictionary of zh.moegirl.org.cn.

## Extra dictionaries

With [utils/pagelink.ext.py](https://github.com/outloudvi/mw2fcitx/blob/9c39b72dab1ac53eca106badf3d36ffd1658abe5/utils/pagelink.ext.py), we extended the dictionary further:

* [extras/pcr.txt](https://github.com/outloudvi/mw2fcitx/commit/86d1313fe148907c0280de8be14c53fcc8a9346a) - via [Template:公主连结Re:Dive/登场人物](https://zh.moegirl.org.cn/Template:公主连结Re:Dive/登场人物)
  * `python utils/pagelink.ext.py https://zh.moegirl.org.cn/api.php Template:公主连结Re:Dive/登场人物`

## Releases

- **Update monthly on around 9th** - automatic pipeline paused due to API restrictions of zh.moegirl.org.cn ([#13](https://github.com/outloudvi/mw2fcitx/issues/13))
- [Download the latest version](https://github.com/outloudvi/mw2fcitx/releases/latest) for fcitx5 dictionary file, RIME dictionary file, or pre-built packages for Arch Linux users

## Per-distro builds

> [!NOTE]
>
> These packages are built by packagers of the corresponding repository. In some rare cases, we are unable to fix issues related to these packages. 

Package version status (note: distro list in the image is not complete):

| fcitx5 format | RIME format |
|------------|-----------|
| [![Packaging status](https://repology.org/badge/vertical-allrepos/fcitx5-pinyin-moegirl.svg)](https://repology.org/project/fcitx5-pinyin-moegirl/versions) | [![Packaging status](https://repology.org/badge/vertical-allrepos/rime-pinyin-moegirl.svg)](https://repology.org/project/rime-pinyin-moegirl/versions) |


### plum (東風破) / rime-install

```sh
rime-install outloudvi/mw2fcitx@pkg-moegirl
```

### Arch Linux (via AUR or archlinuxcn)

Thanks to BryanLiang, DeepChirp and ryosuke, this dictionary is available on AUR: [`fcitx5-pinyin-moegirl`](https://aur.archlinux.org/packages/fcitx5-pinyin-moegirl) and [`rime-pinyin-moegirl`](https://aur.archlinux.org/packages/rime-pinyin-moegirl).

Thanks to [@imlonghao](https://github.com/imlonghao) ([archlinuxcn/repo@6ca3779](https://github.com/archlinuxcn/repo/commit/6ca3779c99fc1115dc1e9b1cfdf9ffbc67825b96)), this dictionary is available packaged at the [archlinuxcn](https://github.com/archlinuxcn/repo) repository.

Installation steps (via archlinuxcn):

1. [Add `archlinuxcn` repo to your `pacman.conf`](https://github.com/archlinuxcn/repo/?tab=readme-ov-file).
2. Run the installation command:

``` sh
sudo pacman -S fcitx5-pinyin-moegirl
# sudo pacman -S rime-pinyin-moegirl # for RIME
```

3. (for RIME) Add this dictionary to your config.

### AOSC

Thanks to [@eatradish](https://github.com/eatradish) ([AOSC-Dev/aosc-os-abbs@4f4c619](https://github.com/AOSC-Dev/aosc-os-abbs/commit/4f4c619832569b2d999e37ef908bda991af16c86#diff-22682fd6b162c8861acf1fb62720b116)), this dictionary is available packaged at the official AOSC repository.

Installation steps:

1. Run the installation command (you may also replace `oma` with `apt`):

``` sh
sudo oma install fcitx5-pinyin-moegirl
# sudo oma install rime-pinyin-moegirl # for RIME
```

2. (for RIME) Add this dictionary to your config.

### NixOS (fcitx5 only)

Thanks to [@Guanran928](https://github.com/Guanran928) ([NixOS/nixpkgs@74bc509](https://github.com/NixOS/nixpkgs/commit/74bc5097dd56009a06621a604084b236ee8d58e0)), this dictionary is available at the Nixpkgs stable/unstable repository.

Installation steps: [see NixOS wiki](https://nixos.wiki/wiki/Nix_package_manager).

The package name is `fcitx5-pinyin-moegirl`.

### Gentoo (fcitx5 only, via gentoo-zh overlay)

Thanks to gentoo-zh maintainers, this dictionary is available at the gentoo-zh overlay.

Installation steps: (I don't know much about Gentoo - if you need this, you must know much more than me on Gentoo :D)

The package name is [`fcitx-pinyin-moegirl`](https://gpo.zugaina.org/app-dicts/fcitx-pinyin-moegirl) or [`fcitx-pinyin-moegirl-bin`](https://gpo.zugaina.org/app-dicts/fcitx-pinyin-moegirl-bin).

### My distro is not listed!

1. [Download the latest version](https://github.com/outloudvi/mw2fcitx/releases/latest) of `moegirl.dict` (for fcitx5) / `moegirl.dict.yaml` (for RIME) from releases.
2. Copy it to `/usr/share/fcitx5/pinyin/dictionaries/` (for fcitx5) / `/usr/share/rime-data/` (for RIME).
3. (for RIME) Add this dictionary to your config.