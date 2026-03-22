pkgname=python-license-expression
pkgver=30.4.4
pkgrel=1
pkgdesc="Utility to parse, normalize and compare license expressions"
arch=('x86_64')
url="https://github.com/nexB/license-expression"
license=('Apache-2.0')
depends=(
    'python'
    'python-boolean.py'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools-scm'
    'python-wheel'
)
source=(https://github.com/aboutcode-org/license-expression/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(d4c3c31c8f891829e81132ffdd1b935b41ab11b090ac40eaff78b7d2cf7c4892)

prepare() {
    cd ${pkgname#*-}-${pkgver}

    # Fix file to comply with PEP-440
    sed \
        -i pyproject.toml \
        -e "s/^fallback_version =.*/fallback_version = \"$pkgver\"/"
}

build() {
    cd ${pkgname#*-}-${pkgver}

    SETUPTOOLS_SCM_PRETEND_VERSION=${pkgver} python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
