# Eclipse-Thermal-killer

A full-layer thermal disabler module for MediaTek devices (specifically built and tested on **Xiaomi Redmi Note 10S / `rosemary` - Helio G95**) designed to eliminate thermal throttling across userspace daemons, kernel thermal zones, and MediaTek PPM policies.

> [!WARNING]
> **Hardware & Battery Safety Notice**
> This module completely disables thermal protection layers on your SoC and battery. Sustained heavy workloads (such as gaming while charging) without thermal limits can cause battery temperatures to exceed 45°C, accelerate battery degradation, or trigger sudden hardware thermal shutdowns. Use responsibly and monitor your device temperatures.

## Features

- **Userspace Thermal Daemon Termination:** Stops and suppresses vendor thermal services (`mi_thermald`, `thermal`, `thermal_manager`, `thermalloadalgod`, `vendor.thermal-hal`, `vendor.thermal-hal-2-0.mtk`, and `vendor.thermal.symlinks`).
- **System Properties Override:** Sets `ro.vendor.mtk_thermal_enable=0` and `persist.vendor.thermal.mode=0` early at boot via `system.prop`.
- **Kernel Thermal Zones Disabled:** Switches all `/sys/class/thermal/thermal_zone*/mode` nodes to `disabled`.
- **MediaTek Cooler & PPM Reset:** Clears MTK thermal cooler limits (`/proc/driver/thermal/cl*`) and disables `PPM_POLICY_THERMAL` in `/proc/ppm/policy_status`.

## Compatibility

- **Root Solutions:** KernelSU, KernelSU-Next, APatch, Magisk
- **Target SoC:** MediaTek Helio G95 (`MT6785`) / compatible MediaTek platforms

## Installation

1. Download the latest release `.zip` from the [Releases](https://github.com/Syqmhmmmd-commits/Eclipse-Thermal-killer/releases) page.
2. Open **KernelSU-Next** (or Magisk / APatch) and navigate to the **Modules** tab.
3. Tap **Install**, select the downloaded `.zip` archive, and wait for the flash process to complete.
4. **Reboot** your device.

## Verification

To verify that all thermal layers are disabled after rebooting, run the following commands in a root shell (`su`):

```sh
# 1. Verify userspace thermal services are stopped
getprop | grep "init.svc.*thermal"

# 2. Verify all kernel thermal zones are disabled
cat /sys/class/thermal/thermal_zone*/mode

# 3. Verify MediaTek PPM thermal policy is disabled
grep -i thermal /proc/ppm/policy_status
