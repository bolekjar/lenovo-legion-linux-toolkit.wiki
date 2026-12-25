# Usage

Start **Lenovo Legion** from the application menu or run `/opt/LenovoLegion/LenovoLegion`. The GUI runs as a normal
user of the group `legion` and talks only to the daemon, which keeps the settings applied also without the GUI.

## Home

![Home](https://raw.githubusercontent.com/bolekjar/lenovo-legion-linux-toolkit/main/docs/screenshots/home.png)

- **HW monitoring** at the top: temperatures, frequencies, power, utilization and fans. The check box in the title of
  the CPU / GPU group opens a details window (the frequency of every thread with the temperature of its core on
  Intel, the clocks, load, memory, power and PCIe of the NVIDIA GPU and the processes which hold it, with their video memory). **Time window** 1 min (live), 10 or 30 min: the daemon keeps the history
  of the charts, so they are full when the application opens.
- **Power profiles** on the left (also Fn+Q), **Saved profiles** below them.
- **Power assistant** bar under the tabs, see [[Power Assistant]].
- Tabs:

| Tab | Content |
|---|---|
| CPU Control | SMT, threads on/off, governor; P- and E-cores separately on hybrid Intel CPUs |
| CPU Freq Control | minimum and maximum frequency of every thread, presets (Full range, Base frequency, Up to X GHz, Fixed X GHz) |
| CPU Power | Intel / AMD P-State (mode, turbo / boost, energy preference), uncore frequency, TCC offset, CPU voltage offsets |
| GPU | NVIDIA clock offsets, integrated GPU frequency (Intel, AMD), power management of the discrete GPU (grayed in the GPU modes iGPU and Auto: the daemon keeps the GPU powered) |
| System | PCIe power saving (ASPM), when the BIOS allows it |
| Power | CPU and GPU power and temperature limits of the profile |
| Fan Curve | 10 points within the limits of the firmware, fan full speed |
| Device | touchpad, Win key, Fn lock, camera, overdrive, logo and port lights, white keyboard backlight, battery, Instant Boot, Flip to Start, GPU mode (dGPU only after a restart, offered by a banner; in iGPU the programs which still hold the discrete GPU, a request to log in again when it came back to a running session), GPU Configuration (checks of the system for the discrete GPU with fixes) |

**Keys of the firmware** work in the desktop also without the application: the camera switch (on-screen display of
KDE / GNOME), Fn+R (refresh rate, `KEY_REFRESH_RATE_TOGGLE`), Fn+N and Fn+F9 (`KEY_PROG1` / `KEY_PROG2`, free for your
own shortcuts), Fn+F4 (microphone mute) and Fn+F8 (airplane mode). Fn+Q switches the power mode, Fn+Space the keyboard
lighting.

Changes of several values are applied by **Apply** in the bar at the bottom, switches at once. **↺** in the title of
a group sets its values back to the defaults (applied by Apply too); the tool tips say the default of every value.
Power limits and the fan curve can be changed only in the **Custom** profile. Tabs with the Lenovo icon need the
Lenovo kernel module.

**GPU modes iGPU and Auto.** In iGPU (and in Auto on the battery) the daemon stops the NVIDIA services, closes NVML and
removes the discrete GPU from the system as soon as no program holds it (it never closes a program; at the boot before
the graphical session starts). Until then it keeps the GPU powered: the firmware ejects a powered down GPU, which the
NVIDIA driver with `nvidia_drm` never finishes. Default or Auto on the charger brings the GPU back at once; the session
and Steam use it after the next login.

**GPU Configuration** (Device) checks the system for the discrete GPU: another GPU manager (supergfxd and its
leftovers), blacklists and udev rules which remove the GPU, the Vulkan driver and the EGL vendor of NVIDIA, DRM
modeset, the power management of the driver and of the PCI device, Dynamic Boost, global GPU variables, an NVIDIA
driver hung in its unload. **Fix** lists every step and applies them after confirmation. Do not use `supergfxctl` on a
Legion: it does not know the firmware of the notebook.

## Keyboard

![Keyboard](https://raw.githubusercontent.com/bolekjar/lenovo-legion-linux-toolkit/main/docs/screenshots/keyboard.png)

Click a key or a light bar to select its LED (Ctrl+click adds, drag selects a rectangle), choose an effect and colors
and press **Add Effect**. 4-zone keyboards have presets Off and 1 – 4 (also Fn+Space) with an effect, speed,
brightness and the colors of the zones. The keys of the per-key keyboard come from the keyboard itself (ANSI, ISO,
JIS), drawn on a picture of a Legion notebook with its light bars and logo. A white keyboard backlight (Off / Low /
High, also Fn+Space) is on the Device tab.

## Profiles

Save the current configuration under a name and load it later. The daemon applies and stores the profiles, so they
work without the GUI. The cards show when a profile was saved and what it contains (power profile, fan curve, CPU
voltage, …), hover a part to see its saved values; **✎** and **✕** appear on hover.

- **⚠ Not fully compatible** on a card: some settings can not be set now, the same as the load of the profile would
  report – the hardware or the BIOS changed since the save (e.g. no NVIDIA GPU with the GPU Working Mode Integrated)
  or the charger is needed (a Custom profile on the battery). The tool tip lists them and what to do; the rest of
  the profile is applied. The check follows the power source.
- **⚠ Partly applied** on the card of the profile loaded last: what could not be set at that moment.
- The **active profile** is shown in the status bar: the profile loaded or saved last while its settings are still
  set. A manual change which does not match it (or Fn+Q to another power mode) clears it.

**Automatic Switching** loads a saved profile when the power source changes: on the charger, on the battery and when
the battery is at or below a level (5 – 50 %). The daemon does it also without the GUI and when the notebook starts;
a profile you load yourself stays until the next change, changing another rule loads nothing. The battery rules offer
only profiles whose power mode works on the battery (Quiet, Balanced); Performance, Extreme and Custom need the
charger. A deleted profile is removed from the rules. The cards show which rule loads a profile.

**Applications** take precedence over the power source while they run: an application by its name (`*` allowed),
any Steam game, any Wine / Proton application or any game with GameMode – the first matching rule of the list. When
it exits (after 5 s) the power rule applies again, without it the state before the application. A profile which
needs the charger is used only on the charger. A rule can be added from the running applications.

**Presets** set typical settings where the hardware offers them:

| Preset | Settings |
|---|---|
| Battery Saver | Quiet, energy preference `power`, no turbo / boost, iGPU at its most efficient frequency, dGPU power down, PCIe ASPM `powersave` |
| Quiet | Quiet, energy preference `balance_power`, turbo, dGPU power down |
| Balanced | Balanced, energy preference `balance_performance`, turbo |
| Performance | Performance, energy preference `performance`, turbo, uncore and iGPU at their maximum |
| Gaming | as Performance and the GPU mode dGPU only (G-Sync), after a restart |
| Defaults | Balanced and the defaults of all settings, all threads enabled |

Power limits, the fan curve and the voltage offsets are not changed by the presets (except Defaults). A power mode
which needs the charger is skipped on the battery. Save the result as your own profile to tune it.

## Settings

Theme, tray, logging, the **Notification Agent** (desktop notifications and their categories, only the ones the
notebook supports, see [[D-Bus]]), the power assistant, the daemon (apply the settings on start, save them on exit)
and **Reset to Defaults**.

## Information

The model, the processor with its caches, the graphics, the system, the BIOS and the board. Every value can be copied,
**Copy All** copies everything as text (e.g. for a bug report).

## Help

A system check of the daemon, the kernel modules, NVML and the RGB keyboard with hints how to fix a missing part, the
versions of the application, the daemon and the kernel modules, and help texts of the pages.

## About

The version, the license and the links; **Export Diagnostics** makes one archive for a bug report (see
[[Troubleshooting]]). The toolkit is free, a voluntary donation by PayPal supports it.

## Command line

```bash
/opt/LenovoLegion/lenovo-legion-cli status                      # power profile, active profile, power source
/opt/LenovoLegion/lenovo-legion-cli power-profile set quiet     # quiet, balanced, performance, extreme, custom
/opt/LenovoLegion/lenovo-legion-cli profile load Gaming         # profile list / active / load / save / delete
/opt/LenovoLegion/lenovo-legion-cli types                       # the data types (CPU_POWER, GPU_POWER, FAN_CURVE, …)
/opt/LenovoLegion/lenovo-legion-cli get CPU_POWER               # all as JSON
/opt/LenovoLegion/lenovo-legion-cli get CPU_POWER cpu_ltp_limit.current_value
/opt/LenovoLegion/lenovo-legion-cli set CPU_POWER cpu_ltp_limit.current_value=80 cpu_stp_limit.current_value=100
/opt/LenovoLegion/lenovo-legion-cli set CPU_INTEL_MSR cpu.offset=-50000   # CPU voltage offset in uV
/opt/LenovoLegion/lenovo-legion-cli set KEYBOARD_FOUR_ZONE presets.1.zone1_color=#ff8000   # a color #RRGGBB
/opt/LenovoLegion/lenovo-legion-cli set RGB_CONTROLLER profile.current=2   # profile of the per-key RGB keyboard
/opt/LenovoLegion/lenovo-legion-cli monitor                     # the events of the daemon, one line each
```

The command line tool is a client of the D-Bus interface of the daemon: every value goes through the daemon (its
checks, the active profile, the application shows the change). Reading is allowed to everybody, a change to root and
the members of the group `legion` (no `sudo` needed for them). The fields are the ones of the `.proto` files
(`LenovoLegion/LenovoLegion-PrepareBuild`), `get` shows them; `--help` of every command has examples.
