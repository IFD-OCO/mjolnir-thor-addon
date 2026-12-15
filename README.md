# HDX Pack v5 for Kindle Fire HDX 7 (thor)

An unofficial TWRP add-on by **IFD-OCO** for [Mjölnir 1.0 by KickinthenuT](https://github.com/KickinthenuT/Mjolnir-thor/releases/tag/v1.0). Thanks to KickinthenuT for the ROM and to ggow for the recovery. This project is not affiliated with the ROM author.

**Not on Mjölnir yet?** The ROM ZIP does not fit the stock thor partition layout. The companion [Fire HDX 7 thor runbook](https://github.com/IFD-OCO/fire-hdx-thor-runbook) covers unlock, TWRP, repartitioning and installing Mjölnir 1.0.

**Thor only. Flash at your own risk.** A failed flash can prevent Android from booting or cause data loss. Do not use on apollo, the December 14 final, another ROM archive or a modified System.

## Check compatibility

Use an unlocked **thor** with **TWRP 3.5.0_9-0** and a clean System from the exact build below. Check the original ROM ZIP on a trusted computer. The version number alone is not enough.

- Mjölnir 1.0, LineageOS 23.2 / Android 16, `23.2-20261209-UNOFFICIAL-thor` (December 9 release, December 10 rebuild).
- `Mjolnir-1.0-thor.zip` SHA-256: `5c208516a82aece24e0fb84ce0e0db67480fb04b95ab7815470d7b6e49e8d6c3`.
- The v5 ZIPs are a matched pair, not an in-place upgrade.

### If you already installed v4

Use **the exact uninstall ZIP paired with your v4 build** in TWRP. Do not use either v5 ZIP on top of v4. Although the filename is still `HdxSwPno.apk`, the overlay and its expected hash differ. Do not bypass the check, remove the APK by hand or erase the backup.

Reboot Android, confirm the old pack is gone and restore the Wi-Fi DeviceConfig value recorded **before v4** (see "Remove in two steps"). Only then start from the clean System below. If the old uninstaller is unavailable, restore your known-good clean System backup first. If you do not know the original setting, stop rather than guessing.

## Changes

- **Boot:** load WLAN in a separate service, detach the HSIC host first if bound, run SELinux relabeling in parallel and reduce kernel console output. Fewer diagnostics may be visible.
- **CPU:** set the interactive governor's `hispeed_freq` to 1728000, `go_hispeed_load` to 75 and `target_loads` to 80, with a 500 ms input boost. No charging profile.
- **Wi-Fi:** enable software preferred network offload (PNO) to look for saved networks when disconnected with the screen off. A signed overlay sets `config_wifiSwPnoEnabled`. A startup script checks `wifi/software_pno_enabled` and sets it to `true` if needed. Scanning may increase standby drain.

## Test scope

One simulated v5 install and uninstall passed on a PC with neither awk nor sha256sum in the test PATH. Mounts were simulated, and Python verified hashes in place of the ARM executable.

### v5: one thor, December 15, 2026

On the ROM and recovery above, v4 was first removed with its matching uninstaller, then v5 was installed, uninstalled and reinstalled. All steps passed.

| Step | Android `boot_completed` | What was verified |
| --- | ---: | --- |
| Remove v4, install v5 | 47.3 s | Three original v4-era hashes restored, then all nine v5 target hashes matched. `[x] io.github.ifd_oco.hdx.swpno` was enabled. With the screen off, Software PNO started and Wi-Fi connected 6 s after Wi-Fi was turned on. |
| Uninstall | 61.7 s | Three original hashes restored, six additions removed. The overlay was gone, Android booted and Wi-Fi connected. The DeviceConfig flag stayed `true`, as described below. |
| Reinstall | 47.3 s | All nine hashes matched again. The screen-off reconnection test passed again (6 s). |

`config_wifiSwPnoEnabled` may not appear in `cmd overlay` config values right after boot. It appeared after Wi-Fi was turned off and on.

### Earlier v4 build: one thor, December 15, 2026

The install, uninstall and reinstall all passed on the ROM and recovery above.

| Step | Android `boot_completed` | What was verified |
| --- | ---: | --- |
| Install | 47.2 s | All nine target hashes matched. Software PNO started and Wi-Fi connected about 9 s after Wi-Fi was turned on with the screen off. |
| Uninstall | 61.6 s | Three original hashes restored, six additions removed. Android booted and Wi-Fi connected. The DeviceConfig flag stayed `true`. |
| Reinstall | 47.1 s | Android booted and the installed settings were checked again. |

These are individual boot markers, not power-button-to-ready times. The first boot took about 57 s by the external clock. Another startup task may have applied the same CPU values. The test did not isolate their effect or measure battery life.

**Known issue:** In both v4 and v5 tests, SELinux logged `avc: denied` when setting `vendor.hdx.wlan_loaded`. The tested build was permissive (`permissive=1`), so it did not block startup. Enforcing mode is untested and may block this operation.

## Before flashing

1. In an Android shell with permission to read DeviceConfig, run `device_config get wifi software_pno_enabled`. Save the result (`null`, `false` or `true`) off-device. Check `device_config list_local_overrides`. Stop if either command fails, the result is unclear or this key has a local override.
2. Back up System in TWRP and back up your data separately. Keep verified copies and the original ROM off-device. Confirm you can return to recovery.
3. Verify both recovery ZIPs against `SHA256SUMS` on a trusted computer and keep both available in recovery. The ZIPs are unsigned. Only the overlay APK is signed. **Do not flash the BusyBox source archive.**

## Install

1. Wait for TWRP to finish loading. Prefer System unmounted. Mount the actual userdata partition at `/data` read-write. Allow 32 MiB free in executable `/tmp` and 24 MiB each on System and `/data`. If the updater rejects the mount layout, unmount System in recovery rather than forcing a write.
2. Flash `hdx-pack-v5-install.zip`. Require `OK: install verified; System unmounted` or `OK: install verified; System restored ro`. Keep `/data/hdx-pack/backup` intact for removal.
3. Reboot Android. Run `cmd overlay list --user 0 com.android.wifi.resources` and look for `[x] io.github.ifd_oco.hdx.swpno`. Verify that the flag reads `true` and test screen-off reconnection to a saved network.

**If either ZIP fails or shows no result, stay in recovery.** Check recovery output and `/data/hdx-pack/v5.log` if available. Do not bypass checks or delete a pending transaction. Restore your known-good System backup if unsure. Automatic rollback cannot cover power loss or every storage error.

## Remove in two steps

1. Use the same recovery settings and flash `hdx-pack-v5-uninstall.zip`. Require `OK: uninstall verified; System unmounted` or `OK: uninstall verified; System restored ro`.
2. Reboot Android. Confirm `io.github.ifd_oco.hdx.swpno` is absent from the overlay list. **Removing the files does not reset DeviceConfig.** Check the flag and local overrides again. If it is still `true` with no intervening changes or overrides, restore the value you saved in the Android shell:

| Original value | Action |
| --- | --- |
| `null` | `device_config delete wifi software_pno_enabled` |
| `false` | `device_config put wifi software_pno_enabled false` |
| `true` | No change |

Reboot and read the value back. If the original value is unknown or anything else changed, do not guess.

## License and source

[MIT](LICENSE) covers only this project's original scripts. No ROM is bundled. The ROM, SDK tools, overlay APK and third-party software are outside that license.

Both recovery ZIPs run the unmodified [BusyBox 1.31.0 armv7l](https://busybox.net/downloads/binaries/1.31.0-defconfig-multiarch-musl/busybox-armv7l) from recovery RAM for SHA-256 checks. They do not install BusyBox in Android. Binary SHA-256: `cd04052b8b6885f75f50b2a280bfcbf849d8710c8e61d369c533acf307eda064`.

BusyBox is [GPLv2](https://busybox.net/license.html). Its license is included in each recovery ZIP. Distribute `busybox-1.31.0-armv7l-source.zip` alongside both ZIPs. It includes the [source tarball](https://busybox.net/downloads/busybox-1.31.0.tar.bz2), build log, configuration, build script, license and authors.
