TWRP Custom Recovery & Device Tree — Lava Play Ultra 5G (LXX521)

Unofficial Team Win Recovery Project (TWRP) device tree and custom recovery build for the Lava Play Ultra 5G (LXX521), powered by the MediaTek Dimensity 7300 (MT6878) running Android 15.
This repository provides the device configuration, build instructions, and usage notes for compiling and flashing TWRP custom recovery with internal storage decryption, fastbootd, and Generic System Image (GSI) support on the Lava Play Ultra 5G.

Device Specifications


Component	Details
Device Name
	Lava Play Ultra 5G
Model Number
	LXX521
SoC / Chipset
	MediaTek Dimensity 7300 (MT6878)
RAM / Storage
	6 GB / 8 GB RAM, 128 GB UFS 3.1
Display
	AMOLED, 1200 × 2400 pixels
Stock OS
	Android 15 (VNDK 14)
Recovery Base
	TWRP (Android 14/15 compatible tree)


Changelog & Latest Release Features

• Fixed Decryption: Internal storage (/data) decryption now works properly on Android 15 stock firmware.
• Fixed Fastbootd: fastbootd mode is fully functional, allowing GSI and dynamic partition images to be flashed via PC.
• Direct GSI Flashing: Enabled direct Generic System Image (.img) installation directly inside the TWRP interface.
• Fixed ADB Sideload: Resolved issues when flashing ZIP packages and custom ROMs via adb sideload.
• Tree Cleanup: Removed legacy dependencies for cleaner builds and improved stability.

Current Status

Working
• Boots cleanly into recovery without bootlooping
• Touchscreen and display rendering
• Internal storage decryption
• Direct GSI flashing & fastbootd support
• ADB sideload
• Partition backup & restore (NVRAM, NVDATA, PROINFO, NVCFG, boot, vendor_boot)

Important Flashing & Usage Notes

• Base Firmware: Tested on Android 15 stock firmware. Flash this recovery on top of an Android 15 stock base.
• Decryption Requirements: Remove your lockscreen PIN, pattern, or password before booting into TWRP to decrypt internal storage. If you upgrade your Android version later, wipe /metadata and format /data to re-enable decryption.
• Manual GSI Flashing (Terminal Fallback): If direct GSI installation fails through the TWRP UI, open Advanced > Terminal and run:
bash
flash_gsi /external_sd/lineageos23_arm64_ab.img
Use code with caution.
(General syntax: flash_gsi [PATH TO THE SOURCE GSI IMAGE] — replace the path with your actual .img file location).

Build Notes

Important: This device tree is specifically configured for the Lava Play Ultra 5G (LXX521 / MT6878). Do not expect it to compile or boot on other devices without adapting device-specific partitions, kernel headers, and vendor dependencies.

Makefile Patch

To compile this tree successfully in a TWRP build environment, replace build/core/Makefile in your TWRP source directory with the modified Makefile provided on Google Drive:
• Modified Makefile (Google Drive): https://drive.google.com/file/d/1zAbcFdaYvuEvFuEZSlsQuUK6DV3sLPwn/view?usp=drive_link
(Always review source modifications before running a build.)

Disclaimer

This custom recovery is experimental. Flashing custom recoveries, modifying partitions, or installing GSIs carries inherent risks and may void your warranty. Always back up your NVRAM, NVDATA, PROINFO, internal data, and stock firmware before proceeding. Use at your own risk.

Credits & References

• TWRP Team — Team Win Recovery Project source
• XDA Developers — MediaTek & Android 15 recovery development resources
