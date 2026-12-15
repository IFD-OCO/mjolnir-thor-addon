# HDX Pack v6 for Mjölnir 1.0 (thor only)

Unofficial add-on by IFD-OCO for the December 9 build (December 10 rebuild). Changes WLAN startup, kernel logging, relabeling and interactive CPU settings. Enables screen-off software PNO. No charging profile.

**What changed since v5:** SELinux relabeling at boot is split into three jobs (`/sys`, `/sys/devices`, `/sys/devices/virtual`). Every comment in the installed files is now in English. Nothing else changed.

**Tested on one thor (December 15, 2026):** removing v5 and installing v6, then uninstalling and reinstalling, all passed. With the final ZIPs, `boot_completed` was 47.2 s with v6 and 61.4 s without. Timed separately, the relabeling split cut the coldboot wait by about 0.4 s.

**Upgrading:** v6 is not an in-place upgrade. Remove v5 (or v4) first with the uninstall ZIP for that exact build. The v6 ZIPs stop without changing anything if they find an older pack.

Read README.md for the exact ROM hash and TWRP 3.5.0_9-0 requirements. Back up System and data, record the original Wi-Fi flag and verify both recovery ZIPs against SHA256SUMS. To remove v6, flash its matching uninstall ZIP, reboot and restore the flag. Do not flash the BusyBox source ZIP. Flash at your own risk.
