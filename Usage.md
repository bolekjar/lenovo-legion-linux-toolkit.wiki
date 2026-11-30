# Usage

Start **Lenovo Legion** from the application menu or run `/opt/LenovoLegion/LenovoLegion`. The GUI runs as a normal
user of the group `legion` and talks only to the daemon, which keeps the settings applied also without the GUI.

## Home

![Home](https://raw.githubusercontent.com/bolekjar/lenovo-legion-linux-toolkit/main/docs/screenshots/home.png)

- **HW monitoring** at the top: temperatures, frequencies, power, utilization and fans. The check box in the title of
  the CPU / GPU group opens a details window.
- **Power profiles** on the left (also Fn+Q), **Saved profiles** below them.
- **Power assistant** bar under the tabs, see [[Power Assistant]].
- Tabs:

| Tab | Content |
|---|---|
| CPU Control | SMT, threads on/off, governor; P- and E-cores separately on hybrid Intel CPUs |
| CPU Freq Control | minimum and maximum frequency of every thread |
| CPU Power | Intel / AMD P-State (mode, turbo / boost, energy preference), uncore frequency, TCC offset, CPU voltage offsets |
| GPU | NVIDIA clock offsets, integrated GPU frequency, power management of the discrete GPU |
| System | PCIe power saving (ASPM), when the BIOS allows it |
| Power | CPU and GPU power and temperature limits of the profile |
| Fan Curve | 10 points within the limits of the firmware, fan full speed |
| Device | touchpad, Win key, Fn lock, camera, overdrive, battery, Instant Boot, Flip to Start, GPU mode |

Changes of several values are applied by **Apply** in the bar at the bottom, switches at once. Power limits and the
fan curve can be changed only in the **Custom** profile. Tabs with the Lenovo icon need the Lenovo kernel module.

## Keyboard

![Keyboard](https://raw.githubusercontent.com/bolekjar/lenovo-legion-linux-toolkit/main/docs/screenshots/keyboard.png)

Click a key or a light bar to select its LED (Ctrl+click adds, drag selects a rectangle), choose an effect and colors
and press **Add Effect**. 4-zone keyboards have presets Off and 1 – 4 (also Fn+Space) with an effect, speed,
brightness and the colors of the zones.

## Profiles

Save the current configuration under a name and load it later. The daemon applies and stores the profiles, so they
work without the GUI.

## Settings

Theme, tray, logging, the power assistant, the daemon (apply the settings on start, save them on exit) and **Reset to
Defaults**.

## Help

A system check of the daemon, the kernel modules, NVML and the RGB keyboard with hints how to fix a missing part.

## Command line

```bash
/opt/LenovoLegion/lenovo-legion-cli --help
/opt/LenovoLegion/lenovo-legion-cli --mode                     # current power profile
sudo /opt/LenovoLegion/lenovo-legion-cli --smart-fan-set Quiet
/opt/LenovoLegion/lenovo-legion-cli pwr-get --all              # CPU and GPU power limits
```
