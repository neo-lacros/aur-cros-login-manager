# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-login-manager
pkgver=0.1
pkgrel=1
pkgdesc='Session manager daemon for ChromiumOS'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/login_manager'
license=('BSD-3-Clause')
provides=('cros-dbus-provider-session')
conflicts=('cros-shim-logind')
depends=(
  'cros-bootstat'
  'cros-config'
  'cros-libbrillo'
  'cros-libchrome'
  'cros-libcrossystem'
  'cros-libfeatures'
  'cros-libpasswordprovider'
  'cros-libsegmentation'
  'cros-libstorage-platform'
  'cros-metrics'
  'cros-minijail'
  'cros-rootdev'
  'cros-system-api'
  'cros-vboot-reference'
  'dbus'
  'glibc'
  'nss'
  'systemd-libs'
)
makedepends=(
  'clang'
  'compiler-rt'
  'cros-bootstat'
  'cros-common-mk'
  'cros-dbus-bindings'
  'cros-dbus-client-headers'
  'cros-rootdev'
  'git'
  'gn'
  'lld'
  'llvm'
  'ninja'
  'pkgconf'
  'protobuf'
  'python' 'cros-protofiles' )
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform2/login_manager" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform2/login_manager" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/platform2/login_manager" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/login_manager" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    '0001-arch-soft-optional-vpd.patch'
    '0002-fix-login-screen-storage-nodiscard.patch'
    'cros-session-manager.service'
    'LICENSE'
  )
  sha256sums=(
    '911376a2c1800e8657d460de5bd8834eb09b31964e240227e33342fb6b52b1a6'
    '83495916171307051138ef5dabc2ef0c401a3fb5f9dcda239d417f3a0d764b35'
    '6e6af7ee3613504794c350b56ba22f923a9c2f2c4f1623464f226cea6fcf5e46'
    'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
  )
else
  source=(
    "platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main"
    '0001-arch-soft-optional-vpd.patch'
    '0002-fix-login-screen-storage-nodiscard.patch'
    'cros-session-manager.service'
    'LICENSE'
  )
  sha256sums=(
    'SKIP'
    '911376a2c1800e8657d460de5bd8834eb09b31964e240227e33342fb6b52b1a6'
    '83495916171307051138ef5dabc2ef0c401a3fb5f9dcda239d417f3a0d764b35'
    '6e6af7ee3613504794c350b56ba22f923a9c2f2c4f1623464f226cea6fcf5e46'
    'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work" "${srcdir}/out"
  mkdir -p "${srcdir}/work" "${srcdir}/out"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    -cf - login_manager | tar -C "${srcdir}/work" -xf -

  cd "${srcdir}/work/login_manager"
  patch -Np1 -i "${srcdir}/0001-arch-soft-optional-vpd.patch"
  patch -Np1 -i "${srcdir}/0002-fix-login-screen-storage-nodiscard.patch"
}

build() {
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  # libc++ no longer includes <cstring>/<cstdint> transitively.
  export CXXFLAGS="${CXXFLAGS:-} -include cstring -include cstdint"
  # Upstream also includes <cros_config/cros_config.h>; the Arch layout of
  # libcros_config only ships chromeos-config/libcros_config/, so mirror it.
  mkdir -p "${srcdir}/compat-include/cros_config"
  local _h
  for _h in /usr/include/chromeos/chromeos-config/libcros_config/*.h; do
    [[ -e "${_h}" ]] && ln -sf "${_h}" "${srcdir}/compat-include/cros_config/"
  done
  export CXXFLAGS="${CXXFLAGS} -I${srcdir}/compat-include"

  platform2-arch-build \
    --pkg login_manager \
    --src "${srcdir}/work/login_manager" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action deviterate -- all

  platform2-arch-build \
    --pkg login_manager \
    --src "${srcdir}/work/login_manager" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action install > "${srcdir}/install.cmds"
}

package() {
  cros-install-to-pkgdir --pkgdir "${pkgdir}" --usr-merge "${srcdir}/install.cmds"
  rm -rf "${pkgdir}/etc/init"
  install -Dm644 "${srcdir}/cros-session-manager.service" "${pkgdir}/usr/lib/systemd/system/cros-session-manager.service"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
