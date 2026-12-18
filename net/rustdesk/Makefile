PORTNAME=	rustdesk
DISTVERSIONPREFIX=	v
DISTVERSION=	1.5.4
DISTVERSIONSUFFIX=	-freebsd.1
CATEGORIES=	net

MAINTAINER=	mauricio.nunes@datacube.com.br
COMMENT=	Open source remote desktop client and host
WWW=		https://github.com/mbnunes/rustdesk

LICENSE=	AGPLv3
LICENSE_FILE=	${WRKSRC}/LICENCE

ONLY_FOR_ARCHS=	amd64
ONLY_FOR_ARCHS_REASON=	only tested on amd64

LIB_DEPENDS=	libaom.so:multimedia/aom \
		libdbus-1.so:devel/dbus \
		libopus.so:audio/opus \
		libpulse.so:audio/pulseaudio \
		libvpx.so:multimedia/libvpx \
		libxkbcommon.so:x11/libxkbcommon \
		libyuv.so:graphics/libyuv \
		libzstd.so:archivers/zstd
RUN_DEPENDS=	ck-list-sessions:sysutils/consolekit2 \
		sudo:security/sudo \
		xdotool:x11/xdotool \
		xrandr:x11/xrandr

USES=		cargo gnome gstreamer llvm:build,noexport pkgconfig ssl xorg
USE_GITHUB=	yes
GH_ACCOUNT=	mbnunes
GH_TUPLE=	rustdesk:hbb_common:4aa4ed26519b15ede45ca3fa5b955c687b4cd3ae:hbb_common/libs/hbb_common \
		skywind3000:kcp:32da082e529a26730aea3eb19922f80634ee6dea:kcp/../kcp-sys-938eda3e5e9757a612385503af7a6cb1189b2cdd/kcp \
		webmproject:libwebm:d411c8668dc226d9a3c7433c560dedfcc46fc69c:libwebm/../rust-webm-d2c4d3ac133c7b0e4c0f656da710b48391981e64/src/sys/libwebm
USE_GNOME=	cairo gdkpixbuf glib20 gtk30 pango
USE_XORG=	x11 xcb xext xfixes xrandr xtst
USE_RC_SUBR=	rustdesk

CARGO_ENV=	LIBCLANG_PATH=${LLVM_PREFIX}/lib
CARGO_BUILD_ARGS=	--bin rustdesk
CARGO_FEATURES=	linux-pkg-config
CARGO_INSTALL=	no

PLIST_FILES=	bin/rustdesk \
		share/applications/rustdesk.desktop \
		share/icons/hicolor/128x128/apps/rustdesk.png

post-patch:
	${REINPLACE_CMD} 's|/usr/local|${PREFIX}|' \
		${WRKSRC}/res/freebsd/rustdesk.desktop

do-install:
	${INSTALL_PROGRAM} ${CARGO_TARGET_DIR}/release/rustdesk \
		${STAGEDIR}${PREFIX}/bin/rustdesk
	${MKDIR} ${STAGEDIR}${PREFIX}/share/applications \
		${STAGEDIR}${PREFIX}/share/icons/hicolor/128x128/apps
	${INSTALL_DATA} ${WRKSRC}/res/freebsd/rustdesk.desktop \
		${STAGEDIR}${PREFIX}/share/applications
	${INSTALL_DATA} ${WRKSRC}/res/128x128.png \
		${STAGEDIR}${PREFIX}/share/icons/hicolor/128x128/apps/rustdesk.png

.include <bsd.port.mk>
