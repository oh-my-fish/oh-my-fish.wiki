## Pacman PKGBUILD

```PKGBUILD
# Maintainer: Iaroslav Sorokin <iaroslav.sorokin@gmail.com>

pkgbase=oh-my-fish
pkgname=$pkgbase-git
pkgver=v7.r37.g7aee034
pkgrel=1
pkgdesc="Core infrastructure for working with packages in fish shell."
arch=('x86_64')
url="https://github.com/oh-my-fish/oh-my-fish"
license=('MIT')
groups=()
depends=('fish')
makedepends=('git' 'fish')
checkdepends=('fish')
provides=('oh-my-fish')
conflicts=('oh-my-fish')
install=
changelog=
source=("$pkgname-$pkgver::git+https://github.com/oh-my-fish/oh-my-fish")
noextract=()
md5sums=("SKIP")

pkgver() {
  cd "$pkgname-$pkgver"
  git describe --long | sed 's/\([^-]*-g\)/r\1/;s/-/./g'
}

check() {
    cd "$pkgname-$pkgver"
    fish --no-execute bin/install
    fish --private bin/install --check
}

package() {
	cd "$pkgname-$pkgver"
    fish --private bin/install --offline \
        --noninteractive \
        --verbose \
        --channel=stable \
        --path="$pkgdir/usr/share/omf"
}

```

I just wrote the first version of PKGBUILD file for installing `oh-my-fish` in a proper(?) way. Please correct any mistakes you can find since I am not an expert in the matter and hope it can help you to try out this amazing utility for the `fish <><` shell.

## Installing from PKGBUILD

Simply save the PKGBUILD somewhere in a separate folder and install via `makepkg`:

```bash
makepkg -si
```

**Flags**:
- `s`: Install missing dependencies
- `i`: Install the package directly after building it

## Special thanks to the author

Thanks a lot to the author for providing useful CLI flags that simplified the PKGBUILD writing process a lot. Definitely a star for that.