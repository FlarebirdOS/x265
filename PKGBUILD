pkgname=x265
pkgver=4.1
pkgrel=1
pkgdesc="Open Source H265/HEVC video encoder"
arch=('x86_64')
url="https://bitbucket.org/multicoreware/x265_git"
license=('GPL-2.0-or-later')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cmake'
    'git'
    'nasm'
    'ninja'
)
source=(git+https://bitbucket.org/multicoreware/x265_git#tag=f21b135c3414ade4e22305d008bf07d23d0595fb
    0001-Fix-build-with-GCC-15.patch)
sha256sums=(a6a10ca581c13d8f43713f198ac2164d02d44b6c70ca31ec54e6bdb59410cdf5
    05958ebe25a26d502f434958f551f5c5c3f3056826ee03996959dcd54f12b2b1)

pkgver() {
    cd x265_git

    git describe --tags
}

prepare() {
    cd x265_git

    # Fix build with CMake 4.0
    git cherry-pick -n b354c009a60bcd6d7fc04014e200a1ee9c45c167 \
                       51ae8e922bcc4586ad4710812072289af91492a8 \
                       78e5ac35c13c5cbccc5933083edceb0d3eaeaa21

    # Fix build with GCC 15
    git apply -3 ${srcdir}/0001-Fix-build-with-GCC-15.patch

}

build() {
    cd x265_git/source

    local cmake_args=(
        -G Ninja
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LIB_INSTALL_DIR=lib64
        -D ENABLE_HDR10_PLUS=TRUE
        -W no-dev
    )

    hdr_options=(
        "${cmake_args[@]}"
        -D ENABLE_CLI=FALSE
        -D ENABLE_SHARED=FALSE
        -D EXPORT_C_API=FALSE
        -D HIGH_BIT_DEPTH=TRUE
    )

    final_options=(
        "${cmake_args[@]}"
        -D ENABLE_SHARED=TRUE
        -D EXTRA_LIB='x265_main10.a;x265_main12.a'
        -D EXTRA_LINK_FLAGS='-L .'
        -D LINKED_10BIT=TRUE
        -D LINKED_12BIT=TRUE
    )

    cmake -B build-10 "${hdr_options[@]}"

    cmake --build build-10

    cmake -B build-12 "${hdr_options[@]}" -D MAIN12=TRUE

    cmake --build build-12

    cmake -B flarebird-build "${final_options[@]}"

    ln -sr build-10/libx265.a flarebird-build/libx265_main10.a
    ln -sr build-12/libx265.a flarebird-build/libx265_main12.a

    cmake --build flarebird-build

}

package() {
    cd x265_git/source

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
