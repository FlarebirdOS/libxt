pkgname=libxt
pkgver=1.3.1
pkgrel=1
pkgdesc="X11 toolkit intrinsics library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=(
    'MIT'
    'HPND-sell-variant'
    'SMLNJ'
    'MIT-open-group'
    'X11'
)
depends=(
    'glibc'
    'libice'
    'libsm'
    'libx11'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libXt-${pkgver}.tar.xz)
sha256sums=(e0a774b33324f4d4c05b199ea45050f87206586d81655f8bef4dba434d931288)

build() {
    cd libXt-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --with-appdefaultdir=/etc/X11/app-defaults
        --docdir=/usr/share/doc/libXt-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXt-${pkgver}

    make DESTDIR=${pkgdir} install
}

