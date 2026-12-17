# Maintainer: Gyöngyösi Gábor <gabor at gshoots dot hu>
# Contributor: Sven-Hendrik Haase <svenstaro@gmail.com>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Contributor: Sinyria < sinyria ad speed dod at >
# Contributor: SoftExpert <softexpert at gmail dot com>

_pkgbase=nvidia-settings
pkgbase=nvidia-470xx-settings-debian-based
pkgname=('nvidia-470xx-settings-debian-based'
         'libxnvctrl-470xx-debian-based')
pkgver=470.256.02
pkgrel=1
pkgdesc='Tool for configuring the NVIDIA graphics driver'
url='https://github.com/NVIDIA/nvidia-settings'
arch=('x86_64')
license=('GPL2')
makedepends=(
    'inetutils'
    'jansson'
    'gtk3'
    'libxv'
    'libvdpau'
    "nvidia-470xx-utils-debian-based=${pkgver}"
    'libxext'
)
options=('staticlibs' 'lto')

source=(
    "nvidia-settings-${pkgver}.tar.gz::https://github.com/NVIDIA/nvidia-settings/archive/${pkgver}.tar.gz"
    'libxnvctrl_so.patch'
    'remove-gtk2.patch'
)

sha512sums=('ffcae8ff5d525aff43a83c919b663ba125e055fe6506bb26bc2d41a2127a2721a199242fe83f74705a1f532047286be498ae18e8f01c9091d5e9edf95f94b76f'
            '91ff94736063b911c83b8876fe3e3778db82e0ffe0102036d81a3a6e872ca44a585914646fcbbbe399cd63aa17685fc7f73263ec4f4084f48768ca4d704037fa'
            '09654859da8066be8dfaf4422a7b572707effcb1e78597723e6e7a7babc12c42b6bdbec29fce7b064d3cc9deffdcea5ecdc7d2aa98b78c8275b27ad42c9f3490')

prepare() {
    cd "${_pkgbase}-${pkgver}"

    patch -p0 < "${srcdir}/libxnvctrl_so.patch"
    patch -Np1 -i "${srcdir}/remove-gtk2.patch"
}

build() {
    cd "${_pkgbase}-${pkgver}"

    export CFLAGS+=" -ffat-lto-objects"

    # Do not build the GTK2 library, even if GTK2 is installed
    # on the build host.
    export GTK2_AVAILABLE=0

    export PREFIX=/usr
    export NV_USE_BUNDLED_LIBJANSSON=0
    export OUTPUTDIR=out

    make
    make -C src/libXNVCtrl
}

package_nvidia-470xx-settings-debian-based() {
    depends=(
        'jansson'
        'gtk3'
        'libxv'
        'libvdpau'
        "nvidia-470xx-utils-debian-based=${pkgver}"
        "libxnvctrl-470xx-debian-based=${pkgver}"
    )

    provides=("nvidia-settings=${pkgver}")
    conflicts=('nvidia-settings' 'nvidia-470xx-settings')

    cd "${_pkgbase}-${pkgver}"

    DESTDIR="${pkgdir}" make install

    install -D -m644 doc/nvidia-settings.desktop \
        "${pkgdir}/usr/share/applications/nvidia-settings.desktop"

    install -D -m644 doc/nvidia-settings.png \
        "${pkgdir}/usr/share/pixmaps/nvidia-settings.png"

    sed \
        -e 's:__UTILS_PATH__:/usr/bin:' \
        -e 's:__PIXMAP_PATH__:/usr/share/pixmaps:' \
        -e 's/__NVIDIA_SETTINGS_DESKTOP_CATEGORIES__/Settings;HardwareSettings;/' \
        -e 's/Icon=.*/Icon=nvidia-settings/' \
        -i "${pkgdir}/usr/share/applications/nvidia-settings.desktop"
}

package_libxnvctrl-470xx-debian-based() {
    pkgdesc='NVIDIA NV-CONTROL X extension'
    depends=('libxext')

    provides=(
        "libxnvctrl=${pkgver}"
        'libXNVCtrl.so'
    )

    conflicts=('libxnvctrl' 'libxnvctrl-470xx')

    cd "${_pkgbase}-${pkgver}"

    install -Dm644 doc/{NV-CONTROL-API.txt,FRAMELOCK.txt} \
        -t "${pkgdir}/usr/share/doc/libxnvctrl-470xx"

    install -Dm644 samples/{Makefile,README,*.c,*.h,*.mk} \
        -t "${pkgdir}/usr/share/doc/libxnvctrl-470xx/samples"

    install -Dm644 src/libXNVCtrl/*.h \
        -t "${pkgdir}/usr/include/NVCtrl"

    install -d "${pkgdir}/usr/lib"

    cp -Pr src/libXNVCtrl/out/libXNVCtrl.* \
        -t "${pkgdir}/usr/lib"
}

# vim: ts=2 sw=2 et:
