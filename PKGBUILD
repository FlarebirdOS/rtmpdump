pkgname=rtmpdump
pkgver=2.4.r105.6f6bb13
pkgrel=1
pkgdesc="A toolkit for RTMP streams"
arch=('x86_64')
url="https://rtmpdump.mplayerhq.hu/"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'glibc'
    'gnutls'
    'zlib'
)
makedepends=('git')
source=(git+https://git.ffmpeg.org/rtmpdump#commit=6f6bb1353fc84f4cc37138baa99f586750028a01)
sha256sums=(bde3b079f57fa80423ec7617a4ce0b238758b1683e39e4b0ea96e02827c27aa9)

pkgver() {
    cd ${pkgname}

    echo "2.4.r$(git rev-list --count c28f1bab7822de97353849e7787b59e50bbb1428..HEAD).$(git rev-parse --short HEAD)"
}

prepare() {
    cd ${pkgname}

    sed -e 's/^CRYPTO=OPENSSL/#CRYPTO=OPENSSL/' -e 's/#CRYPTO=GNUTLS/CRYPTO=GNUTLS/' -i Makefile -i librtmp/Makefile
}

build() {
    cd ${pkgname}

    make CC="${CHOST}-gcc" OPT="${CFLAGS}" XLDFLAGS="${LDFLAGS}"

}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} prefix=/usr libdir=/usr/lib64 mandir=/usr/share/man install

}
