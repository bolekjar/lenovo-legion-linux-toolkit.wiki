# Troubleshooting

Start with the **Help** page of the application: it checks all parts and tells what is missing.

## The GUI shows "Not connected"

```bash
systemctl status lenovo-legion-daemon.service
journalctl -u lenovo-legion-daemon.service -b
groups          # must contain "legion", log in again after the installation
```

## Lenovo features are grayed out ("Requires the Lenovo Legion kernel driver")

```bash
lsmod | grep lenovo_legion
modinfo -F version lenovo_legion     # the same version as the application (after an update: reboot)
dkms status
```

- Not loaded on your model: the model is not in the DMI table, see [[Supported Notebooks]].
- Not built: kernel 6.12+ and the headers of the running kernel are needed.
- Secure Boot: sign the DKMS modules or disable Secure Boot.
- `ideapad_laptop` or `lenovo_wmi_*` loaded: the blacklist is missing, reboot after the installation.

## Voltage offsets cannot be applied

Undervolting is locked in the BIOS ("undervolt protection", common on newer notebooks). `dmesg` contains
`legion-intel-msr: offset … was not applied`.

## NVIDIA GPU values are missing

The proprietary NVIDIA driver with NVML (`nvidia-utils`) is needed. A suspended GPU (hybrid mode, idle) is not
queried, its values appear when it wakes up.

## AMD: the long term power limit has no effect

The firmware sets the sustained limit (SPL / STAPM) from the long term limit or, while the CPU and the GPU are
loaded, from the cross loading limit. Give both the same value.

## PCIe power saving is grayed out

The BIOS keeps the control of ASPM (ACPI FADT), the kernel does not allow to change the policy. Nothing to fix.

## GPU temperature limit shows 135 °C (older firmware, e.g. Legion 5 15IAH7H)

A firmware bug (`0x87` instead of 87); only the reported value, the limit set in the Custom mode is used.

## Reporting a bug

Open an [issue](https://github.com/bolekjar/lenovo-legion-linux-toolkit/issues) with:

- the text of the **Information** page (**Copy All**),
- the log of the daemon with debug logging on (Settings → Daemon → Debug logging, then restart the daemon):
  `/opt/LenovoLegion/log/LenovoLegion-Daemon.log`,
- `sudo dmesg | grep -i legion`.
