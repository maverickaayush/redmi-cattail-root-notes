# Redmi 9 India (cattail) bootloader and Magisk notes

These notes record the work performed on one Redmi 9 India handset. They do
not include firmware, partition dumps, patched images, research files, or
account credentials.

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
The local patched image and firmware files are intentionally not stored here.

## Bootloader notes

The handset was put into MediaTek BROM and a device-specific MTKClient flow
was used during the work. A read-only GPT probe passed with one
`k62v1_64_bsp` preloader/DA combination, followed by a `seccfg unlock` write.
After reboot, the unlocked bootloader properties above were observed.

The stock `k65v1_64_bsp` preloader paired with the available DA stalled during
EMI setup and left the handset unresponsive until its battery connector was
reconnected. Do not repeat that pairing. The preloader, DA, and partition
backup files are not included in this repository.

Xiaomi's account-based Mi Unlock flow was also prepared; the tool showed a
168-hour wait. Keep the same bound account and SIM/mobile data during such a
wait if using that official route.

## Scope

This repository is a device setup record. It contains no Quick Share
assessment, paper, exploit PoC, reverse-engineered source, APK, account data,
or device backup.
