# Integrated stability validation

## Source and build

The published series was checked against the pinned OpenWrt Git index, then all 20 resulting files were compared byte-for-byte with the build source. This validates patch application and source reproduction, not hardware behavior on another board.

Before the device update, kernel/mac80211 prepare and targeted compilation succeeded. Final kernel changes and the wireless stack replayed with zero fuzz. GCC 14.4 analysis covered six kernel translation units. An analysis-only rproc ownership model detected an old clock-error-path leak and did not report that defect after the lifetime fix. No diagnostic is not a proof of universal memory safety; runtime fault injection remains outstanding. Some wireless diagnostics also existed in the baseline; unsuccessful cppcheck parsing was not counted as a clean result.

The complete NAND-only firmware built successfully. FIT hashes/load/entry/configuration, DTS enablement, calibration presence and packaging checks passed. A rejected intermediate initramfs-contaminated kernel was never deployed. An ELF dependency scan found no missing libraries across 182 image executables/libraries; it is not a complete ABI or runtime test.

## Device observations

On one AX53 EU v1, a device-specific NAND update was followed by failsafe configuration recovery and a successful ordinary cold boot. Kernel/rootfs readbacks and five driver-module hashes matched the prepared image; ART and boot environment readbacks were unchanged. Both APs, HE client rates, LuCI, DNS and Internet probes were observed. Remote monitoring receipt was verified.

The follow-up reached about 25.5 hours uptime. OOM/allocstall and sampled Ethernet FCS/symbol errors were zero. Software drops, PAUSE, ingress policy discards and radio RX errors were nonzero and retained for investigation. Warm reboot from the new kernel, long-term roaming, controlled throughput and comparison with original buffer sizes were not validated.

These results do not justify a generic installation command or a production-ready release.
