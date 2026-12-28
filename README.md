# Phonelink

Gives a Linux laptop internet through your Android phone, over Wi-Fi or a USB cable. When the
laptop has no internet and the phone is nearby, it offers to connect. One click and you are online.

**[Download the latest version](https://github.com/okijohnr/phonelink-downloads/releases/latest)**

You need Android 10 or newer (no root) and an Intel/AMD laptop with Wi-Fi and Bluetooth.

| GNOME (Fedora) | Ubuntu |
|---|---|
| ![Phonelink window on GNOME](pictures/gnome-window.png) | ![Phonelink tray menu on Ubuntu](pictures/ubuntu-tray.png) |

## 1. Phone

Open `phonelink.apk` on the phone and install it. Android asks you to allow installs from your
browser or file app, and may offer to scan the app because it is not from the Play Store. Then
open Phonelink and follow what it asks for.

## 2. Laptop

Download the file for your distro and run the command in the same folder:

| Distro | Command |
|---|---|
| Arch, CachyOS, Manjaro | `sudo pacman -U phonelink-*.pkg.tar.zst` |
| Debian 12+, Ubuntu 24.04+ | `sudo apt install ./phonelink_*.deb` |
| Fedora | `sudo dnf install ./phonelink-*.rpm` |
| Bazzite, Bluefin, Aurora, Silverblue | `rpm-ostree install ./phonelink-*.rpm`, then restart |

## 3. Pair them

1. Phone: open Phonelink, tap **Laptops**, then **Pair a laptop**.
2. Laptop: open Phonelink from the application menu and choose **Pair with a phone…**, in its tray menu or
   its window.
3. If you are asked, check that both show the same number, and say yes on the phone.

You can pair several laptops. One is connected at a time.

## Good to know

- **No tray icon** (GNOME on Fedora, Debian and Arch)? Phonelink opens as a window instead. Open it again from
  the application menu whenever you need it. `phonelink pair`, `connect`, `disconnect` and `status` work in a
  terminal.
- **Settings:** connect without asking, go back to known Wi-Fi, mark the connection as limited, disconnect when
  the phone's battery is low, and a monthly data limit.
- **USB cable:** also install adb (`android-tools` on Arch and Fedora, `adb` on Debian and Ubuntu) and turn
  on USB debugging on the phone.
- **Problems:** choose **Report a problem…** on the laptop or in the app. It collects logs in a text file and
  removes names, addresses and visited sites. Look through it, then attach it to a
  [new issue](https://github.com/okijohnr/phonelink-downloads/issues/new). Issues are public.
- **New versions:** a small file in this repository says what the newest version is. The laptop looks at it once
  a day (you can turn that off in its settings), the phone app when you open it.
- **Update:** install the newer file the same way. With rpm-ostree:
  `rpm-ostree install --uninstall phonelink ./phonelink-NEW.rpm`, then restart.
- **Remove:** `sudo pacman -R phonelink`, `sudo apt remove phonelink`, `sudo dnf remove phonelink` or
  `rpm-ostree uninstall phonelink`.
- Everything the laptop does uses your phone's data. Your carrier's terms may restrict sharing it; check
  your plan. Use at your own risk, without any warranty.

## Included software

The downloads contain unmodified [sing-box 1.14.11](https://github.com/SagerNet/sing-box/releases/tag/v1.14.11),
licensed under the GPL v3 or later: [license](sing-box-LICENSE.txt),
[source code](https://github.com/SagerNet/sing-box/tree/v1.14.11).
