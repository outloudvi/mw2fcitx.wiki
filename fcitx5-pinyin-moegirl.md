Build status: ![Build dictionary](https://github.com/outloudvi/mw2fcitx/workflows/Build%20dictionary/badge.svg)

See [`pkg-moegirl`](https://github.com/outloudvi/mw2fcitx/tree/pkg-moegirl) branch for the process of building the dictionary of moegirl.org.cn.

## Extra dictionaries

With [utils/pagelink.ext.py](https://github.com/outloudvi/mw2fcitx/blob/9c39b72dab1ac53eca106badf3d36ffd1658abe5/utils/pagelink.ext.py), we extended the dictionary further.

* [extras/pcr.txt](https://github.com/outloudvi/mw2fcitx/commit/86d1313fe148907c0280de8be14c53fcc8a9346a) - via [Template:公主连结Re:Dive/登场人物](https://zh.moegirl.org.cn/Template:公主连结Re:Dive/登场人物)
  * `python utils/pagelink.ext.py https://zh.moegirl.org.cn/api.php Template:公主连结Re:Dive/登场人物`

* [extras/idolypride.txt](https://github.com/outloudvi/mw2fcitx/commit/d8f78983538c4f6db0d5047ddef35fb466adea5c) - via [Template:IDOLY_PRIDE](https://zh.moegirl.org.cn/Template:IDOLY_PRIDE)

## Releases

- **Update monthly on 15th**
- [Download the latest version](https://github.com/outloudvi/mw2fcitx/releases/latest) for fcitx5-pinyin, fcitx5-rime, as well as pre-built packages for Arch Linux users

## Per-distribution builds

### Arch Linux (archlinuxcn)

Thanks to [@imlonghao](https://github.com/imlonghao) ([archlinuxcn/repo@6ca3779](https://github.com/archlinuxcn/repo/commit/6ca3779c99fc1115dc1e9b1cfdf9ffbc67825b96)), this dictionary is available packaged at the [archlinuxcn](https://github.com/archlinuxcn/repo) repository.

### AOSC

Thanks to [@eatradish](https://github.com/eatradish) ([AOSC-Dev/aosc-os-abbs@4f4c619](https://github.com/AOSC-Dev/aosc-os-abbs/commit/4f4c619832569b2d999e37ef908bda991af16c86#diff-22682fd6b162c8861acf1fb62720b116)), this dictionary is available packaged at the official AOSC repository.

## Installation

### Arch Linux

1. Add `archlinuxcn` repo to your `pacman.conf`.
2.
``` sh
sudo pacman -S fcitx5-pinyin-moegirl
# sudo apt install fcitx5-pinyin-moegirl-rime # for Rime users
```

### AOSC

``` sh
sudo apt install fcitx5-pinyin-moegirl
# sudo apt install rime-pinyin-moegirl for Rime users
```

### Others

1. Download latest version of `moegirl.dict` (for fcitx5-pinyin) / `moegirl.dict.yaml` (for RIME) from releases.
2. Copy it to `/usr/share/fcitx5/pinyin/dictionaries/` (for fcitx5-pinyin) / `/usr/share/rime-data/` (for RIME).
3. (for RIME) Add this dictionary to your config.