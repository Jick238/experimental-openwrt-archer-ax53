# Source reproduction

Check out OpenWrt commit `3ab520425b127d66617bfeb1e2805b4f20109f95`, then run this repository's `scripts/apply-to-openwrt.sh /path/to/openwrt`. It checks the pinned revision and checks both patches together before applying them. Start with a clean tree; do not add old standalone 797/798 patches or duplicate 952–955 patches.

Select qualcommax / ipq50xx / TP-Link Archer AX53 v1. The profile uses FIT `config@mp02.1`, LZMA, 128 KiB eraseblocks, 2048-byte pages, 128 MiB NAND and a 43008 KiB slot. Build a NAND-only image with initramfs output disabled; inspect the FIT and confirm the actual kernel and rootfs sizes before any device operation.

Select the appropriate `ath11k-firmware-ipq5018-qcn6122` firmware family and its dependencies. Supply calibration extracted from the same physical AX53 (HARDWARE.md); automatic extraction is not included. Select LuCI and desired userspace packages separately. Optional generic monitoring scripts are under `monitoring/`; configure private remote destinations locally.

The 0002 patch installs kernel/wireless patches into the OpenWrt source tree and updates the mac80211 package release. It includes the experimental 953/954 buffer limits; do not apply them a second time. These build-wide limits can reduce burst capacity and throughput.

This is a reproducible **source patch stack**, not a complete reproduction of the privately tested firmware image: firmware/calibration, package selections and local overlay inputs remain separate. No personal overlay, keys, calibration blobs, theme package or firmware binary is included.

## Early modules and installation

RTL8365MB is loaded before the writable overlay. A replacement module in overlay does not prove the new code is loaded; a matching rebuilt read-only rootfs and runtime verification are necessary. The integrated NAND update did replace that rootfs and the five checked driver-module hashes matched the new build.

A larger rootfs cannot be written into the old smaller UBI volume. The private device maintenance recreated the active kernel/rootfs/data volumes and restored configuration. Generic sysupgrade remains blocked; this document is not a deployment script or a factory installation guide. See VALIDATION.md and KNOWN-ISSUES.md.
