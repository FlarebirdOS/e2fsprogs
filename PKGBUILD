pkgname=e2fsprogs
pkgver=1.47.3
pkgrel=2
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
    'util-linux'
)
backup=(
    etc/mke2fs.conf
    etc/e2scrub.conf
)
source=(https://downloads.sourceforge.net/project/e2fsprogs/e2fsprogs/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(2f5164e64dd7d91eadd1e0e8a77d92c06dd7837bb19f1d9189ce1939b363d2b4)

prepare() {
    cd ${pkgname}-${pkgver}

    # Remove unnecessary init.d directory
    sed -i '/init\.d/s|^|#|' misc/Makefile.in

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
        --disable-docs
        ${configure_options}
    )

    ../configure "${configure_args[@]}"

    make

    # regenerate locale files
    find po/ -name '*.gmo' -delete
    make -C po update-gmo
}

package() {
    cd ${pkgname}-${pkgver}/flarebird-build

    make DESTDIR=${pkgdir} install install-libs

    # remove references to build directory
    sed -i -e 's#^DIR=.*#DIR="/usr/share/ss"#' ${pkgdir}/usr/bin/mk_cmds
    sed -i -e 's#^DIR=.*#DIR="/usr/share/et"#' ${pkgdir}/usr/bin/compile_et

    # remove static libraries with a shared counterpart
    rm -v ${pkgdir}/usr/lib64/lib{com_err,e2p,ext2fs,ss}.a
}
