# Experimental OpenWrt for TP-Link Archer AX53 (EU) v1

Experimental port tested on one physical AX53 EU v1. Updated **2026-11-19**; latest documented device observations are from **2026-11-15**. Not official OpenWrt support or a ready-to-flash release. AX53 v2 is outside this project.

## Status

| Component | Observed result |
| --- | --- |
| Linux | aarch64 Linux 6.18.52; integrated stability build cold-booted from NAND |
| NAND | SquashFS root and persistent UBIFS overlay; updated kernel/rootfs readbacks matched build artifacts |
| Ethernet | RTL8367S, MDIO1 address 0x1d, CPU 2500base-x; bridged AP management and traffic verified |
| LAN jack mapping | Complete independent mapping against enclosure labels remains unvalidated |
| SSH / LuCI | Working after configuration recovery |
| 2.4 GHz | IPQ5018 ath11k AP enabled in HE20; traffic observed |
| 5 GHz | QCN6102-family radio; HE160 AP and HE client rates observed |
| Wi-Fi 6 | HE operation observed; not a general regional compatibility or stability guarantee |
| Warm reboot | New integrated kernel has not undergone a controlled warm-reboot acceptance test |
| Routing / NAT | Not validated; tested as a bridged access point |
| Memory | 256 MiB physical, Linux MemTotal 178.93 MiB; experimental RX/TX/monitor limits retained |
| Monitoring | Passive memory, queue/error and packet-loss telemetry; bounded remote receiver |
| Installation | Device-specific NAND maintenance succeeded with failsafe configuration recovery; generic sysupgrade remains deliberately blocked |

A follow-up reached approximately 25.5 hours uptime with no sampled OOM or allocation stalls. Ethernet FCS/symbol and hardware egress-discard counters were zero. Nonzero PAUSE, ingress-discard, software-drop and Wi-Fi RX error counters remain under investigation. These observations do not establish long-term reliability or prove the reduced buffers are free of side effects.

## Source basis and changes

Pinned OpenWrt commit: [`3ab520425b127d66617bfeb1e2805b4f20109f95`](https://github.com/openwrt/openwrt/tree/3ab520425b127d66617bfeb1e2805b4f20109f95), target `qualcommax/ipq50xx`.

- `0001`: AX53 DTS, image profile, bridged AP defaults and sysupgrade refusal guard.
- `0002`: early IPQ5018 GMAC/UNIPHY setup; RTL8365mb neutral-VLAN IVL/PVID handling; Q6 remoteproc bounds, failed-start/dead-root cleanup and resource lifetimes; SMP2P cached-state reset/serialization and AX53 SSR acknowledgement; ath11k wake-CE balancing; experimental memory limits and regulatory-event diagnostics; mac80211 key-upload deferral with limited driver applicability.

The previous standalone 797 SerDes-deferral patch and AX53-specific VLAN translation are superseded alternatives. Do not stack them with this series. Upstream authorship and patch descriptions are retained in the nested patches. See [build notes](docs/BUILD.md), [validation](docs/VALIDATION.md) and [worklog](docs/WORKLOG.md).

## Hardware and calibration

IPQ5018 provides 2.4 GHz. The external radio is documented as QCN6102; the OpenWrt QCN6122-compatible binding and firmware family are shared with QCN6102 boards. The binding name alone does not identify the silicon.

The AX53 uses Q6 root, internal PD1 and external PD2 (`wifi@b00a040`); `wifi@b00b040` stays disabled. Memory mode is 2. WCSS reserves 48 MiB; other firmware/kernel reservations further reduce Linux-visible memory. Driver buffer reductions affect allocations, not MemTotal.

Native calibration must come from the same physical device: IPQ5018 at ART + 0x1000 and external radio at ART + 0x26800, each 0x20000 bytes. Automatic ART extraction is not included. Firmware/calibration dependencies must be supplied explicitly; the profile alone is not a complete working image recipe. See [hardware notes](docs/HARDWARE.md).

## Installation boundaries

No generic flashing command or binary release is provided. A specific updated device required verified backups, resizing/recreating UBI volumes and failsafe configuration restoration. The new rootfs exceeded the old volume capacity. This is not validation of factory-web installation or general sysupgrade safety.

Keep ART, bootloader, boot environment and recovery options intact. A retained stock slot does not guarantee automatic fallback after a kernel starts and hangs. Button-triggered TFTP recovery can write flash and is not equivalent to initramfs boot. See [known issues](docs/KNOWN-ISSUES.md).

Raw backups, calibration, personal configurations, credentials, keys, packet captures and client identities are excluded. This repository concerns AX53/OpenWrt development, not household configuration.

## References

- https://openwrt.org/inbox/toh/tp-link/archer_ax53_eu_1.0
- https://github.com/defencore/openwrt_tp-link_archer_ax53_eu_1.0
- https://github.com/kuncy7/openwrt-ax55-v1
- https://samuzora.com/posts/ax53/archer-ax53
- https://forum.openwrt.org/t/add-support-for-tp-link-ax53/190809

OpenWrt/Linux work retains its licenses and authorship; see COPYING and patch SPDX identifiers.
