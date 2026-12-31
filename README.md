# Redmi 9 India (cattail) bootloader and Magisk notes

These notes record the work performed on one Redmi 9 India handset. The
repository includes selected stock firmware assets and the Magisk-patched
boot image used on that handset. It excludes the raw security partition dump,
research files, and account credentials.

## Device

- Model: `M2006C3MII` (Redmi 9 India, codename `cattail`)
- Firmware: MIUI `V12.0.18.0.QCTINXM`, Android 10
- SoC: MediaTek MT6765
- Magisk: 31.1

## Verified result

The bootloader reported unlocked after reboot. The device booted Android with
`ro.boot.flash.locked=0`, `ro.boot.verifiedbootstate=orange`, and
`ro.boot.vbmeta.device_state=unlocked`. Magisk 31.1 was installed and
`adb shell su -c id` returned UID 0.

## Magisk boot image workflow

1. Obtain the stock boot image for the exact installed firmware build. Check
   its origin and hash before using it. Do not use a boot image from another
   Redmi 9 variant or firmware release.
2. Install Magisk on the handset and grant its requested storage access.
3. In Magisk, choose **Install → Select and Patch a File** and select the
   exact-build stock `boot.img`.
4. Copy the resulting `magisk_patched-*.img` to the computer.
5. Confirm the connected device and bootloader state:

   ```sh
   adb devices
   adb reboot bootloader
   fastboot devices
   fastboot getvar product
   fastboot getvar unlocked
   ```

6. Flash only the patched boot image made from the matching stock image, then
   reboot:

   ```sh
   fastboot flash boot magisk_patched.img
   fastboot reboot
   ```

7. After Android starts, open Magisk and approve the computer's shell access
   under **Superuser**, then verify:

   ```sh
   adb shell su -c id
   adb shell su -v
   ```

The successful run used the exact-build stock boot image and Magisk 31.1.

## Published firmware and image files

The stock files came from Xiaomi's fastboot archive for
`V12.0.18.0.QCTINXM`:

`https://cdnorg.d.miui.com/V12.0.18.0.QCTINXM/cattail_in_global_images_V12.0.18.0.QCTINXM_20220826.0000.00_10.0_in_b1c7409a05.tgz`

Archive MD5: `b1c7409a052beb47568e95111f81f366`.

| File | Size | SHA-256 |
| --- | ---: | --- |
| `assets/redmi9-cattail-v12.0.18.0-stock-boot.img` | 67,108,864 bytes | `5f7543e91c471a1b7e42f293099bdcea4581ad551579b26bc92e5ae390d3c304` |
| `assets/redmi9-cattail-v12.0.18.0-stock-preloader.bin` | 243,240 bytes | `ccf92c596b01c4fb9ee57741f8faced5c0089a8ad6cd1094afe9e68c06fb2711` |
| `assets/redmi9-cattail-v12.0.18.0-scatter.txt` | 18,428 bytes | `c8bc1241f40509690b7e11bb8e69d482fc9804d213bb8750153c55d8a07ba940` |
| `assets/redmi9-cattail-v12.0.18.0-magisk-31.1-patched-boot.img` | 67,108,864 bytes | `a86138513410aa584a506406440c3cdc63502b8b3c20e8df8834f4f7fd8526fd` |

The 8 MiB `seccfg-before-unlock.bin` device backup is deliberately excluded.
It is a raw per-device security partition and cannot be scrubbed while
preserving the backup. No other partition dump or personal account material is
included.

## Bootloader notes

The handset was put into MediaTek BROM and a device-specific MTKClient flow
was used during the work. A read-only GPT probe passed with one
`k62v1_64_bsp` preloader/DA combination, followed by a `seccfg unlock` write.
After reboot, the unlocked bootloader properties above were observed.

The stock `k65v1_64_bsp` preloader paired with the available DA stalled during
EMI setup and left the handset unresponsive until its battery connector was
reconnected. Do not repeat that pairing. The stock preloader is listed above;
the DA and raw partition backup are not included.

Xiaomi's account-based Mi Unlock flow was also prepared; the tool showed a
168-hour wait. Keep the same bound account and SIM/mobile data during such a
wait if using that official route.

## Scope

This repository is a device setup record. It contains no Quick Share
assessment, paper, exploit PoC, reverse-engineered source, APK, account data,
or raw security-partition backup.
