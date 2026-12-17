# Unofficial TWRP recovery for LAVA PLAY ULTRA

## ✨ What's New (Latest Release)

• 🔓 Decryption Fixed: Internal storage (/data) now decrypts properly on Android 15.
• ⚡ Fastbootd Fixed: Flash GSI and dynamic partitions smoothly from a PC.
• 💿 Direct GSI Flashing: Install .img Generic System Images directly inside TWRP.
• 📦 ADB Sideload Fixed: Resolved issues when flashing custom ROMs and ZIP packages.
• 🧹 Tree Cleanup: Removed legacy dependencies for cleaner builds and better stability.

## ✅ Feature Status


Feature	Status	Notes
Boot & Display
	✅	Boots cleanly without bootlooping
Touchscreen
	✅	Fully responsive
Internal Storage Decryption
	✅	Works on Android 15 stock base
Direct GSI Installation
	✅	Supported via UI & Terminal
Fastbootd Mode
	✅	Working over USB
ADB Sideload
	✅	Working for ZIPs & ROMs
Partition Backups
	✅	NVRAM, NVDATA, PROINFO, NVCFG


## ⚠️ Important Notes Before Flashing

[!IMPORTANT]
Stock Firmware Base: Tested on Android 15 stock. Flash this recovery on top of an Android 15 stock base.
[!TIP]
Decryption Setup: Remove your lockscreen PIN, pattern, or password before booting into TWRP to decrypt internal storage. If you upgrade your Android version later, wipe /metadata and format /data to re-enable decryption.

## 💻 Manual GSI Flashing (Terminal Fallback)

If direct GSI installation fails through the TWRP interface, open Advanced > Terminal and run:
bash
flash_gsi /external_sd/lineageos23_arm64_ab.img
Use code with caution.
(General usage: flash_gsi [PATH_TO_YOUR_GSI_IMAGE] — replace the path with your actual .img file location).

## 📋 Device Specifications


Component	Specification
Device Name
	Lava Play Ultra 5G
Model Number
	LXX521
SoC / Chipset
	MediaTek Dimensity 7300 (MT6878)
RAM & Storage
	6 GB / 8 GB RAM • 128 GB UFS 3.1
Display
	AMOLED • 1200 × 2400 pixels
Stock OS
	Android 15 (VNDK 14)


## 🛠️ Building From Source

[!NOTE]
This device tree is tailored specifically for the Lava Play Ultra 5G (LXX521 / MT6878). Adapt partition layouts, kernel headers, and vendor dependencies before porting to other devices.
To compile successfully in your TWRP source tree, replace build/core/Makefile with the modified Makefile provided below:
• Modified Makefile (Google Drive): https://drive.google.com/file/d/1zAbcFdaYvuEvFuEZSlsQuUK6DV3sLPwn/view?usp=drive_link
(Always review source modifications before compiling.)

🚨 Disclaimer

[!CAUTION]
This recovery is experimental. Modifying partitions or flashing custom recoveries carries risk. Always back up your NVRAM, NVDATA, PROINFO, and stock firmware before proceeding. Use at your own risk.

🙏 Credits & References

• TWRP Team — Team Win Recovery Project source
• XDA Developers — MediaTek & Android 15 development resources
