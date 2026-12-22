PORTNAME=	hunspell
PORTVERSION=	2.9.101
CATEGORIES=	textproc
MASTER_SITES=	https://raw.githubusercontent.com/LibreOffice/dictionaries/libreoffice-26.8.4.1/da_DK/
PKGNAMEPREFIX=	da-
DISTFILES=	da_DK.aff da_DK.dic
DIST_SUBDIR=	${PORTNAME}/da-${PORTNAME}-${PORTVERSION}
EXTRACT_ONLY=

MAINTAINER=	ericturgeon@ghostbsd.com
COMMENT=	Danish hunspell dictionaries
WWW=		https://www.stavekontrolden.dk/

LICENSE=	GPLv2 LGPL21 MPL11
LICENSE_COMB=	dual

NO_ARCH=	yes
NO_BUILD=	yes
NO_WRKSUBDIR=	yes

PLIST_FILES=	${DATADIR}/da_DK.aff \
		${DATADIR}/da_DK.dic

do-install:
	${MKDIR} ${STAGEDIR}${DATADIR}
	cd ${DISTDIR}/${DIST_SUBDIR} && \
		${INSTALL_DATA} da_DK.aff da_DK.dic ${STAGEDIR}${DATADIR}/

.include <bsd.port.mk>
