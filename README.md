# Realtek RTL8821CE Driver

> [!NOTE]
> This is a fork of [tomaspinho/rtl8821ce](https://github.com/tomaspinho/rtl8821ce), which has been archived by its maintainer. This fork adds support for Linux kernel 7.x+.

## Changes from upstream

| Change | Kernels |
|---|---|
| `pppoe_hdr->tag`, `pppoe_tag->tag_data` replaced with pointer arithmetic | all (equivalent on old kernels) |
| `strncpy` → `strscpy` | all |
| cfg80211 callbacks take `wireless_dev *` (`add_key`, `get_key`, `del_key`, `set_default_mgmt_key`, `*_station`), `cfg80211_new_sta`/`cfg80211_del_sta` | 7.1+ |
| NAT25 IPX/AppleTalk branch disabled (`struct elapaarp` is gone from kernel headers) | 7.2+ |
| `remain_on_channel` gets `rx_addr` parameter | 7.2+ |
| `remain_on_channel` / `mgmt_tx`: `cookie` passed by value | 7.3+ |

### Testing status
- Compiled against 6.18.63-lts and 7.3.4.
- Used as a regular Wi-Fi client on 7.3.4.
- The 7.1 and 7.2 branches are inferred from build failures and upstream notes, not compiled here.
- P2P / Wi-Fi Direct with the 7.3 cookie change is untested.

## Intent
Targeting Linux 4.14+ with active fixes for kernels up to 7.x. Developed and tested on Arch Linux.

## Disclaimer
The maintainers of this repository are not Realtek employees. This is a community-maintained fork. Use at your own risk.

## DKMS

This driver can be installed using [DKMS](http://linux.dell.com/dkms/), which will automatically recompile and install the kernel module when a new kernel is installed.

## Installation

Make sure you have a proper build environment and `dkms` installed.

### Arch Linux

```bash
sudo pacman -Syu linux-headers dkms bc
```

Clone and install:

```bash
git clone https://github.com/sewaustav/rtl8821ce.git
cd rtl8821ce
sudo ./dkms-install.sh
```

### Ubuntu & Debian

```bash
sudo apt install bc module-assistant build-essential dkms
sudo m-a prepare
git clone https://github.com/sewaustav/rtl8821ce.git
cd rtl8821ce
sudo ./dkms-install.sh
```

## Removal

```bash
cd rtl8821ce
sudo ./dkms-remove.sh
```

## Upgrading

```bash
sudo ./dkms-remove.sh
git pull
make clean
sudo ./dkms-install.sh
```

## Possible issues

### Wi-Fi not working for kernel >= 5.9

The built-in `rtw88` module has poor compatibility with most revisions of the 8821ce chip and may cause system crashes. Blacklist it:

blacklist rtw88_8821ce


Add this to `/etc/modprobe.d/blacklist.conf`, then reinstall the driver and reboot.

### PCIe Active State Power Management

May conflict with this driver (for example, causing PCIe AER `RxErr` spam). To disable ASPM for just this device without turning it off system-wide, add to `/etc/modprobe.d/rtl8821ce.conf`:

```
options 8821ce rtw_pci_aspm_disable=1
```

If firmware blocks per-device ASPM control (`pci_disable_link_state` fails), you can instead add `pcie_aspm=off` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` and update grub.

### Wi-Fi Direct (P2P) / Miracast

Concurrent mode and dedicated P2P virtual interfaces are disabled by default to avoid changing behavior for plain client setups. To build with concurrent P2P/Miracast support:

```bash
make USER_EXTRA_CFLAGS="-DCONFIG_CONCURRENT_MODE -DRTW_P2P_GROUP_INTERFACE=1"
```

### Lenovo Yoga laptops

The `ideapad-laptop` module may conflict with this driver:

```bash
sudo modprobe -r ideapad_laptop
```

### Secure Boot

Either disable Secure Boot in BIOS, or sign the compiled `.ko` with a MOK key.

### Unstable connection

Set the BSSID explicitly in your network manager. Disable NetworkManager connectivity check by adding to `/var/lib/NetworkManager/NetworkManager-intern.conf`:

[connectivity]
.set.enabled=false


### Wi-Fi and Bluetooth after suspend

Known unfixable issue due to missing power management in the Realtek driver.

### Monitor mode

Not supported and will not be added.

## Reporting issues

Enable debug logging before reporting:

CONFIG_RTW_DEBUG = y


Edit `Makefile` or set `MAKEFLAGS="CONFIG_RTW_DEBUG = y"` before compilation.

## License

GPL v2. Original code Copyright(c) 2012-2020 Realtek Corporation.  
Fork maintained by community contributors. See [tomaspinho/rtl8821ce](https://github.com/tomaspinho/rtl8821ce) for original repository.