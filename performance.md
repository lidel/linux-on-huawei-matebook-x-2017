# Performance Tuning

This laptop has no fan. Short bursts run at full speed, but [Notebookcheck](https://www.notebookcheck.net/Huawei-MateBook-X-i5-7200U-256-GB-Subnotebook-Review.237174.0.html) measured a drop of about 37% under sustained load, so long builds are limited by heat.

For CPU and GPU settings on AC and battery, see [power-management-tlp.md](power-management-tlp.md).

## SSD TRIM with LUKS

With full disk encryption, `discard` in `/etc/fstab` is not enough. LUKS blocks TRIM unless it is also allowed in `/etc/crypttab`. Check:

```bash
# 0 means TRIM is blocked
cat /sys/block/dm-0/queue/discard_max_bytes
```

To fix it, add `discard` to the options in `/etc/crypttab` (change `luks` to `luks,discard`), then:

```bash
sudo update-initramfs -u
sudo reboot
```

After the reboot, trim space that was freed earlier:

```bash
sudo fstrim -v /
```

Then use one of these, not both:
- `discard` in the `/` mount options in `/etc/fstab` (used here)
- the weekly timer: `sudo systemctl enable --now fstrim.timer`

Tradeoff: someone with access to the disk can see which blocks are unused.

## Compressed swap (zram)

Helps avoid stalls and out-of-memory kills with 8GB of RAM:

```bash
sudo apt install systemd-zram-generator
sudo tee /etc/systemd/zram-generator.conf << 'EOF'
[zram0]
zram-size = ram / 2
compression-algorithm = zstd
EOF
sudo reboot
```

Verify with `zramctl`.

## Cheaper Retbleed mitigation

By default the kernel uses IBRS on this CPU, which slows down system calls. Call depth tracking (kernel 6.2+) is usually cheaper. Add it in `/etc/default/grub`:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet retbleed=stuff"
```

Then:

```bash
sudo update-grub
sudo reboot
cat /sys/devices/system/cpu/vulnerabilities/retbleed   # Mitigation: Stuffing
```

It mostly helps work with many system calls, such as builds and containers. The gain was not measured on this laptop; see [Phoronix benchmarks](https://www.phoronix.com/review/linux62-intel-calldepth/2) on similar CPUs.

Tradeoff: slightly less strict than IBRS. Avoid `mitigations=off`, which disables all CPU vulnerability protections.

## Video

The GPU decodes H.264, HEVC, VP8 and VP9 in hardware, but not AV1. AV1 videos play, but use more CPU.

## SSD upgrade

The SSD is a short M.2 2242 NVMe drive, not the common 2280 size. [One owner](https://jcs.org/2017/07/14/matebook) replaced it with a Toshiba RC100.
