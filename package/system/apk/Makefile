include $(TOPDIR)/rules.mk

PKG_NAME:=apk
PKG_RELEASE:=4

PKG_SOURCE_URL=https://gitlab.alpinelinux.org/alpine/apk-tools.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=b5a31c0d865342ad80be10d68f1bb3d3ad9b0866
PKG_MIRROR_HASH:=bdb70571302d4baeafd4558522a49ce4c834c2acb51b954a19a3eea7f20b01b7

PKG_VERSION=3.0.5

PKG_MAINTAINER:=Paul Spooren <mail@aparcar.org>
PKG_LICENSE:=GPL-2.0-only
PKG_LICENSE_FILES:=LICENSE
PKG_INSTALL:=2

HOST_BUILD_PREFIX:=$(STAGING_DIR_HOST)
HOST_BUILD_DEPENDS:=lua/host

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include $(INCLUDE_DIR)/meson.mk

define Package/apk/default
  SECTION:=base
  CATEGORY:=Base system
  TITLE:=apk package manager
  DEPENDS:=+zlib +libuclient
  URL:=$(PKG_SOURCE_URL)
  PROVIDES:=apk
endef

define Package/apk-mbedtls
  $(Package/apk/default)
  TITLE += (mbedtls)
  DEPENDS +=+libmbedtls
  DEFAULT:=y if USE_APK
  VARIANT:=mbedtls
  DEFAULT_VARIANT:=1
  CONFLICTS:=apk-openssl
endef

define Package/apk-openssl
  $(Package/apk/default)
  TITLE += (openssl)
  DEPENDS +=+libopenssl
  VARIANT:=openssl
endef

MESON_HOST_VARS+=VERSION=$(PKG_VERSION)
MESON_VARS+=VERSION=$(PKG_VERSION)

MESON_COMMON_ARGS = \
	-Db_lto=true \
	-Ddocs=disabled \
	-Dhelp=enabled \
	-Dlua_version=5.1 \
	-Ddefault_library=static \
	-Dzstd=disabled \
	-Dpython=disabled \
	-Dtests=disabled

MESON_HOST_ARGS += \
	$(MESON_COMMON_ARGS) \
	-Durl_backend=wget \
	-Dcrypto_backend=openssl

MESON_ARGS += \
	$(MESON_COMMON_ARGS) \
	-Durl_backend=libuclient \
	-Dcrypto_backend=$(BUILD_VARIANT) \
	-Dminimal=true

define Package/apk/conffiles
/etc/apk/repositories.d/customfeeds.list
endef

Package/apk-mbedtls/conffiles = $(Package/apk/conffiles)
Package/apk-openssl/conffiles = $(Package/apk/conffiles)

define Package/apk/default/install
	$(INSTALL_DIR) $(1)/lib/apk/db

	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/apk $(1)/usr/bin/apk

	$(INSTALL_DIR) $(1)/etc/apk/repositories.d
	$(INSTALL_DATA) ./files/customfeeds.list $(1)/etc/apk/repositories.d/customfeeds.list
endef

Package/apk-mbedtls/install = $(Package/apk/default/install)
Package/apk-openssl/install = $(Package/apk/default/install)

# apk 的目标变体 meson 配置也会 find_program('lua5.1')，但 HOST_BUILD_DEPENDS
# 只作用于 host 构建。部分 CI 只跑 packages（不跑 tools/install 里的 lua/host），
# 导致 "Program 'lua5.1' not found"（run 46601327680）。这里在目标构建前显式
# 把 lua/host 补上；已有 stamp 时是空操作，不影响常规固件编译。
#
# 注意：openwrt/actions-shared-workflows 的 packages 构建（Build all core
# packages，run 47764433462）用的是裁剪的 make 入口，顶层并未注册
# package/utils/lua/host 这个目标，直接调用会
#   No rule to make target 'package/utils/lua/host'. Stop.
# 导致 apk-openssl 的 .prepared 失败。先用 -n 探测目标是否可用，可用才真正
# 构建 lua/host；不可用时跳过（此时 lua5.1 由 host stamp 或系统提供），
# 两种情况都能编译通过。
define Build/Prepare
	$(call Build/Prepare/Default,)
	@if $(MAKE) -C $(TOPDIR) -n package/utils/lua/host >/dev/null 2>&1; then \
		$(MAKE) -C $(TOPDIR) package/utils/lua/host; \
	else \
		echo "lua/host 目标在当前 make 入口不可用，跳过（依赖已有 stamp / 系统 lua5.1）"; \
	fi
endef

$(eval $(call BuildPackage,apk-mbedtls))
$(eval $(call BuildPackage,apk-openssl))
$(eval $(call HostBuild))
