# RTL8189FS for OpenWrt

OpenWrt kernel package feed for the Realtek RTL8189FS SDIO WiFi driver used by FiberHome HG680P and other Amlogic S905X boxes. The driver source is fetched from the pinned upstream commit `786a5816a3731d57aee9eaa97744b89c4b799417`; the kernel 6.12 cfg80211 and concurrent-mode changes are maintained in `rtl8189fs/patches/`.

## Add the package feed

From an OpenWrt source tree, add this feed to `feeds.conf.default`:

```text
src-git rtl8189fs https://github.com/erul4/rtl8189fs-openwrt.git
```

Then install and select the package:

```sh
./scripts/feeds update rtl8189fs
./scripts/feeds install -p rtl8189fs rtl8189fs
make menuconfig
```

Select `Kernel modules → Wireless Drivers → kmod-rtl8189fs`, then build it:

```sh
make package/feeds/rtl8189fs/rtl8189fs/compile V=s
```

The package builds `8189fs.ko` through OpenWrt's kernel Kbuild, installs it under `/lib/modules`, depends on `kmod-cfg80211`, and configures module autoload.

## Automated build and release

GitHub Actions builds the module against Ophub's prepared ARM64 headers for `6.12.119-ophub` on pull requests and manual runs. A manual run can select another Ophub kernel version that has a matching header archive in the `ophub/kernel` `kernel_stable` release. The build verifies the header checksum and module vermagic, then uploads the `.ko`, SHA-256 checksum, and build metadata.

Push a version tag such as `v1.0.0` to create a GitHub Release with those build artifacts attached. Tag releases currently target `6.12.119-ophub`.

## Kernel ABI requirement

Build this package in the exact OpenWrt kernel build tree used by the image that will load it. The module must match that kernel's version, configuration, symbol versions, architecture, and vermagic. A successful compile alone does not prove runtime compatibility.

The HG680P builder in this workspace replaces the OpenWrt kernel with Ophub's `6.12.119-ophub` kernel during image packaging. A package built against the builder's ordinary OpenWrt kernel tree will not automatically match that replacement kernel. For that image, use the prepared Kbuild tree and symbol metadata for the exact Ophub kernel, or build the firmware and module against the same kernel build. Do not install a module built for a different kernel version.

## Patches and upstream source

- `100-cfg80211-kernel-6.12.patch` adapts the driver's monitor-channel callback signature and passes AP channel settings through modern cfg80211.
- `101-concurrent-mode-config.patch` makes concurrent interface mode opt-in in the vendor Makefile.

The upstream source is GPL-2.0. See [README-ARMBIAN.md](README-ARMBIAN.md) for the original Armbian installation notes. This OpenWrt feed does not use that installer.
