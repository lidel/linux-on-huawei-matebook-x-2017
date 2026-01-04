# Power Management with TLP

Extends battery life from 3-4 hours to 6-7 hours active use, 10+ hours idle.

## Installation

```bash
sudo apt install tlp tlp-rdw thermald
sudo systemctl enable --now tlp thermald
```

## Configuration

### CPU Governor Settings

Create `/etc/tlp.d/01-cpu-governor.conf`:
```bash
# CPU frequency scaling governor
# performance: Always run at max frequency
# powersave: Scale frequency based on load
CPU_SCALING_GOVERNOR_ON_AC=performance
CPU_SCALING_GOVERNOR_ON_BAT=powersave

# Intel CPU energy/performance bias
# balance_performance: Slight bias towards performance
# power: Strong bias towards power saving
CPU_ENERGY_PERF_POLICY_ON_AC=balance_performance
CPU_ENERGY_PERF_POLICY_ON_BAT=power
```

### Platform Optimization Settings

Create `/etc/tlp.d/02-matebook-optimization.conf`:
```bash
# Intel Turbo Boost
# 1: Enable CPU to boost above base frequency
# 0: Disable (saves 20-30% battery)
CPU_BOOST_ON_AC=1
CPU_BOOST_ON_BAT=0

# Intel HD 620 GPU frequency limits (MHz)
# Reduce max frequency on battery to save power
INTEL_GPU_MIN_FREQ_ON_BAT=300
INTEL_GPU_MAX_FREQ_ON_BAT=750
INTEL_GPU_BOOST_FREQ_ON_BAT=900

# Full GPU performance on AC (prevents choppy video)
INTEL_GPU_MIN_FREQ_ON_AC=300
INTEL_GPU_MAX_FREQ_ON_AC=1000
INTEL_GPU_BOOST_FREQ_ON_AC=1000

# PCIe Active State Power Management
# default: Use BIOS defaults
# powersupersave: Maximum power saving (may add latency)
PCIE_ASPM_ON_AC=default
PCIE_ASPM_ON_BAT=powersupersave

# Runtime Power Management for PCIe devices
# on: Disable runtime PM
# auto: Enable runtime PM (devices sleep when idle)
RUNTIME_PM_ON_AC=on
RUNTIME_PM_ON_BAT=auto

# Exclude drivers from runtime PM (known problematic)
RUNTIME_PM_DRIVER_DENYLIST="nouveau radeon"

# WiFi power saving (Intel 8265)
# off: Maximum performance
# on: Enable 802.11 power saving
WIFI_PWR_ON_AC=off
WIFI_PWR_ON_BAT=on

# Sound card power saving
# Time in seconds before idle audio card sleeps
# Lower values save more power but may cause audio pops
SOUND_POWER_SAVE_ON_AC=10
SOUND_POWER_SAVE_ON_BAT=1
SOUND_POWER_SAVE_CONTROLLER=Y

# NVMe SSD power management
DISK_DEVICES="nvme0n1"
# I/O scheduler: none is best for NVMe SSDs
DISK_IOSCHED="none"
# SATA/NVMe link power management
# on: No power saving
# auto: Allow device to enter low power states
AHCI_RUNTIME_PM_ON_BAT=auto
AHCI_RUNTIME_PM_ON_AC=on
# Seconds before SATA/NVMe devices sleep when idle
AHCI_RUNTIME_PM_TIMEOUT=10

# USB autosuspend
# 1: Enable USB device sleep when idle
# 0: Disable (use 0 if Bluetooth mouse/keyboard has connectivity issues)
USB_AUTOSUSPEND=1
# Blacklist problematic USB devices by ID (empty = none)
USB_BLACKLIST=""

# Platform power profile (kernel 5.14+)
# performance: Maximum performance
# balanced: Default balanced mode
# low-power: Maximum power saving
PLATFORM_PROFILE_ON_AC=performance
PLATFORM_PROFILE_ON_BAT=low-power
```


### Intel Graphics Driver Optimization

Create `/etc/modprobe.d/i915.conf`:
```bash
# Panel Self Refresh - display keeps image without GPU refresh
options i915 enable_psr=1

# Frame Buffer Compression - compress display data in memory
options i915 enable_fbc=1

# GuC/HuC firmware - offload scheduling to GPU firmware
# 2 = Enable GuC for submission and HuC
options i915 enable_guc=2

# RC6 GPU sleep states - GPU enters low power when idle
options i915 enable_rc6=1
```

Then update initramfs:
```bash
sudo update-initramfs -u
```

## Apply Changes

```bash
sudo tlp start
# Reboot for i915 changes
```

## Verification

Check power consumption:
```bash
sudo tlp-stat -b
```

Expected idle consumption:
- AC mode: 5-7W
- Battery mode: 3-4W

## Manual Performance Mode on Battery

```bash
# Force AC power settings while on battery
sudo tlp ac

# Return to automatic mode
sudo tlp start
```

## Troubleshooting

### Choppy video on AC
```bash
# Check GPU frequency
cat /sys/class/drm/card0/gt_cur_freq_mhz

# Should reach 1000 MHz on AC
# If not, verify GPU settings in /etc/tlp.d/02-matebook-optimization.conf
```

### High battery drain
```bash
# Check CPU governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# Force battery mode
sudo tlp bat
```

### Monitor power usage
```bash
# Real-time monitoring
sudo powertop

# TLP status
sudo tlp-stat -s
```