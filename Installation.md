# Installation

## Requirements

- Linux kernel **6.12 or newer** with its headers (the kernel modules are built by DKMS).
- systemd.
- For the NVIDIA features the proprietary NVIDIA driver (its `libnvidia-ml.so.1`, e.g. `nvidia-utils`). Without it
  the NVIDIA module is not loaded, the rest works.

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

Install only one of them. CUDA is needed only to build the package (`nvml.h` and the stub library), `yay` / `paru`
may remove it afterwards.

## Ubuntu 26.04 or newer

Every [release](https://github.com/bolekjar/lenovo-legion-linux-toolkit/releases) has a package for Ubuntu 26.04 LTS
and one for 26.10:

```bash
sudo apt install ./lenovo-legion-linux-toolkit_<version>+ubuntu26.04_amd64.deb   # or a double click (App Center)
reboot
```

Or build the package from the repository (`debian/`):

```bash
sudo apt install git devscripts equivs
git clone https://github.com/bolekjar/lenovo-legion-linux-toolkit.git
cd lenovo-legion-linux-toolkit
sudo mk-build-deps -i -r debian/control      # build dependencies (cuda-nvml-dev-13-1 from multiverse)
dpkg-buildpackage -b -us -uc
sudo apt install ../lenovo-legion-linux-toolkit_*_amd64.deb
reboot
```

Ubuntu 24.04 is not supported: its Qt 6.4 is too old.

## Fedora 44 or newer

Every [release](https://github.com/bolekjar/lenovo-legion-linux-toolkit/releases) has a package for Fedora 44 and
one for 45:

```bash
sudo dnf install ./lenovo-legion-linux-toolkit-<version>-1.fc44.x86_64.rpm    # or a double click (GNOME Software)
reboot
```

Or build the package from the repository (`fedora/`):

```bash
# cuda-nvml-devel (only nvml.h and the stub library of NVML) from the NVIDIA repository of Fedora 44 (also on 45)
sudo dnf config-manager addrepo \
    --from-repofile=https://developer.download.nvidia.com/compute/cuda/repos/fedora44/x86_64/cuda-fedora44.repo
sudo dnf install git rpm-build
git clone https://github.com/bolekjar/lenovo-legion-linux-toolkit.git
cd lenovo-legion-linux-toolkit
sudo dnf builddep fedora/lenovo-legion-linux-toolkit.spec
./fedora/build-rpm.sh                      # the package in ~/rpmbuild/RPMS/x86_64
sudo dnf install ~/rpmbuild/RPMS/x86_64/lenovo-legion-linux-toolkit-*.rpm
reboot
```

The NVIDIA driver on Fedora is in RPM Fusion.

## Other distributions

Build from source, see [Installation from source](https://github.com/bolekjar/lenovo-legion-linux-toolkit#other-distributions-from-source)
in the README: the kernel modules by DKMS, the daemon and the GUI by `qmake6 && make`, then the service, the group
`legion` and the configuration files. Qt 6.10 or newer, protobuf 3.21 or newer.

## What the installation changes

| File | Purpose |
|---|---|
| `/opt/LenovoLegion` | the application, the daemon and its modules (`modules`), the command line tool; a symlink to the directory of the version |
| `/usr/src/LenovoLegion-<version>` | sources of the kernel modules for DKMS (built again for every new kernel) |
| `/etc/modprobe.d/blacklist-lenovo-legion.conf` | blacklists `ideapad_laptop`, `lenovo_wmi_*` and `legion_laptop`: only one driver can bind a WMI device, `lenovo_legion` provides their features |
| `99-rapl-readonly.rules` (`/etc/udev/rules.d` on Arch, `/usr/lib/udev/rules.d` on Ubuntu and Fedora) | RAPL files readable only by root and the group `legion` (CVE-2020-8694), the power limits read-only for other tools |
| `lenovo-legion-daemon.service` | the daemon; the Ubuntu and Fedora packages enable it, it starts after the restart |
| group `legion` | users of the GUI and of the changes over D-Bus; the installing user is added (also when installed by a software center: the user of the graphical session), log in again |
| `/var/lib/lenovo-legion`, `/var/log/lenovo-legion` | settings, profiles and logs of the daemon |
| `/usr/share/dbus-1/system.d/io.github.bolekjar.LenovoLegion.conf` | the D-Bus interface of the daemon, see [[D-Bus]] |
| `/etc/xdg/autostart/lenovo-legion-agent.desktop` | the notification agent of every user session |

The kernel modules are loaded by the kernel itself: `lenovo_legion` on a Lenovo notebook (its WMI devices),
`legion_intel_msr` on an Intel CPU.

Add another user to the group `legion`: `sudo /opt/LenovoLegion/lenovo-legion-setup.sh <user>`.

## Secure Boot

With Secure Boot enabled the kernel loads only signed modules. DKMS signs them with a machine owner key (MOK), which
must be enrolled once:

- **Ubuntu**: the installation asks for a password, at the next boot choose *Enroll MOK* in the blue MOK Manager and
  enter the same password.
- **Fedora, Arch**: `sudo mokutil --import /var/lib/dkms/mok.pub`, enter a password, at the next boot *Enroll MOK* with
  the same password.

`mokutil --sb-state` shows whether Secure Boot is enabled, `lsmod | grep legion` whether the modules are loaded.

## Upgrade

Install the new package. The settings and the profiles in `/var/lib/lenovo-legion` and `~/.config/LenovoLegion` are
kept. Reboot after the upgrade: the new kernel modules and the daemon are loaded at the boot (the application shows
*Restart needed* until then).

## Uninstallation

```bash
sudo pacman -R lenovo-legion-linux-toolkit-release     # Arch
sudo apt remove lenovo-legion-linux-toolkit            # Ubuntu (purge also removes the settings and logs)
sudo dnf remove lenovo-legion-linux-toolkit            # Fedora
```

From source see [Uninstallation](https://github.com/bolekjar/lenovo-legion-linux-toolkit#uninstallation) in the README.
