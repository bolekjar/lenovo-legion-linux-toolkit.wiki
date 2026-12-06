# Architecture

```
 ┌───────────────────────┐   ┌─────────────────────┐
 │ LenovoLegion (GUI)    │   │ lenovo-legion-cli,  │
 │ Qt Quick, any user of │   │ notification agent, │
 │ the group "legion"    │   │ widgets, scripts    │
 └──────────┬────────────┘   └──────────┬──────────┘
            │ local socket              │ D-Bus (system bus)
            │ /run/lenovo-legion/       │ io.github.bolekjar.LenovoLegion
 ┌──────────▼───────────────────────────▼──────────┐
 │ LenovoLegion-Daemon (root, systemd)             │
 │ framework + modules/*.so (27 modules)           │
 └──────────┬──────────────────────────────────────┘
            │ sysfs, hwmon, powercap, NVML, HID
 ┌──────────▼──────────────────────────────────────┐
 │ kernel modules lenovo_legion, legion_intel_msr  │
 │ + standard kernel interfaces (cpufreq,          │
 │   intel_pstate, powercap, power_supply, DMI)    │
 └─────────────────────────────────────────────────┘
```

| Part | Description |
|---|---|
| `lenovo_legion` | WMI drivers of the Legion firmware: game zone, other mode (power limits), fan curve, events and keys, ACPI device VPC2004 (battery, Fn lock, camera), hwmon `legion`, `platform_profile` |
| `legion_intel_msr` | Intel CPU voltage offsets through the OC mailbox, independent of the notebook |
| `LenovoLegion-Daemon` | root service: reads and writes the hardware, checks the values, restores the settings, stores the profiles, collects the power statistics; every feature is a module, a failing module does not stop the others |
| `LenovoLegion` | the GUI, talks to the daemon only (protobuf messages over a local socket); the pages are generated from the annotations of the messages |
| `lenovo-legion-cli` | command line tool for scripts, a client of the D-Bus interface of the daemon |

Design documents in the repository: `LenovoLegion/LenovoLegion-Daemon/ModulesDesign.md` (daemon and modules),
`LenovoLegion/LenovoLegion-Application/UiDesign.md` (GUI and the power assistant).
