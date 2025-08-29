pkgname=e2fsprogs
pkgver=1.47.3
pkgrel=1
pkgdesc="Ext2/3/4 filesystem utilities"
arch=('x86_64')
url="http://e2fsprogs.sourceforge.net/"
license=(
    'GPL-2.0-only'
    'LGPL-2.0-only'
    'BSD'
    'MIT'
)
depends=(
    'bash'
    'util-linux-libs'
)
makedepends=(
    'systemd'
)
options=('!lto')
source=(https://downloads.sourceforge.net/project/e2fsprogs/e2fsprogs/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(2f5164e64dd7d91eadd1e0e8a77d92c06dd7837bb19f1d9189ce1939b363d2b4)

prepare() {
    cd ${pkgname}-${pkgver}

    install -vdm755 flarebird-build

}

build() {
    cd ${pkgname}-${pkgver}/flarebird-build

    local configure_args=(
        --sysconfdir=/etc
        --enable-elf-shlibs
        --disable-libblkid
        --disable-libuuid
        --disable-uuidd
        --disable-fsck
        ${configure_options}
    )

    ../configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}/flarebird-build

    make DESTDIR=${pkgdir} install
}
