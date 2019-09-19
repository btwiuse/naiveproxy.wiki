* Chromium version tracker

https://omahaproxy.appspot.com/

* Arch's build script

https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/chromium

* How to import minimized upstream Chromium code

```
git clone -b master https://github.com/btwiuse/naiveproxy && cd naiveproxy
newbr=77.0.3865.90
git checkout -b $newbr
echo $newbr > CHROMIUM_VERSION
git add CHROMIUM_VERSION
git commit -m '' --allow-empty-message
./tools/import-upstream.sh
# resolve merge conflicts
```
(Creates a branch at `chromium-<version>`)

* How to format code

(In Chromium source tree root directory)
```
clang-format --style=file -i net/tools/naive/*
./third_party/depot_tools/cpplint.py net/tools/naive/*
```
