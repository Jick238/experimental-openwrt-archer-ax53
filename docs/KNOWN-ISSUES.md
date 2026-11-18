# Open investigations

Current assessment: 2026-11-19, using hardware observations through 2026-11-15.

- **Warm reboot and recovery:** historical software restarts sometimes lost management. The first restart during the integrated upgrade ran the old kernel; it does not test the new shutdown fixes. Cold boot of the new kernel succeeded after failsafe recovery. Controlled warm reboot, module reload and firmware-crash recovery remain unvalidated.
- **Fresh-overlay configuration restore:** the config archive was found unconsumed on the newly created data volume. Manual standard configuration restoration and `mount_root done` were required. This does not identify the original boot failure or validate generic sysupgrade.
- **Memory/buffering:** 953/954 limits remain experimental. At roughly 25.5 hours, OOM/allocstall counters were zero, but three accumulated external-radio RXDMA overflows, nonzero Wi-Fi RX errors and software drops were observed. No controlled baseline establishes their cause or the throughput impact.
- **Ethernet learning and flow control:** neutral VID0 IVL/PVID handling replaces the old board-specific translation. PAUSE and ingress-discard counters are nonzero; ingress policy discards must not automatically be classified as client packet loss. Correlate forwarding tables and packets during a failure.
- **Radio errors and client connectivity:** increasing FCS/MPDU/reordering counters need per-client and RF correlation. Aggregate counters alone do not establish application loss or implicate reduced buffers. Short clean router-originated probes do not prove client stability.
- **Regulatory behavior:** historical firmware-supplied NO-HE flags were seen. They were not a demonstrated channel-36 wireless-regdb prohibition. HE20/HE160 operation was later observed, without establishing general country/firmware compatibility. Follow local regulatory requirements.
- **Reproduction:** automatic native calibration extraction, clean-image hardware acceptance, full enclosure jack mapping, routed WAN/NAT, generic installation and automatic recovery remain incomplete.

The mac80211 key-upload deferral has intentional SW_CRYPTO_CONTROL exclusions; it is not a blanket key-installation repair for ath11k. Runtime Q6 removal, fault injection and resource cleanup need further hardware tests. No claim of official support or production reliability is made.
