# Supported Notebooks

## Tested

| Notebook | Generation | Notes |
|---|---|---|
| Legion Pro 7 16IAX10H | Gen 10, Intel | all features |
| Legion Pro 7 16IRX9H | Gen 9, Intel | all features |
| Legion Slim 5 16APH8 | Gen 8, AMD | power profiles with Custom, power limits, temperatures, battery, CPU frequencies, AMD P-State, 4-zone RGB keyboard, Flip to Start (no Intel undervolt / Intel P-State on AMD) |

Other notebooks of **Gen 8 and newer** (Intel and AMD) have the same firmware interface and should work as well.

## Experimental

| Notebook | Generation | Notes |
|---|---|---|
| Legion 5 15IAH7H | Gen 7, older firmware | power profiles with Custom, power limits, fan curve, fan full speed, temperatures and fan speeds, 4-zone keyboard (tested by a user) |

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
