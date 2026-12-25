# Power Assistant

Many settings depend on each other: the power profile, the CPU and GPU power limits, the P-State and the energy
preference, the frequencies, disabled threads, the TCC offset, the fan curve and the power adapter. The **Power
assistant** bar under the tabs of the Home page tells what they really give, what they are good for and where they
conflict. It reacts to every change at once – also to a change not applied yet.

## The bar

Shows the main values (e.g. *CPU 90 W sustained · up to 5.4 GHz · GPU 175 W*) and the number of the findings in the
color of the worst one. A click opens the panel.

## The panel

| Part | Content |
|---|---|
| **Good for** | the CPU and GPU limits compared with the modes of the firmware of your notebook (*CPU like Performance · GPU like Balanced*) and what the settings suit: gaming, work on the CPU, quiet work |
| **Effective settings** | sustained and short term CPU power, highest frequency, throttling temperature, threads, GPU power and temperature limit, each with what limits it; a change not applied yet as *old → new* |
| **Measured** | what really happened, collected by the daemon (see below); ↺ resets one measurement, **Details ▸** opens a table (e.g. every core) |
| **Findings** | conflicts, warnings and notes with the reason and a recommendation |

### Findings and fixes

- **Help Me** shows every change of a fix (*current → proposed value*) and applies it at once or only fills it in on
  the page. Nothing is changed without your confirmation.
- **Show** opens the tab with the setting, **Ignore** hides the finding (Settings shows ignored findings again).
- *After Apply* marks a finding caused by a change not applied yet, *Fixed by your changes* one your change removes.

Examples: a short term limit below the long term limit, turbo / boost off in a high power mode, a low wattage power
adapter, settings which waste the battery (ASPM off, the discrete GPU never powered down, the dGPU only mode), the
energy preference against the mode, a fan curve below the firmware minimum or too low for the limits, the CPU
throttling below its power limit, a problem of the system configuration for the discrete GPU (GPU Configuration of
the Device page: another GPU manager, a blacklisted driver, the Vulkan driver of NVIDIA switched off, …).

## Measured values

Collected by the daemon all the time, also without the application, and kept in memory for the last 10 minutes
(nothing is saved, older samples are dropped):

| Value | Source | Note |
|---|---|---|
| CPU power | RAPL | also AMD |
| CPU temperature and thermal throttling | coretemp, `thermal_throttle` | *% at the limit* = time at TjMax − TCC offset; short throttles of single cores (temperature peaks) and of the whole CPU (its temperature or the PROCHOT signal: the notebook tells the CPU to slow down, e.g. for a hot GPU) are informative; a table per core |
| iGPU throttling | i915 / xe throttle reasons | only while the iGPU works |
| Discrete GPU awake | PCI runtime PM counters | the GPU is not woken |
| NVIDIA power and clock limits | NVML | only while the application runs – reading NVML otherwise keeps the GPU awake |

AMD processors have no throttling counters (only the temperature); without an iGPU or dGPU their values are missing.

## Settings

**Settings → Power Assistant**: switch the assistant off, show ignored findings again, switch the collection off,
the sampling interval of the daemon (default 1 s) and how often the application reads the measured values
(default 5 s).
