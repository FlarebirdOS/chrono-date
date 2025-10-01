pkgname=chrono-date
pkgver=3.0.4
pkgrel=1
pkgdesc="A date and time library based on the C++11/14/17 <chrono> header"
arch=('x86_64')
url="https://howardhinnant.github.io/date/date.html"
license=('MIT')
makedepends=(
    'cmake'
    'git'
)
source=(https://github.com/HowardHinnant/date/archive/v${pkgver}/date-${pkgver}.tar.gz
    538-output-date-pc-for-pkg-config.patch::https://patch-diff.githubusercontent.com/raw/HowardHinnant/date/pull/538.patch
    disable_buggy_libstdc++_tests.patch)
sha256sums=(56e05531ee8994124eeb498d0e6a5e1c3b9d4fccbecdf555fe266631368fb55f
    f7f479e0220070ec22963aaba0f1af1f34c2e48627b2483e2ccc1cb97b2a1096
    bd770b44554790c8854dd433aa670ecb8071a69bbeb2855c97dc66570d442165)

prepare() {
    cd date-${pkgver}

    # https://github.com/HowardHinnant/date/issues/537
    # Modified to link against date-tz as newer releases of date changed the library.
    patch -p1 < ${srcdir}/538-output-date-pc-for-pkg-config.patch

    # FIXME: one particular test suite will fail; according to the date author,
    # GCC's std::time_get is buggy and bugs should be raised to that project.
    # See:
    # https://github.com/HowardHinnant/date/issues/334
    # https://github.com/HowardHinnant/date/issues/455
    # https://github.com/HowardHinnant/date/issues/496
    patch -p1 < ${srcdir}/disable_buggy_libstdc++_tests.patch
}

build() {
    cd date-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=true
        -D BUILD_TZ_LIB=true
        -D USE_SYSTEM_TZ_DB=true
        -D ENABLE_DATE_TESTING=true
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd date-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
