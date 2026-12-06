# Configuration

## Kernel module options

Options in a file in `/etc/modprobe.d/`, e.g. `/etc/modprobe.d/lenovo-legion-options.conf`:

```
options lenovo_legion allow_low_fan_curve=1
options legion_intel_msr allow_overvolt=1
options legion_intel_msr allow_unverified=1
```

| Option | Default | Meaning |
|---|---|---|
| `lenovo_legion allow_low_fan_curve` | 0 | fan curve points below the default curve of the firmware (down to level 1) – the fans may run slowly under load |
| `legion_intel_msr allow_overvolt` | 0 | positive CPU voltage offsets up to +150 mV (without it undervolt only, down to −150 mV) |
| `legion_intel_msr allow_unverified` | 0 | offer the voltage planes not verified on the CPU model (without it only the verified ones: Core Ultra 200HX core and cache) – at your own risk |

> **Warning:** a lower fan curve or changed CPU voltage may overheat the notebook or make the system unstable.

## Daemon settings

In the application under **Settings → Daemon**:

- apply the saved settings when the daemon starts,
- save the settings when it exits,
- debug and trace logging (log in `/opt/LenovoLegion/log`),
- **Save Current Configuration** saves the hardware settings now.

## Desktop notifications

In the application under **Settings → Notification Agent**: the notification agent of your session shows, also when
the application is not running, what the keys and the firmware change (power mode, keyboard lighting, camera, Fn lock,
touchpad / Windows key, logo light, power adapter – off by default), a profile loaded by the automatic switching, a
low wattage power adapter and a daemon which is not running. **Desktop notifications** turns the agent off, every
category can be switched off. See [[D-Bus]].

## Files

| Path | Content |
|---|---|
| `/opt/LenovoLegion/data` | settings of the daemon and the GUI, profiles |
| `/opt/LenovoLegion/log` | logs of the daemon and the GUI |
| `/opt/LenovoLegion/modules` | daemon modules (`.so`) |
| `/usr/share/dbus-1/system.d/io.github.bolekjar.LenovoLegion.conf` | policy of the D-Bus interface of the daemon |
| `/etc/xdg/autostart/lenovo-legion-agent.desktop` | start of the notification agent at the login |
| `~/.config/autostart/lenovo-legion-agent.desktop` | `Hidden=true`: the agent switched off for this user |
