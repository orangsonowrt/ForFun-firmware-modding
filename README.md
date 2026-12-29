Ruijie RG-MA3063 (V2 / V3) — NAND Partition Layout Modification


Overview

The Ruijie RG-MA3063 is a retired Chinese ISP router widely available on the secondhand market. On the stock dual-boot partition layout, only rootfs (50 MB) is utilized by OpenWrt, leaving less than 15 MB of usable /overlay space after booting while the remaining ~68 MB of NAND flash sits completely idle.
This modification overrides the stock SMEM partition table via Device Tree (fixed-partitions) and merges the unused secondary firmware and vendor partitions (rootfs_1, ttyMTD, productinfo, and data) into a single expanded mtd16 (data) partition, increasing usable /overlay storage to 56.0 MB (~52.8 MB free after boot).

Hardware Revisions Comparison (V2 vs. V3)

Both V2 and V3 share the exact same stock NAND partition layout and Wi-Fi radio chipset, allowing this partition merge and preinit script to work identically on both revisions. However, there are critical hardware differences between the two boards:

Component / Feature	Ruijie RG-MA3063 V2	Ruijie RG-MA3063 V3
SoC / CPU
	Qualcomm IPQ5000	Qualcomm IPQ5018
RAM
	256 MB (integrated / SiP)	256 MB (discrete external chip)
SPI-NAND Flash
	Fudan Micro (128 MB, 3.3V)	Winbond (128 MB, 1.8V)
UART Serial Logic
	3.3V TTL	1.8V TTL (can be modded to 3.3V on PCB)
LED GPIOs
	Revision-specific GPIO mapping	Different LED GPIO mapping from V2
Wi-Fi Radio & Partitions
	Identical radio & stock partition table	Identical radio & stock partition table

Hardware Revisions Comparison (V2 vs. V3)Ekspor ke Spreadsheet

How It Works

1. Non-Destructive Partition Override (fixed-partitions): Instead of modifying the factory 0:mibib partition on the NAND chip, this mod defines compatible = "fixed-partitions"; inside the &qpic_nand node in the .dts file. Reverting to the stock partition layout is as simple as flashing a standard OpenWrt image.
2. Automatic UBI Attach (ubi.mtd=data): Passing ubi.mtd=data in chosen -> bootargs-append instructs the Linux kernel to automatically attach mtd16 (data) as ubi1 during early boot.
3. Automated Preinit Volume Setup (/files/lib/preinit/79_data_overlay): A preinit_main hook automatically creates the rootfs_data UBI volume on ubi1, verifies UBIFS readiness, and removes the redundant rootfs_data volume from ubi0 (mtd15).
4. Read-Only Protection: Critical bootloader and calibration partitions (0:sbl1, 0:mibib, 0:art, etc.) are explicitly marked read-only; to prevent accidental erasure.

Implementation


1. Device Tree (.dts)

dts
chosen {
	bootargs-append = " ubi.mtd=data root=/dev/ubiblock0_1 swiotlb=1 coherent_pool=512K ubi.fm_autoconvert=1";
	stdout-path = "serial0:115200n8";
};

&qpic_nand {
	pinctrl-0 = <&qpic_pins>;
	pinctrl-names = "default";
	status = "okay";

	nand@0 {
		compatible = "spi-nand";
		reg = <0>;
		nand-ecc-engine = <&qpic_nand>;
		nand-bus-width = <8>;

		partitions {
			compatible = "fixed-partitions";
			#address-cells = <1>;
			#size-cells = <1>;

			partition@0 {
				label = "0:sbl1";
				reg = <0x0 0x80000>;
				read-only;
			};

			partition@80000 {
				label = "0:mibib";
				reg = <0x80000 0x80000>;
				read-only;
			};

			partition@100000 {
				label = "0:bootconfig";
				reg = <0x100000 0x40000>;
			};

			partition@140000 {
				label = "0:bootconfig1";
				reg = <0x140000 0x40000>;
			};

			partition@180000 {
				label = "0:qsee";
				reg = <0x180000 0x100000>;
				read-only;
			};

			partition@280000 {
				label = "0:qsee_1";
				reg = <0x280000 0x100000>;
				read-only;
			};

			partition@380000 {
				label = "0:devcfg";
				reg = <0x380000 0x40000>;
				read-only;
			};

			partition@3c0000 {
				label = "0:devcfg_1";
				reg = <0x3c0000 0x40000>;
				read-only;
			};

			partition@400000 {
				label = "0:cdt";
				reg = <0x400000 0x40000>;
				read-only;
			};

			partition@440000 {
				label = "0:cdt_1";
				reg = <0x440000 0x40000>;
				read-only;
			};

			partition@480000 {
				label = "0:appsblenv";
				reg = <0x480000 0x80000>;
			};

			partition@500000 {
				label = "0:appsbl";
				reg = <0x500000 0x140000>;
				read-only;
			};

			partition@640000 {
				label = "0:appsbl_1";
				reg = <0x640000 0x140000>;
				read-only;
			};

			partition@780000 {
				label = "0:art";
				reg = <0x780000 0x100000>;
				read-only;

				nvmem-layout {
					compatible = "fixed-layout";
					#address-cells = <1>;
					#size-cells = <1>;

					hw_mac_addr: mac-address@0 {
						compatible = "mac-base";
						reg = <0x0 0x6>;
						#nvmem-cell-cells = <1>;
					};
				};
			};

			partition@880000 {
				label = "0:training";
				reg = <0x880000 0x80000>;
				read-only;
			};

			partition@900000 {
				label = "rootfs";
				reg = <0x900000 0x3200000>;
			};

			partition@3b00000 {
				label = "data";
				reg = <0x3b00000 0x43e0000>;
			};
		};
	};
};

2. Preinit Script (/files/lib/preinit/79_data_overlay)

sh
data_overlay_prepare() {
	[ -d /sys/class/ubi/ubi1 ] || return 0

	new=0
	if [ ! -d /sys/class/ubi/ubi1_0 ]; then
		ubimkvol /dev/ubi1 -N rootfs_data -m >/dev/null 2>&1 || return 0
		new=1
		echo "data_overlay: rootfs_data volume created on ubi1" > /dev/kmsg
	fi

	i=0
	while [ ! -c /dev/ubi1_0 ] && [ "$i" -lt 10 ]; do
		sleep 1
		i=$((i + 1))
	done

	if [ "$new" = 1 ]; then
		mkdir -p /tmp/.ovtest
		if mount -t ubifs ubi1:rootfs_data /tmp/.ovtest 2>/tmp/.ovtest.err; then
			umount /tmp/.ovtest
			echo "data_overlay: UBIFS is ready" > /dev/kmsg
		else
			echo "data_overlay: test mount failed: $(cat /tmp/.ovtest.err)" > /dev/kmsg
			return 0
		fi
	fi

	for v in /sys/class/ubi/ubi0_*; do
		[ -f "$v/name" ] || continue
		[ "$(cat "$v/name")" = "rootfs_data" ] || continue
		ubirmvol /dev/ubi0 -N rootfs_data >/dev/null 2>&1 &&
			echo "data_overlay: removed rootfs_data volume on ubi0" > /dev/kmsg
	done
}
boot_hook_add preinit_main data_overlay_prepare

Partition Comparison (Stock vs. Modded)


MTD	Partition Name	Start Offset	Stock Size	Modded Size	Notes
mtd0
	0:sbl1	0x0000000	0x0080000 (512 KB)	0x0080000	Read-only
mtd1
	0:mibib	0x0080000	0x0080000 (512 KB)	0x0080000	Read-only (untouched)
mtd2
	0:bootconfig	0x0100000	0x0040000 (256 KB)	0x0040000	Unchanged
mtd3
	0:bootconfig1	0x0140000	0x0040000 (256 KB)	0x0040000	Unchanged
mtd4
	0:qsee	0x0180000	0x0100000 (1 MB)	0x0100000	Read-only
mtd5
	0:qsee_1	0x0280000	0x0100000 (1 MB)	0x0100000	Read-only
mtd6
	0:devcfg	0x0380000	0x0040000 (256 KB)	0x0040000	Read-only
mtd7
	0:devcfg_1	0x03c0000	0x0040000 (256 KB)	0x0040000	Read-only
mtd8
	0:cdt	0x0400000	0x0040000 (256 KB)	0x0040000	Read-only
mtd9
	0:cdt_1	0x0440000	0x0040000 (256 KB)	0x0040000	Read-only
mtd10
	0:appsblenv	0x0480000	0x0080000 (512 KB)	0x0080000	U-Boot environment
mtd11
	0:appsbl	0x0500000	0x0140000 (1.25 MB)	0x0140000	Read-only (U-Boot)
mtd12
	0:appsbl_1	0x0640000	0x0140000 (1.25 MB)	0x0140000	Read-only
mtd13
	0:art	0x0780000	0x0100000 (1 MB)	0x0100000	Read-only (Wi-Fi calibration & MAC)
mtd14
	0:training	0x0880000	0x0080000 (512 KB)	0x0080000	Read-only
mtd15
	rootfs	0x0900000	0x3200000 (50 MB)	0x3200000 (50 MB)	Kernel + SquashFS /rom
mtd16
	data (merged)	0x3b00000	0x3200000 (rootfs_1)	0x43e0000 (67.875 MB)	Merged mtd16–mtd19 (ubi1_0 -> /overlay)
mtd17
	ttyMTD	0x6d00000	0x0120000 (1.125 MB)	Merged into mtd16	Removed
mtd18
	productinfo	0x6e20000	0x0080000 (512 KB)	Merged into mtd16	Removed
mtd19
	data	0x6ea0000	0x1040000 (16.25 MB)	Merged into mtd16	Removed

Partition Comparison (Stock vs. Modded)Ekspor ke Spreadsheet

Verification Logs


/proc/mtd Output

text
dev:    size   erasesize  name
mtd0: 00080000 00020000 "0:sbl1"
mtd1: 00080000 00020000 "0:mibib"
mtd2: 00040000 00020000 "0:bootconfig"
mtd3: 00040000 00020000 "0:bootconfig1"
mtd4: 00100000 00020000 "0:qsee"
mtd5: 00100000 00020000 "0:qsee_1"
mtd6: 00040000 00020000 "0:devcfg"
mtd7: 00040000 00020000 "0:devcfg_1"
mtd8: 00040000 00020000 "0:cdt"
mtd9: 00040000 00020000 "0:cdt_1"
mtd10: 00080000 00020000 "0:appsblenv"
mtd11: 00140000 00020000 "0:appsbl"
mtd12: 00140000 00020000 "0:appsbl_1"
mtd13: 00100000 00020000 "0:art"
mtd14: 00080000 00020000 "0:training"
mtd15: 03200000 00020000 "rootfs"
mtd16: 043e0000 00020000 "data"

Storage Usage (df -h)

text
Filesystem                Size      Used Available Use% Mounted on
/dev/root                22.5M     22.5M         0 100% /rom
tmpfs                    86.0M    356.0K     85.7M   0% /tmp
tmpfs                     4.0K         0      4.0K   0% /tmp/.ujail
/dev/ubi1_0              56.0M    256.0K     52.8M   0% /overlay
overlayfs:/overlay       56.0M    256.0K     52.8M   0% /
tmpfs                   512.0K         0    512.0K   0% /dev

##Installation & Usage

1. First-Time Installation (From Stock or Standard OpenWrt)

1. Back Up Critical Partitions: Before flashing, connect via SSH or UART and back up mtd1 (0:mibib) and mtd13 (0:art) to your computer.
2. Flash the Modded Firmware:
	• If already running OpenWrt: Flash the custom sysupgrade.bin image matching your hardware revision (V2 or V3) via LuCI or CLI (sysupgrade -n <image-name>-sysupgrade.bin).
	• If on Stock Firmware: Boot the custom initramfs image via U-Boot TFTP recovery first, then run sysupgrade -n with the custom sysupgrade.bin.
3. Reboot If Wireless Is Missing: On the very first boot, if the Wireless menu does not appear in LuCI, simply reboot the router once for the Wi-Fi interfaces to initialize properly.
4. Verify Storage: Confirm via SSH (df -h) that /overlay is mounted on /dev/ubi1_0 with 56.0M total space.

2. Future Upgrades (sysupgrade) & Factory Reset Note

• Settings Persist Across Upgrades: Please note that because /overlay is stored on a separate partition (mtd16 / data) while the OS/kernel is flashed to mtd15 (rootfs), your previous settings and installed packages will remain intact after updating the firmware—even if you uncheck "Keep settings" during sysupgrade.
• How to Start Fresh: If you want a clean slate like a fresh installation, perform a factory reset after booting into the updated firmware via LuCI (System → Backup / Flash Firmware → Perform reset) or via SSH using firstboot && reboot.

3. Reverting to Standard Partition Layout

• Since 0:mibib is untouched, simply flash a standard OpenWrt sysupgrade.bin (sysupgrade -n) to return to the default partition table.
