pkgname=timer-cli
pkgver=0.0.1
pkgrel=1
pkgdesc='Simpe CLI Timer tool.'
arch=('x86_64')
depends=(
    "make"
    "clang"
    "sox"
    "libsoxr"
)
url="https://github.com/smrznuti1/timer-cli"
install="${pkgname}.install"
source=("git+${url}.git")
b2sums=('SKIP')

prepare() {
    cd "$pkgname"
    make clean
}

build() {
    cd "$pkgname"
    make
}

package() {
    cd "$pkgname"
    install -Dm755 timer "$pkgdir/usr/bin/timer"
    install -Dm644 complete.oga "$pkgdir/usr/share/sounds/complete.oga"
}
