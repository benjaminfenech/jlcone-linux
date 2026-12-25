# Repackages the upstream .deb (Electron 35 app, bundled runtime) for Arch.
pkgname=jlcone-bin
pkgver=1.0.75
pkgrel=1
pkgdesc="JLCONE - JLCPCB Desktop Client"
arch=('x86_64')
url="https://www.jlcpcb.com"
license=('LicenseRef-proprietary')
depends=('gtk3' 'libnotify' 'nss' 'libxss' 'libxtst' 'xdg-utils' 'at-spi2-core'
         'util-linux-libs' 'libsecret' 'libdrm' 'mesa' 'alsa-lib')
optdepends=('libappindicator-gtk3: tray icon support'
            'zenity: update prompt when starting JLCONE'
            'base-devel: jlcone-update')
provides=('jlcone')
options=('!strip' '!debug')
source=("https://rs.jlcpcb.com/static/APP/app_version/jlcone-${pkgver}.deb"
        "jlcone.sh")
noextract=("jlcone-${pkgver}.deb")
# sha512 from the publisher's update feed (latest-linux.yml); update.sh rewrites it
sha512sums=('120325c9af6a9251eb45bf6a29bd04f579d3ae0a83cd2a48b33089243c06d394cfcb7ca428f539ae7e220d467eebe5c498963addad9f17f7099d5978c0ad6865'
            'SKIP')

package() {
  bsdtar -xOf "jlcone-${pkgver}.deb" data.tar.xz | bsdtar -xf - -C "$pkgdir"

  # Debian-only bits: AppArmor profile is unused on Arch, changelog is dpkg metadata
  rm -rf "$pkgdir/usr/share/doc" "$pkgdir/opt/JLCONE/resources/apparmor-profile"

  # Arch kernels have unprivileged user namespaces, so no SUID sandbox needed
  chmod 755 "$pkgdir/opt/JLCONE/chrome-sandbox"

  install -Dm755 jlcone.sh "$pkgdir/usr/bin/jlcone"

  # Ship the build files so jlcone-update can rebuild newer versions
  install -Dm644 "$startdir/PKGBUILD" "$startdir/jlcone.sh" -t "$pkgdir/usr/share/$pkgname"
  install -Dm755 "$startdir/update.sh" -t "$pkgdir/usr/share/$pkgname"
  ln -s "/usr/share/$pkgname/update.sh" "$pkgdir/usr/bin/jlcone-update"
  sed -i 's|^Exec=/opt/JLCONE/jlcone|Exec=jlcone|' "$pkgdir/usr/share/applications/jlcone.desktop"
}
