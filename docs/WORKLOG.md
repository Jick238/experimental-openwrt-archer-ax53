# Public worklog

## 2026-09-30 / 2026-10-01 — additional memory reductions and diagnostics

- Built the pinned OpenWrt tree with existing 953 RX reductions plus 954 TX
  completion/monitor reductions and original PR25153 Realtek boot patch.
- Verified FIT kernel/DTB hashes, target configuration, available kernel
  UBI volume capacity and matching module ABI. Saved current kernel,
  modules, environment and configuration privately before installation.
- Updated the active UBI kernel volume and matching modules; kept the old
  read-only rootfs and current overlay configuration. Did not write ART,
  bootloader, stock slot or boot environment in this update. This was a
  device-specific update, not generic sysupgrade: the sysupgrade guard remains.
- One ordinary warm reboot returned. Both APs, Q6 root/PD1/PD2, SSH and
  LuCI were accessible; initial OOM/allocstall and RX/TCL overflow counters
  were zero. Longer-term stability remains open.
- Detected an early-module issue: the old ROM Realtek driver is loaded
  before overlay. The patched callback is absent in live kallsyms.
  Accordingly, the Ethernet patch is built but not active in this test.
- Installed passive health telemetry without rebooting or reloading Wi-Fi.
  Logs are stored on the Armbian disk, rotated at 8 MiB with seven backups;
  recording pauses below 256 MiB free disk. No raw telemetry, device
  calibration or credentials are public.

### Next evidence

Observe memory and counter trends under normal client traffic, correlate
failures with gateway/Internet/host probes and firmware messages, and perform
controlled throughput comparisons before attributing effects to pool sizes.
Prepare a validated rootfs update to activate the early Realtek module;
one successful boot does not close the intermittent reboot investigation.

## 2026-10-01 — development status documentation

Updated the README to reflect both operational radios, experimental buffer
reductions, physical versus Linux-visible RAM, durable diagnostic telemetry,
and the limitation of updating an early-loaded driver through overlay alone.
Public documentation covers AX53/OpenWrt development and validation; personal
network configuration and client-specific incidents are outside its scope.


## 2026-11-19 — Integrated stability source and updated hardware observations

Published the source stack built on 2026-11-12 and installed on one AX53 on 2026-11-14. Replaced obsolete SerDes/board-specific FDB approaches with early GMAC/UNIPHY and neutral-VLAN handling; added Q6/SMP2P lifetime/restart changes and wake-CE balancing while retaining experimental memory limits. Source reproduction checks cover20files.

The full NAND image and matching early-boot modules were verified on the device. Failsafe configuration recovery was required; ordinary cold boot then succeeded. Both APs and HE client rates, LuCI and network probes were observed. Approximately25.5hours uptime without sampled OOM is documented, alongside nonzero error/discard/PAUSE counters. Warm reboot from the new kernel remains untested. See VALIDATION.md and KNOWN-ISSUES.md. No private device settings, firmware/calibration blobs or raw telemetry published.
