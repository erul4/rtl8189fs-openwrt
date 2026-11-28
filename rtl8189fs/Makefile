include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk
include $(INCLUDE_DIR)/package.mk

PKG_NAME:=rtl8189fs
PKG_VERSION:=1.0.0
PKG_RELEASE:=1
PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/gustiarto/rtl8189fs-armbian.git
PKG_SOURCE_DATE:=2026-08-05
PKG_SOURCE_VERSION:=786a5816a3731d57aee9eaa97744b89c4b799417
PKG_SOURCE_SUBDIR:=$(PKG_NAME)-$(PKG_VERSION)
PKG_BUILD_DIR:=$(KERNEL_BUILD_DIR)/$(PKG_SOURCE_SUBDIR)
PKG_LICENSE:=GPL-2.0-only
PKG_BUILD_PARALLEL:=1

define KernelPackage/rtl8189fs
  SUBMENU:=Wireless Drivers
  TITLE:=Realtek RTL8189FS SDIO WiFi driver
  DEPENDS:=+kmod-cfg80211
  FILES:=$(PKG_BUILD_DIR)/8189fs.ko
  AUTOLOAD:=$(call AutoLoad,50,8189fs)
endef

define KernelPackage/rtl8189fs/description
 Out-of-tree Realtek RTL8189FS SDIO driver for Amlogic S905X devices such as HG680P.
endef

define Build/Compile
	+$(KERNEL_MAKE) M="$(PKG_BUILD_DIR)" CONFIG_RTL8189FS=m modules
endef

$(eval $(call KernelPackage,rtl8189fs))
