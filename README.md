# mt76 MT7927/MT6639 WiFi Driver Fix

Out-of-tree mt76 driver build with patches for **MediaTek MT7927** (internally MT6639 / Filogic 380) WiFi support on Linux kernel 6.19+.

This fixes the `failed to insert STA entry for the AP (error 65539)` error that prevents WiFi association on MT7927/MT6639 hardware.

## Hardware

- **ASUS ROG Crosshair X870E Hero** motherboard (onboard MT7927 WiFi 7)
- MediaTek MT7927 = MT6639 (Filogic 380) — WiFi 7, Tri-band, 802.11be
- PCI ID: `14c3:6639`

## The Problem

The upstream mt7925 driver with existing MT6639 patches fails to associate with any access point. The `STA_REC_UPDATE` MCU command returns error `0x10003` (65539) during the STA creation phase.

### Root Cause

The `mt7925-wifi-connstate` patch (from [jetm's AUR package](https://aur.archlinux.org/packages/mediatek-mt7927-dkms)) sets `CONN_STATE_DISCONNECT` (0) for STA creation (`enable=true`, `state=MT76_STA_INFO_STATE_NONE`). The MT6639 firmware rejects this — it expects `CONN_STATE_CONNECT` (1) when adding a new STA entry.

### The Fix

In `mt7925/mcu.c`, function `mt7925_mcu_sta_update()`:

```c
// BEFORE (broken for MT6639):
if (!enable)
    info.conn_state = CONN_STATE_DISCONNECT;
else if (state == MT76_STA_INFO_STATE_ASSOC)
    info.conn_state = CONN_STATE_CONNECT;
else
    info.conn_state = CONN_STATE_DISCONNECT;  // BUG

// AFTER (working):
if (!enable)
    info.conn_state = CONN_STATE_DISCONNECT;
else if (state == MT76_STA_INFO_STATE_ASSOC)
    info.conn_state = CONN_STATE_CONNECT;
else
    info.conn_state = CONN_STATE_CONNECT;     // FIX
```

The correct connection state progression for MT6639:
1. **STA add** (state=NONE, enable=true): `CONN_STATE_CONNECT` (1)
2. **STA assoc** (state=ASSOC, enable=true): `CONN_STATE_CONNECT` (1)
3. **STA authorize**: `CONN_STATE_PORT_SECURE` (2)

## Patches Applied

Source: kernel 6.19.3 `drivers/net/wireless/mediatek/mt76/`

1. **mt7902-wifi-6.19.patch** — MT7902 WiFi 6E support
2. **mt6639-wifi-init.patch** — MT6639 CBTOP remap, chip detection, DBDC dual-band enable
3. **mt6639-wifi-dma.patch** — DMA ring layout, CNM channel context
4. **mt7925-wifi-connstate.patch** — Connection state for EAPOL (with our fix applied on top)

Patches originally from [jetm/mediatek-mt7927-dkms](https://aur.archlinux.org/packages/mediatek-mt7927-dkms) (AUR).

## Firmware Required

You need MT6639 firmware files not yet in `linux-firmware`:

- `WIFI_MT6639_PATCH_MCU_2_1_hdr.bin` → `/lib/firmware/mediatek/mt7927/`
- `WIFI_RAM_CODE_MT6639_2_1.bin` → `/lib/firmware/mediatek/mt7927/`
- `BT_RAM_CODE_MT6639_2_1_hdr.bin` → `/lib/firmware/mediatek/mt6639/`

These can be extracted from the [ASUS Linux WiFi driver package](https://www.asus.com/supportonly/asus%20wifi%207(be200)%20wlan/helpdesk_download/) using `extract_firmware.py`.

## Building

```bash
# Requires kernel headers for your target kernel
KVER=$(uname -r)

# Build (use CC=gcc-14 if your kernel was built with gcc-15 and you only have gcc-14)
make -C /lib/modules/$KVER/build M=$(pwd)/mt76 modules

# Sign for Secure Boot (if applicable)
SIGN="/usr/src/linux-headers-$KVER/scripts/sign-file"
for mod in mt76/mt76.ko mt76/mt76-connac-lib.ko mt76/mt792x-lib.ko \
           mt76/mt7921/mt7921-common.ko mt76/mt7921/mt7921e.ko \
           mt76/mt7925/mt7925-common.ko mt76/mt7925/mt7925e.ko; do
    sudo $SIGN sha256 /var/lib/shim-signed/mok/MOK.priv /var/lib/shim-signed/mok/MOK.der $mod
done

# Remove in-tree mt76 modules and install patched ones
sudo rm -f /lib/modules/$KVER/kernel/drivers/net/wireless/mediatek/mt76/*.ko*
sudo rm -rf /lib/modules/$KVER/kernel/drivers/net/wireless/mediatek/mt76/mt792{1,5}/
sudo mkdir -p /lib/modules/$KVER/updates/dkms
sudo cp mt76/mt76.ko mt76/mt76-connac-lib.ko mt76/mt792x-lib.ko \
       mt76/mt7921/mt7921-common.ko mt76/mt7921/mt7921e.ko \
       mt76/mt7925/mt7925-common.ko mt76/mt7925/mt7925e.ko \
       /lib/modules/$KVER/updates/dkms/
sudo depmod $KVER

# Load
sudo modprobe mt7925e
```

## Auto-load on Boot

```bash
echo "mt7925e" | sudo tee /etc/modules-load.d/mt7925e.conf
```

## Credits & Sources

- **[jetm/mediatek-mt7927-dkms](https://aur.archlinux.org/packages/mediatek-mt7927-dkms)** (AUR) — Original DKMS package with MT6639 init, DMA, and connstate patches by [jetm](https://aur.archlinux.org/account/jetm)
- **[Linux kernel mt76 driver](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/wireless/mediatek/mt76)** — Upstream mt76 source (kernel 6.19.3)
- **[MediaTek](https://www.mediatek.com/)** — MT7927/MT6639 (Filogic 380) hardware and firmware
- **[ASUS](https://www.asus.com/supportonly/asus%20wifi%207(be200)%20wlan/helpdesk_download/)** — Linux WiFi driver package containing MT6639 firmware binaries

## Notes

- Tested on Ubuntu with kernel 6.19.3 (mainline) and Secure Boot enabled
- ZFS root requires building OpenZFS 2.3.6+ for kernel 6.19 support
- NVIDIA drivers may need gcc-15 for kernel 6.19.3 headers
