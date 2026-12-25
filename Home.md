# Lenovo Legion Linux Toolkit

Unofficial control center for **Lenovo Legion** notebooks on Linux – an alternative to Lenovo Vantage, Legion Zone
and Legion Space (Windows only).

![Home page](https://raw.githubusercontent.com/bolekjar/lenovo-legion-linux-toolkit/main/docs/screenshots/home.png)

> This project is not affiliated with Lenovo in any way. It was made by reverse engineering the ACPI/WMI firmware
> interfaces of the notebooks. Use it at your own risk.

## What it does

| Area | Features |
|---|---|
| Power | Power profiles Quiet, Balanced, Performance, Extreme and Custom (also Fn+Q), CPU and GPU power limits, `platform_profile` |
| Fans | Custom fan curve within the limits of the firmware, fan full speed |
| CPU | Threads on/off, SMT, governor, frequencies per thread, Intel / AMD P-State, uncore frequency, TCC offset, Intel undervolt |
| GPU | NVIDIA monitoring and clock offsets, the processes which hold the discrete GPU, runtime power management, Intel / AMD iGPU frequency, GPU mode (hybrid, Auto, iGPU with the discrete GPU removed from the system, dGPU), checks of the system configuration for the discrete GPU with fixes |
| Keyboard | Per-key RGB effects, 4-zone keyboards with presets (Fn+Space), white keyboard backlight, logo and port lights |
| Device | Battery conservation mode, rapid charge, USB charging when off, Fn lock, touchpad / Win key lock, Instant Boot, Flip to Start |
| Power assistant | Effective values of the settings, conflicts with fixes, measured power, temperature and throttling |
| Profiles | Save the whole configuration and load it later, restored by the daemon after a reboot, automatic switching by the power source and the running applications |
| Desktop | Notifications of the desktop (also without the application), the keys of the firmware in the desktop, a D-Bus interface and a command line tool for widgets and scripts |

## Start here

1. [[Supported Notebooks]] – is your notebook supported?
2. [[Installation]] – Arch Linux (AUR), Ubuntu 26.04+ (.deb), Fedora 44+ (.rpm) or from source.
3. [[Usage]] – the pages of the application.
4. [[Troubleshooting]] – when something does not work.
5. [[Notifications]] – the notifications of the desktop.
6. [[D-Bus]] – widgets, scripts and the command line.

## Links

- [Releases](https://github.com/bolekjar/lenovo-legion-linux-toolkit/releases) – also the Ubuntu (.deb) and Fedora (.rpm) packages
- [Issues](https://github.com/bolekjar/lenovo-legion-linux-toolkit/issues)
- [AUR package](https://aur.archlinux.org/packages/lenovo-legion-linux-toolkit-release)
