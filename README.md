# Ruijie RG-MA3063 (V2 / V3): SPI NAND Partition Layout Mod

Expand OpenWrt `/overlay` to **56 MB** by merging the unused NAND partitions, without rewriting `0:mibib`.

## Table of Contents

- [Overview](#overview)
- [Hardware Revisions](#hardware-revisions)
- [How It Works](#how-it-works)
- [Implementation](#implementation)
- [Partition Layout](#partition-layout)
- [Installation](#installation)
- [Upgrades and Factory Reset](#upgrades-and-factory-reset)
- [Reverting](#reverting)
- [Troubleshooting](#troubleshooting)
- [Verification](#verification)

## Overview

The Ruijie RG-MA3063 is a retired Chinese ISP router widely available secondhand. With the stock dual-boot layout, OpenWrt only uses `rootfs` (50 MB), which leaves less than 15 MB of `/overlay` while about 68 MB of NAND sits idle.

This mod overrides the SMEM partition table from the Device Tree (`fixed-partitions`) and merges `rootfs_1`, `ttyMTD`, `productinfo` and `data` into one `data` partition (`mtd16`).

| | Result |
| --- | --- |
| Merged partition size | 67.875 MB |
| `/overlay` size | 56.0 MB |
| Free after boot | ~52.8 MB |

> [!WARNING]
> This mod **erases** the stock `rootfs_1`, `ttyMTD`, `productinfo` and `data` partitions. Back them up first. Flashing another image restores the partition table, **not** their contents.

## Hardware Revisions

Both revisions share the same stock partition table and Wi-Fi radios, so the partition merge and preinit script are identical. The boards themselves differ:

| Component | V2 | V3 |
| --- | --- | --- |
| SoC | Qualcomm IPQ5000 | Qualcomm IPQ5018 |
| RAM | 256 MB (integrated / SiP) | 256 MB (external chip) |
| SPI-NAND | Fudan Micro 128 MB, 3.3 V | Winbond 128 MB, 1.8 V |
| UART logic level | 3.3 V TTL | **1.8 V TTL** (can be modded to 3.3 V) |
| LED GPIOs | V2 mapping | V3 mapping |
| Wi-Fi and stock partitions | Same | Same |

> [!CAUTION]
> Do not connect a 3.3 V UART adapter to an unmodified V3 board. Use the firmware image that matches your revision.

## How It Works

1. **Partition override.** `compatible = "fixed-partitions"` inside `&qpic_nand` replaces the SMEM table at runtime. The factory `0:mibib` partition is not modified.
2. **Automatic UBI attach.** `ubi.mtd=data` in `bootargs-append` attaches `data` as `ubi1` during early boot.
3. **Preinit volume setup.** `79_data_overlay` creates the `rootfs_data` volume on `ubi1`, test-mounts it on creation, then removes the redundant `rootfs_data` volume from `ubi0`.
4. **Read-only protection.** Bootloader and calibration partitions (`0:sbl1`, `0:mibib`, `0:art`, etc.) are marked `read-only`.

## Implementation

### 1. Device Tree

<details>
<summary>Show DTS excerpt</summary>

```dts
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
```

</details>

### 2. Preinit Script

`files/lib/preinit/79_data_overlay`

```sh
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
```

## Partition Layout

| MTD | Name | Offset | Size | Notes |
| --- | --- | --- | --- | --- |
| mtd0 | `0:sbl1` | `0x0000000` | 512 KB | Read-only |
| mtd1 | `0:mibib` | `0x0080000` | 512 KB | Read-only, untouched |
| mtd2 | `0:bootconfig` | `0x0100000` | 256 KB | Unchanged |
| mtd3 | `0:bootconfig1` | `0x0140000` | 256 KB | Unchanged |
| mtd4 | `0:qsee` | `0x0180000` | 1 MB | Read-only |
| mtd5 | `0:qsee_1` | `0x0280000` | 1 MB | Read-only |
| mtd6 | `0:devcfg` | `0x0380000` | 256 KB | Read-only |
| mtd7 | `0:devcfg_1` | `0x03c0000` | 256 KB | Read-only |
| mtd8 | `0:cdt` | `0x0400000` | 256 KB | Read-only |
| mtd9 | `0:cdt_1` | `0x0440000` | 256 KB | Read-only |
| mtd10 | `0:appsblenv` | `0x0480000` | 512 KB | U-Boot environment |
| mtd11 | `0:appsbl` | `0x0500000` | 1.25 MB | Read-only (U-Boot) |
| mtd12 | `0:appsbl_1` | `0x0640000` | 1.25 MB | Read-only |
| mtd13 | `0:art` | `0x0780000` | 1 MB | Read-only (Wi-Fi calibration and MAC) |
| mtd14 | `0:training` | `0x0880000` | 512 KB | Read-only |
| mtd15 | `rootfs` | `0x0900000` | 50 MB | Kernel and SquashFS `/rom` |
| mtd16 | `data` | `0x3b00000` | 67.875 MB | Merged, holds `/overlay` |

### What gets merged

| Stock MTD | Name | Offset | Size |
| --- | --- | --- | --- |
| mtd16 | `rootfs_1` | `0x3b00000` | 50 MB |
| mtd17 | `ttyMTD` | `0x6d00000` | 1.125 MB |
| mtd18 | `productinfo` | `0x6e20000` | 512 KB |
| mtd19 | `data` | `0x6ea0000` | 16.25 MB |

## Downloads

Firmware images are on the [Releases page](https://github.com/orangsonowrt/ForFun-firmware-modding/releases). Pick the files that match your board revision (V2 or V3).

| File type | Use |
| --- | --- |
| `initramfs` | TFTP recovery boot from stock firmware |
| `sysupgrade.bin` | Install or upgrade from OpenWrt |
| `factory.ubi` | Write to `rootfs` (`0x900000`) from U-Boot |

## Installation

### 1. Back up

Connect over SSH or UART and copy these partitions to your computer, using the **stock** layout:

- `0:mibib` (mtd1)
- `0:art` (mtd13)
- `rootfs_1`, `ttyMTD`, `productinfo`, `data` (mtd16 to mtd19)

Check the names in `/proc/mtd` before dumping.

### 2. Flash

**Already on OpenWrt:** flash the `sysupgrade.bin` for your revision through LuCI, or:

```sh
sysupgrade -n <image-name>-sysupgrade.bin
```

**On stock firmware:** boot the `initramfs` image through U-Boot TFTP recovery, then run the command above.

### Using a factory image

> [!CAUTION]
> Write the factory image to `rootfs` at **`0x900000`** only. **Never** write it to `rootfs_1` (`0x3b00000`), which is where the merged `data` partition starts.

From the U-Boot console (UART), with a TFTP server running:

```sh
tftpboot 0x44000000 <image-name>-factory.ubi
nand erase 0x900000 0x3200000
nand write 0x44000000 0x900000 ${filesize}
reset
```

Continue only if `tftpboot` reports a successful transfer.

### 3. First boot

If the Wireless menu is missing in LuCI, reboot once.

### 4. Check storage

```sh
df -h /overlay
```

`/overlay` should be on `/dev/ubi1_0` with about 56 MB total.

## Upgrades and Factory Reset

`/overlay` lives on `data` (mtd16), while firmware is flashed to `rootfs` (mtd15).

> [!IMPORTANT]
> Settings and installed packages **survive** `sysupgrade`, even with "Keep settings" unchecked. After upgrading to a different kernel build, old kernel modules in `/overlay` may no longer match. A factory reset avoids this.

For a clean install, boot the new firmware, then use **System → Backup / Flash Firmware → Perform reset**, or run:

```sh
firstboot && reboot
```

## Reverting

`0:mibib` is untouched, so flashing a standard OpenWrt image returns to the default partition table:

```sh
sysupgrade -n <image-name>-sysupgrade.bin
```

To return to stock firmware, you also need to restore your backups.

## Troubleshooting

**An error appears early in boot after a sudden power loss. Please wait.** The bootloader still assumes the stock dual-partition layout. Leave the router powered on and do not unplug it again; it usually needs some time before it continues booting from `rootfs`. If it does not continue, capture the UART log.

**`/overlay` is not on `ubi1_0`.** The `data` partition may still contain old stock data. Format it, then reboot so the preinit script can create the volume.

> [!CAUTION]
> This erases everything on `data`. Confirm in `/proc/mtd` that `mtd16` is `data` and that `/overlay` is not mounted from `ubi1`.

```sh
ubidetach -p /dev/mtd16   # an error here is fine if it was not attached
ubiformat /dev/mtd16 -y
reboot
```

## Verification

<details>
<summary><code>cat /proc/mtd</code></summary>

```text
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
```

</details>

<details>
<summary><code>df -h</code></summary>

```text
Filesystem                Size      Used Available Use% Mounted on
/dev/root                22.5M     22.5M         0 100% /rom
tmpfs                    86.0M    356.0K     85.7M   0% /tmp
tmpfs                     4.0K         0      4.0K   0% /tmp/.ujail
/dev/ubi1_0              56.0M    256.0K     52.8M   0% /overlay
overlayfs:/overlay       56.0M    256.0K     52.8M   0% /
tmpfs                   512.0K         0    512.0K   0% /dev
```

</details>

## Credits

Based on [openwrt-nss-edma](https://github.com/wenguanglee/openwrt-nss-edma) (branch `c3po-tag-8021q`) by [@wenguanglee](https://github.com/wenguanglee).

## Disclaimer

Modifying partitions can brick your router. Proceed at your own risk.
