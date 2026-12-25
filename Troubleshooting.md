# Troubleshooting

Start with the **Help** page of the application: it checks all parts and tells what is missing.

## The GUI shows "Not connected"

```bash
systemctl status lenovo-legion-daemon.service
journalctl -u lenovo-legion-daemon.service -b
groups          # must contain "legion", log in again after the installation
```

The installation adds the installing user to the group `legion` (`sudo`, or the user of the graphical session when a
software center installed the package). Another user: `sudo /opt/LenovoLegion/lenovo-legion-setup.sh <user>`, then log
in again.

## "Restart needed" in the status bar

The application, the daemon or a kernel module run in different releases: an update was installed, but the system was
not restarted (the kernel modules and the daemon are loaded at the boot). Restart the system; Help → System check
(Versions) shows what runs in which release.

## Lenovo features are grayed out ("Requires the Lenovo Legion kernel driver")

```bash
lsmod | grep lenovo_legion
modinfo -F version lenovo_legion     # the same version as the application (after an update: reboot)
dkms status
```

- Not loaded on your model: the model is not in the DMI table, see [[Supported Notebooks]].
- Not built: kernel 6.12+ and the headers of the running kernel are needed.
- Secure Boot: the DKMS modules must be signed by an enrolled key, see [Secure Boot](Installation#secure-boot).
- `ideapad_laptop` or `lenovo_wmi_*` loaded: the blacklist is missing, reboot after the installation.

## Voltage offsets are not available

The OC mailbox of Intel (MSR 0x150) is not an architectural interface, its commands are specific to the CPU model.
The driver offers a voltage plane only when it was verified on the CPU model (an offset measurably changes the
voltage) and the CPU allows it. The page shows why the offsets are not available:

- *locked by the BIOS*: the CPU reports that it does not allow voltage offsets (its capabilities, or the OC lock),
  e.g. Legion 5 15IAH7H,
- *not verified on this CPU*: `options legion_intel_msr allow_unverified=1` in `/etc/modprobe.d/` offers the planes
  at your own risk (a write the CPU ignores then grays the plane out).

`dmesg | grep legion-intel-msr` shows the state of every plane, `status` and `capabilities` of
`/sys/class/legion-intel-msr/legion-intel-msr-0/attributes/<plane>_offset/` too. To add a CPU model, run
`tools/msr-undervolt-verify.py` and `tools/msr-undervolt-cache.py` of the repository on AC and open an issue with
their output.

## No desktop notifications

See [Notifications](Notifications#troubleshooting).

## NVIDIA GPU values are missing

The proprietary NVIDIA driver is needed (its `libnvidia-ml.so.1`: `nvidia-utils` on Arch, the driver packages of
Ubuntu, RPM Fusion on Fedora), CUDA is not. Without the driver the NVIDIA module is not loaded (an error in the log of
the daemon), the rest works. A suspended GPU (hybrid mode, idle) is not queried, its values appear when it wakes up.

## The GPU stays at a low power after the battery

On the battery the firmware disables NVIDIA Dynamic Boost (`journalctl -u nvidia-powerd`: "Client (presumably SBIOS)
has requested to disable Dynamic Boost DC controller") and `nvidia-powerd` does not enable it again on the charger.
The daemon restarts `nvidia-powerd` 3 s after the charger is connected and after threads are switched on / off (the
unit allows only 5 starts per boot, the daemon resets the counter; a disabled `nvidia-powerd` is not started).
`nvidia-powerd` resets the maximal CPU frequency when it starts, the daemon sets its own maximum again.

## The discrete GPU stays in the system in the GPU mode iGPU

The daemon removes it only when no program holds it, the Device page lists them. A compositor opens every GPU: keep it
on the integrated one (Hyprland `env = AQ_DRM_DEVICES,<card>` in `hyprland.conf`, KWin `KWIN_DRM_DEVICES=<card>`,
wlroots `WLR_DRM_DEVICES=<card>`; the card of the iGPU: `ls -l /dev/dri/by-path/`). A monitoring tool calling
`nvidia-smi` keeps it awake too. At the next boot the daemon removes it before the graphical session starts.

## A game shows a white window after iGPU → Default

The discrete GPU came back to a running session: Xwayland, the compositor and Steam use only the GPUs they found at
their start. Log out and in again and restart Steam (the Device page asks for it).

## GPU Configuration: "The NVIDIA driver hangs in its unload"

A bug of the NVIDIA driver (620): it deadlocks when the firmware notifies it (NVPCF: the power mode, the GPU limits)
while it is unloaded; the ACPI notifications of the firmware may wait too (charger, keys). Restart the system, it may
need a long press of the power button. The daemon does not try again until then.

## The power mode changes at the login

Another program set it, usually the power profiles of the desktop through power-profiles-daemon (e.g. the Omarchy shell
sets its profile of the power source at every login and at a change of the charger). The daemon does not change it
back: who set it can not be known. The notification *Power mode changed by another program* offers the previous mode;
change the setting of that program to keep yours.

## E-cores are limited to their base frequency

A kernel bug before commit `a636989f93b4` ("cpufreq: intel_pstate: Refresh cpuinfo.max_freq when a CPU goes online"):
a thread switched off while turbo was enabled keeps the range without turbo when it comes back. The daemon switches
turbo off and on when such a thread comes online.

## AMD: the long term power limit has no effect

The firmware sets the sustained limit (SPL / STAPM) from the long term limit or, while the CPU and the GPU are
loaded, from the cross loading limit. Give both the same value.

## The CPU frequency jumps on the battery

Under load on the battery the firmware keeps its power limit (about 70 W on Legion Pro 7) by switching the frequency
quickly between the lowest and the highest one, the HW monitor shows the drops (turbostat shows the average). The CPU
is not throttled by the temperature. A maximum at the base frequency (CPU Freq Control, preset *Base frequency*) keeps
it even, with less heat and noise.

## Energy Performance Preference is grayed out

The governor `performance` keeps the EPP at `performance`, the kernel refuses other values. Choose the governor
`powersave` on the CPU Control page to set the EPP. With different governors on the threads the page offers the
preferences of all of them; a thread which does not offer the chosen one keeps its own (only a value no thread offers
is refused).

## PCIe power saving is grayed out

The BIOS keeps the control of ASPM (ACPI FADT), the kernel does not allow to change the policy. Nothing to fix.

## Flip to Start: ACPI error in `dmesg` (e.g. Legion Slim 5 16APH8, BIOS M3CN)

`ACPI BIOS Error (bug): Could not resolve symbol [\_SB.GZFD.WMAE.FEA0]` appears when Flip to Start is set: a typo in
the firmware (`FEA0` instead of `FEA1`) fails the method after the value is set. The kernel module reads the value
back, so the setting works; the message can be ignored.

## GPU temperature limit shows 135 °C (older firmware, e.g. Legion 5 15IAH7H)

A firmware bug (`0x87` instead of 87); only the reported value, the limit set in the Custom mode is used.

## Reporting a bug

Open an [issue](https://github.com/bolekjar/lenovo-legion-linux-toolkit/issues) and attach the archive of
**About → Export Diagnostics…**: the logs of the application and of the daemon, the settings and the profiles, the
state of all settings, the data the kernel module read from the firmware (tables of the fans, limits, lights), dmesg,
the journal, the kernel modules, the PCI devices and the CPU frequencies. The serial
numbers, the UUID, the host name and the user name are replaced by `***`.

- Turn on debug logging first for more details (Settings → Daemon → Debug logging, then restart the daemon).
- For a new model or an older firmware check **Include firmware tables**: the ACPI tables (DSDT, SSDT, …) and the
  WMI descriptions of the BIOS. The tables with the Windows license (MSDM, SLIC) are never included.
