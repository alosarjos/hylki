# Maintainer: alosarjos <alosarjos@gmail.com>

# Built from upstream main; named without the -git suffix on purpose.
pkgname=hylki
_appid=co.hyprlab.Hylki
pkgver=2.1.0.r7.g93415aff
pkgrel=1
pkgdesc='GNOME-native email client built with Rust and libadwaita'
arch=(x86_64)
url='https://github.com/hyprlab/hylki'
license=(AGPL-3.0-or-later)
depends=(
  cairo
  gdk-pixbuf2
  glib2
  glibc
  graphene
  gtk4
  hicolor-icon-theme
  libadwaita
  libgcc
  libsoup3
  openssl
  pango
  poppler-glib
  wayland
  webkitgtk-6.0
)
makedepends=(
  cargo
  clang        # libclang for bindgen (Sequoia's OpenSSL bindings, OpenPGP v6)
  git
  glib2-devel  # glib-compile-resources (build.rs)
)
optdepends=(
  'gnupg: OpenPGP signing, encryption and key management'
  'org.freedesktop.secrets: store passwords and OAuth tokens'
  'python-nautilus: "Send with Hylki" entry in GNOME Files'
  'xdg-utils: open the browser for OAuth sign-in'
)
# makepkg's lto adds -flto=auto to CFLAGS, so cc-built C (bundled SQLCipher, ring) becomes GCC LTO
# bitcode that rust-lld (Rust's default linker since 1.90) cannot read: undefined sqlite3_*/ring_* symbols.
# !strip: upstream keeps the symbol table (Cargo strip = "debuginfo") so crash.log backtraces name
# functions (#449); makepkg's strip --strip-all would drop it. !debug: nothing left to split off.
options=(!lto !strip !debug)
source=("git+$url.git#branch=main")
b2sums=('SKIP')

_cargo_env() {
  export RUSTUP_TOOLCHAIN=stable
  export CARGO_TARGET_DIR=target
  # Upstream's release profile (codegen-units=1 + thin LTO) compiles the ~280k-line crate in one
  # LLVM module on one thread, peaking at >=18 GiB RSS. Trade a little runtime speed for a parallel,
  # lighter build: 16 codegen units and no cross-crate LTO.
  export CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16
  export CARGO_PROFILE_RELEASE_LTO=false
}

pkgver() {
  cd $pkgname
  git describe --long --tags --abbrev=8 --exclude='*-beta*' \
    | sed 's/^v//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

prepare() {
  cd $pkgname
  _cargo_env
  cargo fetch --locked --target "$(rustc --print host-tuple)"
}

build() {
  cd $pkgname
  _cargo_env
  cargo build --frozen --release
}

check() {
  cd $pkgname
  _cargo_env
  cargo test --frozen --release
}

package() {
  cd $pkgname
  install -Dm755 target/release/hylki -t "$pkgdir/usr/bin"

  install -d "$pkgdir/usr/share/applications" "$pkgdir/usr/share/metainfo"
  msgfmt --desktop --template=data/$_appid.desktop -d po \
    -o "$pkgdir/usr/share/applications/$_appid.desktop"
  # Hidden entry so GNOME Settings can pick Hylki as the calendar application (#767).
  install -Dm644 data/$_appid.Calendar.desktop -t "$pkgdir/usr/share/applications"
  msgfmt --xml --template=data/$_appid.metainfo.xml -d po \
    -o "$pkgdir/usr/share/metainfo/$_appid.metainfo.xml"

  local size
  for size in 256x256 512x512; do
    install -Dm644 data/icons/hicolor/$size/apps/$_appid.png \
      -t "$pkgdir/usr/share/icons/hicolor/$size/apps"
  done
  install -Dm644 data/icons/hicolor/scalable/apps/$_appid.svg \
    -t "$pkgdir/usr/share/icons/hicolor/scalable/apps"
  install -Dm644 data/icons/hicolor/symbolic/apps/$_appid-symbolic.svg \
    -t "$pkgdir/usr/share/icons/hicolor/symbolic/apps"

  local po lang
  for po in po/*.po; do
    lang=$(basename "$po" .po)
    install -d "$pkgdir/usr/share/locale/$lang/LC_MESSAGES"
    msgfmt -o "$pkgdir/usr/share/locale/$lang/LC_MESSAGES/hylki.mo" "$po"
  done
}
