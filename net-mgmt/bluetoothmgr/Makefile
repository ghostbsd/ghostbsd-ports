PORTNAME=	bluetoothmgr
DISTVERSION=	0.1.0
CATEGORIES=	net-mgmt

MAINTAINER=	ericbsd@FreeBSD.org
COMMENT=	GhostBSD Bluetooth manager for the MATE desktop
WWW=		https://github.com/ghostbsd/bluetoothmgr

LICENSE=	BSD3CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

LIB_DEPENDS=	libjansson.so:devel/jansson
RUN_DEPENDS=	virtual_oss_bluetooth>=${OSVERSION}_1:audio/virtual_oss_bluetooth

USES=		gnome mate pkgconfig uidfix
USE_GITHUB=	yes
GH_ACCOUNT=	ghostbsd
USE_GNOME=	cairo glib20 gtk30
USE_MATE=	panel

MAKE_ENV=	WITHOUT_DEBUG_FILES=yes
LDFLAGS+=	-Wl,--as-needed

.include <bsd.port.mk>
