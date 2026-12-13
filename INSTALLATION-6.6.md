# crDroid 13.2 — Kernel 6.6 Installation Guide

## Supported devices

- Redmi 13C (gale)
- POCO C65 (gust)
- Redmi 13C NFC

## Requirements

- Unlocked bootloader.
- Android 15 stock firmware.
- Latest Android SDK Platform Tools.
- Backup of all important data.

Warning: Clean installation will erase all user data.
This is an experimental build. Do not relock the bootloader.

## Downloads

Download the ROM and the following images from:

https://github.com/dewil-dev/crdroid_gale_releases/releases/tag/v13.2-k66-beta.1

- lk.img
- boot.img
- vendor_boot.img
- ROM ZIP

## Installation

### 1. Reboot into Fastboot

adb reboot bootloader

Alternatively, hold Volume Down + Power.

Check the connection:

    fastboot devices

### 2. Flash the boot stack

    fastboot flash lk lk.img
    fastboot flash boot boot.img
    fastboot reboot bootloader

Wait until the device returns to Fastboot mode.

### 3. Flash recovery

    fastboot flash vendor_boot vendor_boot.img

Reboot into recovery using Volume Up + Power.

Do not boot into the system before installing the ROM.

### 4. Format data

In recovery:

- Select Factory Reset.
- Select Format data / factory reset.
- Confirm the operation.
- Return to the main menu.

### 5. Install crDroid

Select Apply Update > Apply from ADB.

Run:

    adb sideload crDroidAndroid-17.0-20261213-gale-v13.2.zip

Wait until installation completes successfully.

### 6. Reboot

Select Reboot system now.

Enjoy crDroid!

## Important notes

- Stop immediately if any flashing command fails.
- Do not mix kernel 4.19 and kernel 6.6 boot images.
- GApps are not included.
- Hardware functionality is pending testing.

## References

Installation procedure adapted from the official LineageOS guide:

- https://wiki.lineageos.org/devices/gale/install/variant1/
- https://wiki.lineageos.org/devices/gale/install/variant2/
- https://wiki.lineageos.org/devices/gale/install/variant3/
