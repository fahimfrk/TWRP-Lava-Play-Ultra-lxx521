TWRP Custom Recovery — Lava Play Ultra 5G (LXX521)

Unofficial TWRP custom recovery and device tree for the Lava Play Ultra 5G (LXX521), powered by the MediaTek Dimensity 7300 (MT6878) on Android 15.
Supports internal storage decryption, fastbootd, ADB sideload, and direct GSI flashing.

What's New (Latest Release)

• Decryption Fixed: Internal storage (/data) now decrypts properly on Android 15.
• Fastbootd Fixed: Dynamic partitions and GSI images can now be flashed from a PC.
• Direct GSI Flashing: Install .img GSI files directly inside TWRP.
• ADB Sideload Fixed: Flash ROMs and ZIPs smoothly via adb sideload.
• Code Cleanup: Removed legacy dependencies for better stability.

What's Working

• Clean boot (no bootloops)
• Touchscreen & display
• Internal storage decryption
• Direct GSI installation & fastbootd
• ADB sideload
• Partition backups (NVRAM, NVDATA, PROINFO, NVCFG)

Important Notes Before Flashing

1. Stock Base Required: Tested on Android 15 stock firmware. Flash this recovery on top of Android 15 stock.
2. Decryption Tip: Remove your lockscreen PIN or password before booting into TWRP.
3. Upgrading Android Later? If you update your Android version in the future, wipe /metadata and format /data to restore decryption.

Manual GSI Flashing (If UI Fails)

If direct GSI flashing fails in the TWRP menu, go to Advanced > Terminal and run:
bash
flash_gsi /external_sd/lineageos23_arm64_ab.img
Use code with caution.
(Replace the path above with the actual location of your .img file: flash_gsi [PATH_TO_GSI_IMAGE])

Device Specifications


Feature	Specification
Device
	Lava Play Ultra 5G
Model
	LXX521
Chipset
	MediaTek Dimensity 7300 (MT6878)
Memory
	6 GB / 8 GB RAM, 128 GB UFS 3.1
Display
	AMOLED, 1200 × 2400
Stock OS
	Android 15 (VNDK 14)


Building From Source

Note: This tree is built specifically for the Lava Play Ultra 5G (LXX521). Adapt partition tables and vendor dependencies before porting to other MT6878 devices.
To compile without errors, replace build/core/Makefile in your TWRP source tree with the modified Makefile below:
• Modified Makefile: https://drive.google.com/file/d/1zAbcFdaYvuEvFuEZSlsQuUK6DV3sLPwn/view?usp=drive_link
(Always review modified build files before compiling.)

Disclaimer

This recovery is experimental. Always back up your NVRAM, NVDATA, PROINFO, and stock firmware before flashing. Use at your own risk.

Credits

• TWRP Team — Recovery source
• XDA Developers — Documentation and community resources
