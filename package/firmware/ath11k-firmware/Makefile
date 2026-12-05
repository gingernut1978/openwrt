#
# Copyright (C) 2022 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=ath11k-firmware
PKG_SOURCE_DATE:=2024-10-14
PKG_SOURCE_VERSION:=15f050122da5ef5bef2cc8c7c19dfb7f98060a49
PKG_MIRROR_HASH:=e7a89d1570f32552ade539376181494724b5eafb31d00451ff2dcf5a2922a0cb
PKG_RELEASE:=3

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://git.codelinaro.org/clo/ath-firmware/ath11k-firmware.git

PKG_LICENSE_FILES:=LICENSE.qca_firmware

PKG_MAINTAINER:=Robert Marko <robimarko@gmail.com>

include $(INCLUDE_DIR)/package.mk

RSTRIP:=:
STRIP:=:

ATH11K_LEGACY_FW_NAME:=ath11k-legacy-firmware
ATH11K_LEGACY_FW_DATE:=2024-03-14
ATH11K_LEGACY_FW_RELEASE:=795809c7
ATH11K_LEGACY_FW_SUBDIR:=$(ATH11K_LEGACY_FW_NAME)-$(ATH11K_LEGACY_FW_DATE)~$(ATH11K_LEGACY_FW_RELEASE)
ATH11K_LEGACY_FW_SOURCE=$(ATH11K_LEGACY_FW_SUBDIR).tar.zst
ATH11K_IPQ9574_SUBDIR:=ath11k-firmware/IPQ9574/hw1.0/2.9.0.1/WLAN.HK.2.9.0.1-01890-QCAHKSWPL_SILICONZ-1

define Download/$(ATH11K_LEGACY_FW_NAME)
	FILE:=$(ATH11K_LEGACY_FW_SOURCE)
	PROTO:=git
	URL:=https://github.com/quic/upstream-wifi-fw.git
	SOURCE_VERSION:=795809c7041582bd51bdfaa1f548b916ae8d4382
	MIRROR_HASH:=b55bf7204543c7ba87876e84788239b0e47ad62434c5b0d1169526cde36a9daa
	SUBDIR:=$(ATH11K_LEGACY_FW_SUBDIR)
endef
$(eval $(call Download,$(ATH11K_LEGACY_FW_NAME)))

# IPQ6018 WLAN.HK.2.12-01460-QCAHKSWPL_SILICONZ-1, from qosmio/upstream-wifi-fw.
# Fetched file by file at a pinned commit, so that the build does not clone
# the whole ~230 MB repository. Same blobs as DD-WRT r61739.
ATH11K_IPQ6018_FW_NAME:=ath11k-firmware-ipq6018-2.12
ATH11K_IPQ6018_FW_DATE:=2025-12-12
ATH11K_IPQ6018_FW_REV:=be73caf31b0a9f22a6fb4f8068ae2bcc22a18cd3
ATH11K_IPQ6018_FW_SUBDIR:=$(ATH11K_IPQ6018_FW_NAME)-$(ATH11K_IPQ6018_FW_DATE)~$(call version_abbrev,$(ATH11K_IPQ6018_FW_REV))
ATH11K_IPQ6018_FW_URL:=https://raw.githubusercontent.com/qosmio/upstream-wifi-fw/$(ATH11K_IPQ6018_FW_REV)/ath11k-firmware/IPQ6018/hw1.0/testing/2.12/WLAN.HK.2.12-01460-QCAHKSWPL_SILICONZ-1/

# <file>:<sha256>
ATH11K_IPQ6018_FW_FILES:= \
	m3_fw.b00:2bf6b01a62cd2c88586239e7f820bc8cdaae34805ac02e227edc016588090390 \
	m3_fw.b01:05f003cc6b70cb6ac1993137aeae81504f5d0214f242fe93ea06e493e3813d67 \
	m3_fw.b02:445bccb9941151efbc70c9e0e1df1b61b5eda44ddbc9882de07f4fa497633086 \
	m3_fw.flist:5da7a8d5416d198cf78aae4e941b1c42ee08079c86b6c60f7a6e4e1851375a6e \
	m3_fw.mdt:c119aa0a4a8f24db62abe2c49f973ef1a76dd0261ad3102a734cd6e6be18130b \
	q6_fw.b00:1b9f47db9afb583c7e48382f67945ac0f86edf256f8b331d30162e7de51f60e4 \
	q6_fw.b01:a31642f8b75bb5a8ee084e69a092140333247884d633b396a399c3e9ace6c97e \
	q6_fw.b02:56acf3bfa4e9ce9740b7a34b7d76a04c856cab53446efcbc2840ae538a5fad4b \
	q6_fw.b03:dce86e018cccd5470a91f7d5f127c484effab521731c3beada9db51d26dc781d \
	q6_fw.b04:f2bb3a4586b06f7a8d41dba85be168e533fca59493eb4cb0bdf5193ada6fa602 \
	q6_fw.b05:8358abaf109acbeeb08075a62557108f1b948d500ab2bc522f673c132be761db \
	q6_fw.b07:7818950b4bdc879f7c846bb6ed3c62d30e4c127086e13452acd99cbd1a17199a \
	q6_fw.b08:a88590a4c626b25b99693dc2ca6c478a721fa60e35e13502a4b6ea2642c60ee1 \
	q6_fw.flist:8a077a1eeeccbbf95595fe2c282badad87217b5de3db4eeab93315c89a56b281 \
	q6_fw.mdt:22214baa08b3316e710b2b6cf7d1a0be570e9a5398eb17720a9cdd600bcc7dbd

define ath11k-ipq6018-fw-download
  define Download/$(ATH11K_IPQ6018_FW_NAME)-$(1)
    FILE:=$(ATH11K_IPQ6018_FW_SUBDIR)-$(1)
    URL:=$(ATH11K_IPQ6018_FW_URL)
    URL_FILE:=$(1)
    HASH:=$(2)
  endef
  $$(eval $$(call Download,$(ATH11K_IPQ6018_FW_NAME)-$(1)))
endef

ATH11K_IPQ6018_FW_FILENAMES:=$(foreach f,$(ATH11K_IPQ6018_FW_FILES),$(word 1,$(subst :, ,$(f))))

$(foreach f,$(ATH11K_IPQ6018_FW_FILES),$(eval $(call ath11k-ipq6018-fw-download,$(word 1,$(subst :, ,$(f))),$(word 2,$(subst :, ,$(f))))))

define Package/ath11k-firmware-default
  SECTION:=firmware
  CATEGORY:=Firmware
  URL:=$(PKG_SOURCE_URL)
  DEPENDS:=
endef

define Package/ath11k-firmware-ipq5018-qcn6122
$(Package/ath11k-firmware-default)
  TITLE:=IPQ5018/QCN6122 ath11k firmware
endef

define Package/ath11k-firmware-ipq6018
$(Package/ath11k-firmware-default)
  TITLE:=IPQ6018 ath11k firmware
endef

define Package/ath11k-firmware-ipq9574
$(Package/ath11k-firmware-default)
  TITLE:=IPQ9574 ath11k firmware
  URL:=https://github.com/quic/upstream-wifi-fw
  LICENSE:=LicenseRef-QuIC
  LICENSE_FILES:=../$(ATH11K_LEGACY_FW_SUBDIR)/ath11k-firmware/LICENSE.md
endef

define Build/Clean
	$(call Build/Clean/Default,)

	rm -rf \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR) \
		$(BUILD_DIR)/$(ATH11K_IPQ6018_FW_SUBDIR)
endef

define Build/Prepare
	$(call Build/Prepare/Default,)

	$(TAR) -C $(BUILD_DIR) -xf $(DL_DIR)/$(ATH11K_LEGACY_FW_SOURCE)
	$(INSTALL_DIR) $(BUILD_DIR)/$(ATH11K_IPQ6018_FW_SUBDIR)/hw1.0
	for f in $(ATH11K_IPQ6018_FW_FILENAMES); do \
		$(CP) $(DL_DIR)/$(ATH11K_IPQ6018_FW_SUBDIR)-$$$$f \
			$(BUILD_DIR)/$(ATH11K_IPQ6018_FW_SUBDIR)/hw1.0/$$$$f || exit 1; \
	done
endef

define Build/Compile

endef

define Package/ath11k-firmware-ipq5018-qcn6122/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/IPQ5018/hw1.0
	$(INSTALL_DATA) \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR)/ath11k-firmware/IPQ5018_QCN6122_QCN6122/hw1.0/2.7.0.1/WLAN.HK.2.7.0.1-01744-QCAHKSWPL_SILICONZ-1/*.* \
		$(1)/lib/firmware/ath11k/IPQ5018/hw1.0/
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/QCN6122/hw1.0
	$(INSTALL_DATA) \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR)/ath11k-firmware/IPQ5018_QCN6122_QCN6122/hw1.0/2.7.0.1/WLAN.HK.2.7.0.1-01744-QCAHKSWPL_SILICONZ-1/qcn6122/*.* \
		$(1)/lib/firmware/ath11k/QCN6122/hw1.0/
endef

define Package/ath11k-firmware-ipq6018/install
	$(INSTALL_DIR) $(1)/lib/firmware/IPQ6018
	$(INSTALL_DATA) \
		$(BUILD_DIR)/$(ATH11K_IPQ6018_FW_SUBDIR)/hw1.0/q6_fw.* \
		$(BUILD_DIR)/$(ATH11K_IPQ6018_FW_SUBDIR)/hw1.0/m3_fw.* \
		$(1)/lib/firmware/IPQ6018/
endef

define Package/ath11k-firmware-ipq9574/install
	$(INSTALL_DIR) $(1)/lib/firmware/IPQ9574
	$(INSTALL_DATA) \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR)/$(ATH11K_IPQ9574_SUBDIR)/q6_fw.mdt \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR)/$(ATH11K_IPQ9574_SUBDIR)/q6_fw.b?? \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR)/$(ATH11K_IPQ9574_SUBDIR)/m3_fw.mdt \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR)/$(ATH11K_IPQ9574_SUBDIR)/m3_fw.b?? \
		$(1)/lib/firmware/IPQ9574/
	$(INSTALL_DIR) $(1)/usr/share/licenses/ath11k-firmware-ipq9574
	$(INSTALL_DATA) \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR)/ath11k-firmware/LICENSE.md \
		$(BUILD_DIR)/$(ATH11K_LEGACY_FW_SUBDIR)/$(ATH11K_IPQ9574_SUBDIR)/Notice.txt \
		$(1)/usr/share/licenses/ath11k-firmware-ipq9574/
endef

$(eval $(call BuildPackage,ath11k-firmware-ipq5018-qcn6122))
$(eval $(call BuildPackage,ath11k-firmware-ipq6018))
$(eval $(call BuildPackage,ath11k-firmware-ipq9574))
