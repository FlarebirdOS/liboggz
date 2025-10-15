pkgname=liboggz
pkgver=1.1.3
pkgrel=1
pkgdesc="A simple programming interface for reading and writing Ogg files and streams"
arch=('x86_64')
url="https://www.xiph.org/oggz/"
license=('BSD-3-Clause')
depends=(
    'bash'
    'glibc'
    'libogg'
)
makedepends=(
    'doxygen'
    'git'
)
source=(git+https://gitlab.xiph.org/xiph/liboggz#tag=${pkgver})
sha256sums=(5372b2bb699be390f6efd28fccd30212c17473e7d3d5e45080520c4211335336)

prepare() {
    cd ${pkgname}

    ./autogen.sh
}

build() {
    cd ${pkgname}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install

    # bash completion
    install -vDm 644 bash-completion/oggz -t ${pkgdir}/usr/share/bash-completion/completions/

    # docs
    install -vDm 644 {AUTHORS,ChangeLog,NEWS,README,TODO} -t ${pkgdir}/usr/share/doc/${pkgname}/
}
