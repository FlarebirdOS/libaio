pkgname=libaio
pkgver=0.3.113
pkgrel=1
pkgdesc="The Linux-native asynchronous I/O facility (aio) library"
arch=('x86_64')
url="https://pagure.io/libaio"
license=(' LGPL-2.0-or-later')
depends=('glibc')
options=(!lto)
source=(https://pagure.io/libaio/archive/${pkgname}-${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(1c561c20670c5c09cc8437a622008c0693c6a7816c1f30332da3796953b2f454)

prepare() {
    cd ${pkgname}-${pkgver}

    # -Werror, not even once
    sed 's/-Werror//' -i harness/Makefile

    sed -i '/install.*libaio.a/s/^/#/' src/Makefile

    sed -i 's@libdir=$(prefix)/lib@libdir=$(prefix)/lib64@g' Makefile
}

build() {
    cd ${pkgname}-${pkgver}

    make "CC=${CHOST}-gcc"
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
