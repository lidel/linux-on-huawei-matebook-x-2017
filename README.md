# Debian Linux on Huawei MateBook X (2017)

> Brain dump: MateBook X running Debian Linux

![](https://web.archive.org/web/20170805112512if_/https://www.notebookcheck.net/fileadmin/Notebooks/Huawei/MateBook_X/4zu3_huawei_matebook_x_teaser.jpg)

## Background

First Huawei MateBook X was released in 2017.
It came with proprietary Microsoft Windows 10 and there was very little information available on its Linux support.

I am running Debian on it. This repository documents what works and what does not.

Nearly 10 years later, it still runs great. The CPU is a bit slow by modern standards, but it is fantastic for basic CLI work and web browsing.

## Hardware Support

| Component | Status | Notes |
|-----------|--------|-------|
| CPU | Working | Intel Core i5-7200U, all power states supported |
| Graphics | Working | Intel HD 620, needs configuration for video performance |
| Display | Working | 2160x1440, backlight control needs configuration |
| WiFi | Working | Intel 8265, requires firmware-iwlwifi |
| Bluetooth | Working | Intel, see [details below](#bluetooth) |
| Audio | Working | Right speaker needs a module option, see [Audio](#5-audio) |
| Touchpad | Working | Needs configuration for tap-to-click |
| Battery | Working | 40Wh when new, accurate reporting |
| USB-C | Working | Both ports, left supports charging |
| Fingerprint | Not working | Experimental third-party driver exists: [threez/matebook-fingerprint](https://github.com/threez/matebook-fingerprint) (not tested here) |

## Essential Setup

### 1. Power Management

Default battery life is 3-4 hours. With TLP optimization: 6-7 hours active use, 10+ hours idle.

See [power-management-tlp.md](power-management-tlp.md) for configuration.

### 2. Touchpad

Enable tap-to-click and natural scrolling:

```bash
sudo tee /etc/X11/xorg.conf.d/40-libinput.conf << 'EOF'
Section "InputClass"
    Identifier      "touchpad"
    MatchIsTouchpad "on"
    Driver          "libinput"
    Option          "Tapping" "on"
    Option          "NaturalScrolling" "true"
    Option          "AccelSpeed" "0.3"
EndSection
EOF
```

Restart X11 or reboot.

### 3. Graphics and Display Backlight

Use the `modesetting` driver, which is built into Xorg:

```bash
sudo tee /etc/X11/xorg.conf.d/30-intel.conf << 'EOF'
Section "Device"
    Identifier  "Card0"
    Driver      "modesetting"
EndSection
EOF
```

Avoid the old `intel` driver (`xserver-xorg-video-intel`). On Debian 13 it looks for `i965_dri.so`, which Mesa no longer ships, and GLX falls back to software rendering. If you followed an older version of this guide, remove `/etc/X11/xorg.conf.d/20-intel.conf`.

Check that OpenGL is accelerated (`glxinfo` is in `mesa-utils`):

```bash
glxinfo -B | grep -E 'Accelerated|renderer'
```

Install brightness control:
```bash
sudo apt install brightnessctl
```

Then bind `brightnessctl set 10%+` and `brightnessctl set 10%-` to your brightness keys.

For a wrapper that also shows a notification, see [backlight-ctl.sh](https://github.com/lidel/dotfiles/blob/master/bin/backlight-ctl.sh) in my dotfiles.

`xbacklight` does not work with the `modesetting` driver (`No outputs have backlight property`).

### 4. WiFi Firmware

```bash
sudo apt install firmware-iwlwifi
sudo systemctl restart NetworkManager
```

Avoid `swcrypto=1` in `/etc/modprobe.d/iwlwifi.conf`. It is often suggested as a workaround, but moves WiFi encryption from the card to the CPU.

### 5. Audio

Without this, only the left speaker works. The kernel includes a fix for this laptop (codec ALC298, subsystem `19e5:3201`), but does not enable it by default:

```bash
echo 'options snd-hda-intel model=huawei-mbx-stereo' | sudo tee /etc/modprobe.d/huawei-sound.conf
sudo reboot
```

Test both sides (`speaker-test` is in `alsa-utils`):

```bash
speaker-test -c2 -t wav -l1
```

### 6. Performance Tuning

See [performance.md](performance.md) for SSD TRIM on LUKS, compressed swap and CPU mitigations.

## Bluetooth

Following `apt install bluetooth` from [BluetoothUser](https://wiki.debian.org/BluetoothUser) guide should be enough.
I also installed `blueman` and run `blueman-applet &` for a handy tray icon in i3 status bar.

### Bluetooth Troubleshooting

**Paired mouse does not reconnect until you search for it:** reconnecting works here with both of these in place. It is not clear which one matters, so try them one at a time.

Make sure `KernelExperimental` is not enabled in `/etc/bluetooth/main.conf`, then reboot:

```ini
#KernelExperimental = true
```

Run a short scan at login, e.g. from `~/.xsession`:

```bash
(sleep 5 && bluetoothctl --timeout 5 scan on) &
```

**Mouse or keyboard drops out when idle:** USB autosuspend may be too aggressive for the Bluetooth adapter. Exclude it in TLP, e.g. in `/etc/tlp.d/02-matebook-optimization.conf`, then run `sudo tlp start`:

```bash
USB_EXCLUDE_BTUSB=1
```

## Airplane Mode

Works as expected. Toggle with `rfkill block all` / `rfkill unblock all`.

## Known Issues

### WiFi drops after sleep

Create `/etc/systemd/system/wifi-resume.service`:
```
[Unit]
Description=Restart WiFi after resume
After=suspend.target

[Service]
Type=oneshot
ExecStart=/usr/bin/nmcli radio wifi off
ExecStartPost=/usr/bin/sleep 1
ExecStartPost=/usr/bin/nmcli radio wifi on

[Install]
WantedBy=suspend.target
```

Enable: `sudo systemctl enable wifi-resume.service`

### Video playback choppy

Ensure Intel GPU runs at full speed on AC power. Check [power-management-tlp.md](power-management-tlp.md) section on GPU frequencies.

## Battery Life

With TLP optimization, measured when the battery was at 86% health (now about 75%, so expect less):

| Usage | Hours | Power |
|-------|-------|-------|
| Idle | 10-11 | 3-4W |
| Text editing | 7-8 | 4-5W |
| Web browsing | 6-7 | 5-7W |
| Video | 5-6 | 7-9W |
| Compilation | 2-3 | 15-25W |

---
*Tested with Debian 13 and kernel 6.12*
