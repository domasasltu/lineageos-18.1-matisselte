# LineageOS 18.1 for Samsung Galaxy Tab 4 LTE

Unofficial Android 11 build for the Samsung Galaxy Tab 4 10.1 LTE
(`SM-T535`, device `matisselte`).

## Download

Download the ZIP from the GitHub Release attached to this repository:

`lineage-18.1-20260817-UNOFFICIAL-matisselte.zip`

SHA-256:

`6470c2226621ded6e909edcd8b94d5ef11b52e441bc1921f19260ca87848b31d`

## Installation

1. Verify that recovery identifies the tablet as `SM-T535` / `matisselte`.
2. Back up personal data and EFS.
3. Boot the existing compatible TWRP recovery.
4. Select **Advanced > ADB Sideload** and run:

   ```powershell
   adb sideload lineage-18.1-20260817-UNOFFICIAL-matisselte.zip
   ```

5. Reboot to System from TWRP.

Do not flash the `recovery.img` contained in the package. This build is for
the LTE SM-T535 only; do not use it on T530, T531, or another tablet variant.

## Status

This is an unofficial test build, not a stable daily-use release. It includes
the repaired camera HAL/provider, Snap camera app, baseline rotation support,
LightningFast-safe I/O/zRAM tuning, and the experimental 1.5936 GHz CPU /
550 MHz GPU profile. Thermal controls remain enabled.
