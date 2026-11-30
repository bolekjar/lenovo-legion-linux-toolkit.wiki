# Installation

## Requirements

- Linux kernel **6.12 or newer** with its headers (e.g. `linux-headers`).
- systemd.
- For the NVIDIA features the proprietary driver with NVML (`nvidia-utils`).

## Arch Linux, Manjaro, EndeavourOS

Install the latest release from the AUR:
[`lenovo-legion-linux-toolkit-release`](https://aur.archlinux.org/packages/lenovo-legion-linux-toolkit-release)

```bash
yay -S lenovo-legion-linux-toolkit-release      # or paru, or makepkg
sudo systemctl enable --now lenovo-legion-daemon.service
reboot      # loads the kernel modules, the blacklist and the new group
```

The development state of the repository (package `lenovo-legion-linux-toolkit`):

```bash
git clone https://github.com/bolekjar/lenovo-legion-linux-toolkit.git
cd lenovo-legion-linux-toolkit/LenovoLegion-archpkg
makepkg -si
```

Install only one of them.

## Other distributions

Build from source, see [Installation from source](https://github.com/bolekjar/lenovo-legion-linux-toolkit#other-distributions-from-source)
in the README: the kernel modules by DKMS, the daemon and the GUI by `qmake6 && make`, then the service, the group
`legion` and the configuration files.

## What the installation changes

| File | Purpose |
|---|---|
| `/opt/LenovoLegion` | the application, the daemon modules, settings (`data`) and logs (`log`) |
| `/etc/modprobe.d/blacklist-lenovo-legion.conf` | blacklists `ideapad_laptop` and `lenovo_wmi_*`: only one driver can bind a WMI device, `lenovo_legion` provides their features |
| `/etc/modules-load.d/lenovo-legion.conf` | loads `legion_intel_msr` and the Intel power and thermal drivers at boot |
| `/etc/udev/rules.d/99-rapl-readonly.rules` | RAPL files readable only by root and the group `legion` (CVE-2020-8694), the power limits read-only for other tools |
| group `legion` | users of the GUI; the installing user is added, log in again |

## Secure Boot

The DKMS modules must be signed by a key enrolled with `mokutil`, or Secure Boot disabled.

## Upgrade

Every version has its own directory `/opt/lenovo-legion-linux-toolkit-*-<version>`. Settings of an older **minor**
version (e.g. 2.12 → 2.13) are not carried over. After an upgrade reboot to load the new kernel modules.

## Uninstallation

```bash
sudo pacman -R lenovo-legion-linux-toolkit-release
```

From source see [Uninstallation](https://github.com/bolekjar/lenovo-legion-linux-toolkit#uninstallation) in the README.
