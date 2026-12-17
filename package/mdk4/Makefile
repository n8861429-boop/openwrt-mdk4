include $(TOPDIR)/rules.mk

PKG_NAME:=mdk4
PKG_VERSION:=4.2
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/aircrack-ng/mdk4.git
PKG_SOURCE_VERSION:=master
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=COPYING

include $(INCLUDE_DIR)/package.mk

define Package/mdk4
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Wireless
  TITLE:=Wi-Fi testing tool (MDK4)
  URL:=https://github.com/aircrack-ng/mdk4
  DEPENDS:=+libnl-core +libnl-genl +libpcap +libpthread
endef

define Package/mdk4/description
  MDK4 is a proof-of-concept tool to exploit common IEEE 802.11 protocol weaknesses.
endef

TARGET_CPPFLAGS += \
	-I$(STAGING_DIR)/usr/include \
	-I$(STAGING_DIR)/usr/include/libnl3

TARGET_LDFLAGS += \
	-L$(STAGING_DIR)/usr/lib

MAKE_FLAGS += \
	PREFIX=/usr \
	LIBNL="-lnl-3 -lnl-genl-3"

define Package/mdk4/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/mdk4 $(1)/usr/sbin/
endef

$(eval $(call BuildPackage,mdk4))
