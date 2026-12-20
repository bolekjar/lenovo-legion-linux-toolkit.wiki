# Supported Notebooks

## Tested

| Notebook | Generation | Notes |
|---|---|---|
| Legion Pro 7 16IAX10H | Gen 10, Intel | all features |
| Legion Pro 7 16IRX9H | Gen 9, Intel | all features |
| Legion Slim 5 16APH8 | Gen 8, AMD | power profiles with Custom, power limits, temperatures, battery, CPU frequencies, AMD P-State, 4-zone RGB keyboard, Flip to Start (no Intel undervolt / Intel P-State on AMD) |
| Legion Pro 5 16ARX8 | Gen 8, AMD | everything tested works, reported by a user ([#7](https://github.com/bolekjar/lenovo-legion-linux-toolkit/issues/7)) |
| Legion 5 15IAH7H | Gen 7, Intel, older firmware (BIOS J2CN) | power profiles with Custom, power limits (configurable TGP on top of the base TGP of the card), fan curve, fan full speed, temperatures and fan speeds, 4-zone RGB keyboard, charge limit, Fn lock, camera power (Intel undervolt is locked by its BIOS) |
| Legion 5 15ACH6H | Gen 6, AMD, older firmware (BIOS GKCN) | power profiles with Custom, power limits (configurable TGP on top of the base TGP, by 5 W), fan full speed (the firmware has no fan curve), temperatures and fan speeds, GPU mode (G-Sync: Hybrid / Dedicated), the Y logo light; the firmware does not keep a GPU limit of 0 W (the application tells it) |

Other notebooks of **Gen 8 and newer** (Intel and AMD) have the same firmware interface and should work as well.

## Experimental

Other notebooks of **Gen 6 and 7 with the older firmware** (LENOVO_CPU_METHOD / LENOVO_GPU_METHOD instead of the
other mode): the same firmware interface as the tested Legion 5 15IAH7H and 15ACH6H, feedback is welcome.

## How the support is decided

- The kernel module `lenovo_legion` is loaded on the Legion models of its DMI table (`legion_models` in
  `LenovoLegion-dkms/legion-dkms.c`). On other notebooks it is not loaded (no error) and only the generic features
  are available (CPU, frequencies, NVIDIA GPU, battery, information).
- The features are enabled by what the firmware reports: a feature the notebook does not have is not shown.

## Your notebook is not listed?

Please open an [issue](https://github.com/bolekjar/lenovo-legion-linux-toolkit/issues) with:

```bash
cat /sys/class/dmi/id/product_family /sys/class/dmi/id/product_name /sys/class/dmi/id/bios_version
```

and the text of the **Information** page of the application (**Copy All**).
