# OpenWrt/LEDE Source for Photonicat 2

This repository contains the source code for building OpenWrt/LEDE firmware, customized for the Ariaboard Photonicat 2 (RK3576).

## Photonicat 2 Build Instructions

### Update Feeds and Configure

```bash
# Update and install all feeds (including qmodem)
./scripts/feeds update -a
./scripts/feeds install -a

# Configure build
make menuconfig
```

In menuconfig:
1. Target System: `Rockchip`
2. Target Profile: `Ariaboard Photonicat 2`
3. Network -> QModem (Should be auto-selected by profile)

### Build Firmware

```bash
make download -j8
make V=s -j$(nproc)
```

### Output

Firmware images will be available in:
`bin/targets/rockchip/armv8/`

## Features

- **SoC**: Rockchip RK3576
- **WiFi**:
  - Built-in aic8800 (USB/SDIO)
  - PCIe M.2 WiFi support (MediaTek, Qualcomm, Broadcom)
- **Modem**: 5G/4G support with QModem packages
- **Packages**: Full OpenWrt standard package support

## Default Settings

- IP: `192.168.1.1`
- Password: `password`
