# Maintainer: Alex Elph (форк AUR-пакета max-bin)
# Original maintainer: KUHTOXO https://aur.archlinux.org/account/kuhtoxo

pkgname=max-bin-new
pkgver=26.44.0.85882
pkgrel=1

pkgdesc="MAX messenger."
arch=("x86_64")
url='https://max.ru'
license=("custom:max")
categories=("network")

depends=("ca-certificates" "glib2" "libxcb" "libxinerama" "libxcomposite" "libxss" "xcb-util-wm" "xcb-util-cursor" "xcb-util-keysyms" "libxkbcommon" "libva" "libxaw" "libvdpau" "libnotify" "gsettings-desktop-schemas" "libxres" "libglvnd")
optdepends=('gnome-keyring: Fixses startup in Gmome. Store passwords and encryption keys.' 'hicolor-icon-theme')
options=('!strip' '!debug')

_app_name="MAX"
_filename="${_app_name}-${pkgver}.rpm"

provides=("max")
conflicts=("max" "max-bin")

source_x86_64=("https://download.max.ru/linux/rpm/el/9/${arch}/${_filename}")

sha256sums_x86_64=('d231a1af647247635b211ac32583bab2cd1df7f09ee60911424fab83ea7a414f')

package() {
    cp -a "${srcdir}/usr/"  "${pkgdir}/usr/"
    mkdir -p "${pkgdir}/usr/bin/"
    ln -sf "/usr/share/max/bin/max" "${pkgdir}/usr/bin/max"

    # Встроенные библиотеки из EL9 перекрывают системные через RPATH ($ORIGIN/../lib64) и ломают max-service — процесс звонков. Системный libmount.so.1 требует LIBSYSTEMD_251, которого нет в libsystemd.so.0.23.0 из RPM, из-за чего сервис падает при старте и звонки не работают. Напрямую с ними в бандле никто не слинкован, они подтягиваются только транзитивно через системный glib.
    rm -f "${pkgdir}/usr/share/max/bin/max-service/lib64/libsystemd.so.0"*
    rm -f "${pkgdir}/usr/share/max/bin/max-service/lib64/libpcre2-8.so.0"*
}
