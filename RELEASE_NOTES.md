# HDX Pack v5 for Mjölnir 1.0 (thor only)

Unofficial add-on by IFD-OCO for the December 9 build (December 10 rebuild). Changes WLAN startup, kernel logging, relabeling and interactive CPU settings. Enables screen-off software PNO. No charging profile.

**Tested on one thor (December 15, 2026):** removing v4, installing v5, uninstalling and reinstalling all passed. Boot completed in 47.3 s with v5 and 61.7 s without; screen-off Wi-Fi reconnected in 6 s. The overlay now uses `io.github.ifd_oco.hdx.swpno`. If you installed v4, first use its matching uninstaller and restore your previous Wi-Fi DeviceConfig value. Do not mix versions.

Read README.md for the exact ROM hash and TWRP 3.5.0_9-0 requirements. Back up System and data, record the original flag and verify both recovery ZIPs against SHA256SUMS. To remove v5, flash its matching uninstall ZIP, reboot and restore the flag. Do not flash the BusyBox source ZIP. Flash at your own risk.
