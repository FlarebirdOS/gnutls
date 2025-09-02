pkgname=gnutls
pkgver=3.8.10
pkgrel=1
pkgdesc="A library which provides a secure layer over a reliable transport layer"
arch=('x86_64')
url="https://www.gnutls.org/"
license=('GPL-3.0-or-later AND LGPL-2.1-or-later')
depends=(
    'brotli'
    'gcc-libs'
    'glibc'
    'gmp'
    'libidn2'
    'leancrypto'
    'libp11-kit'
    'libtasn1'
    'libunistring'
    'nettle'
    'zlib'
    'zstd'
)
options=('!zipman')
source=(https://www.gnupg.org/ftp/gcrypt/${pkgname}/v${pkgver%.*}/${pkgname}-${pkgver}.tar.xz
    config)
sha256sums=(db7fab7cce791e7727ebbef2334301c821d79a550ec55c9ef096b610b03eb6b7
    22e614510fe52defe8c233ce3e5ead2205739fd967657ce3176ca121f3c562b5)


build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --with-idn
        --with-brotli
        --with-zstd
        --enable-openssl-compatibility
        --with-default-trust-store-pkcs11="pkcs11:"
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        --enable-ktls
        --with-leancrypto
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    # prepare to load tls module required for ktls
    install -dm755 ${pkgdir}/etc/modules-load.d
    echo "#tls" > ${pkgdir}/etc/modules-load.d/gnutls.conf

    # disable ktls by default for now
    install -dm755 ${pkgdir}/etc/gnutls
    install -Dm644 ${srcdir}/config  ${pkgdir}/etc/gnutls/config
}
