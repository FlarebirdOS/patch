pkgname=patch
pkgver=2.8
pkgrel=2
pkgdesc="A utility to apply patch files to original sources"
arch=('x86_64')
url="https://savannah.gnu.org/projects/patch/"
license=('GPL-3.0-or-later')
groups=('base-devel')
depends=(
    'attr'
    'glibc'
)
makedepends=(
    'ed'
    'python'
)
source=(https://ftp.gnu.org/gnu/${pkgname}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(f87cee69eec2b4fcbf60a396b030ad6aa3415f192aa5f7ee84cad5e11f7f5ae3)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
