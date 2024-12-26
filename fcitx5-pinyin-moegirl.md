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

### plum (東風破) / rime-install

```sh
rime-install outloudvi/mw2fcitx@pkg-moegirl
```

### Arch Linux (via AUR or archlinuxcn)

Thanks to BryanLiang, DeepChirp and ryosuke, this dictionary is available on AUR: [`fcitx5-pinyin-moegirl`](https://aur.archlinux.org/packages/fcitx5-pinyin-moegirl) and [`rime-pinyin-moegirl`](https://aur.archlinux.org/packages/rime-pinyin-moegirl).

Thanks to [@imlonghao](https://github.com/imlonghao) ([archlinuxcn/repo@6ca3779](https://github.com/archlinuxcn/repo/commit/6ca3779c99fc1115dc1e9b1cfdf9ffbc67825b96)), this dictionary is available packaged at the [archlinuxcn](https://github.com/archlinuxcn/repo) repository.

Installation steps (via archlinuxcn):

1. Add `archlinuxcn` repo to your `pacman.conf`.
2. Run the installation command:

``` sh
sudo pacman -S fcitx5-pinyin-moegirl
# sudo apt install rime-pinyin-moegirl # for RIME
```

3. (for RIME) Add this dictionary to your config.

### AOSC

Thanks to [@eatradish](https://github.com/eatradish) ([AOSC-Dev/aosc-os-abbs@4f4c619](https://github.com/AOSC-Dev/aosc-os-abbs/commit/4f4c619832569b2d999e37ef908bda991af16c86#diff-22682fd6b162c8861acf1fb62720b116)), this dictionary is available packaged at the official AOSC repository.

Installation steps:

1. Run the installation command:

``` sh
sudo apt install fcitx5-pinyin-moegirl
# sudo apt install rime-pinyin-moegirl # for RIME
```

2. (for RIME) Add this dictionary to your config.

### NixOS (fcitx5 only)

Thanks to [@Guanran928](https://github.com/Guanran928) ([NixOS/nixpkgs@74bc509](https://github.com/NixOS/nixpkgs/commit/74bc5097dd56009a06621a604084b236ee8d58e0)), this dictionary is available at the Nix repository.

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