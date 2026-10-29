# Install postmarketOS on the Samsung Galaxy Tab E SM-T560

This guide targets **SM-T560 / samsung-gtelwifi / armv7**, using **Simple X Mobile** and the historical **kpartx-based initramfs 3.8.12-r0**. TWRP must already be installed on the tablet.

Run all commands on Ubuntu, in the same terminal unless instructed otherwise.

## 1. Install dependencies and pmbootstrap

```bash
sudo apt update
sudo apt install git python3 python3-pip pipx adb zip unzip

pipx install pmbootstrap
pipx ensurepath
```

Open a new terminal before continuing. This installs the latest pmbootstrap release; it is not pinned.

## 2. Initialize pmbootstrap

```bash
pmbootstrap init
```

Choose these settings when prompted:

| Setting | Choice |
|---|---|
| Work directory | Accept the default |
| Channel | `edge` |
| Vendor | `samsung` |
| Device | `gtelwifi` (`samsung-gtelwifi`, SM-T560) |
| Kernel | Default kernel for this device |
| Username | Your preferred username |
| User interface | `sxmo-de-dwm` |
| Extra packages | Leave empty |
| Timezone, locale, and keymap | Your preferred values |
| Other settings | Accept the defaults |

If prompted about the device being unsupported or archived, choose to continue with this device.

## 3. Switch to the February 11, 2026 commit

```bash
P="$(pmbootstrap config aports)"
W="$(pmbootstrap config work)"
R="$W/chroot_rootfs_samsung-gtelwifi"

git -C "$P" fetch origin
git -C "$P" switch --detach fd38701c35
```

Use **`fd38701c35`**, dated **2026-02-11**, with commit subject `linux-next: upgrade to next-20260211`.

Keep this checkout pinned throughout the following steps; do not run `pmbootstrap pull`.

## 4. Locate the device and kernel files

```bash
DEVICEINFO="$(find "$P/device" \
    -path '*/device-samsung-gtelwifi/deviceinfo' -print -quit)"

KERNEL_APKBUILD="$(find "$P/device" \
    -path '*/linux-samsung-gtelwifi/APKBUILD' -print -quit)"

KERNEL_DIR="$(dirname "$KERNEL_APKBUILD")"
```

## 5. Apply the local fixes

### Rename the kernel patch containing a comma

Rename `fix-dtb_qcom,msm-id.patch` and update its APKBUILD references:

```bash
if [ -f "$KERNEL_DIR/fix-dtb_qcom,msm-id.patch" ]; then
    mv "$KERNEL_DIR/fix-dtb_qcom,msm-id.patch" \
       "$KERNEL_DIR/fix-dtb_qcom-msm-id.patch"
fi

sed -i 's/fix-dtb_qcom,msm-id\.patch/fix-dtb_qcom-msm-id.patch/g' \
    "$KERNEL_APKBUILD"
```

### Use gzip for the initramfs

```bash
sed -i '/^deviceinfo_initfs_compression=/d' "$DEVICEINFO"
printf '%s\n' 'deviceinfo_initfs_compression="gzip:default"' >> "$DEVICEINFO"
```

### Remove the conflicting sudo-shim recommendation

Keep `doas`, but remove the standalone `doas-sudo-shim` recommendation:

```bash
sed -i '/^[[:space:]]*doas-sudo-shim[[:space:]]*$/d' \
    "$P/main/postmarketos-base/APKBUILD"
```

### Enable SECCOMP and SYN_COOKIES in the kernel config

```bash
CONFIG="$KERNEL_DIR/config-samsung-gtelwifi.armv7"

sed -i \
  -e 's/^# CONFIG_SECCOMP is not set$/CONFIG_SECCOMP=y/' \
  -e 's/^# CONFIG_SYN_COOKIES is not set$/CONFIG_SYN_COOKIES=y/' \
  "$CONFIG"
```

### Update the package checksums

```bash
pmbootstrap checksum linux-samsung-gtelwifi
pmbootstrap checksum device-samsung-gtelwifi
```

## 6. Build the packages

```bash
pmbootstrap build --force --arch=armv7 firmware-samsung-gtelwifi
pmbootstrap build --force --arch=armv7 linux-samsung-gtelwifi
pmbootstrap build --force --arch=armv7 device-samsung-gtelwifi
pmbootstrap build --force --arch=armv7 postmarketos-initramfs
```

## 7. Prepare the rootfs and pin the historical initramfs

Initialize the device rootfs build environment, then place the patched device configuration inside it:

```bash
pmbootstrap chroot -r -- mkdir -p /etc
sudo install -D -m 644 "$DEVICEINFO" "$R/etc/deviceinfo"
```

Install and pin the historical initramfs package so the newer edge package does not replace it:

```bash
pmbootstrap chroot -r -- apk add 'postmarketos-initramfs=3.8.12-r0'
```

## 8. Bake the settings into the image

Everything in this section is written into the rootfs before the installation ZIP is generated, so the tablet needs no manual setup after the first boot.

Files placed in `/etc/skel` are copied into `/home/YOUR_USERNAME` by the installer.

```bash
SKEL="$R/etc/skel"
```

The Sxmo profile and start hook below are built from Sxmo's default files, so install `sxmo-utils` into the rootfs first (`pmbootstrap install` would install it anyway):

```bash
pmbootstrap chroot -r -- apk add sxmo-utils
```

### Partition layout

The installed system uses this layout:

| Device | Content |
|---|---|
| `mmcblk0p26` | `/` (label `pmOS_root`) |
| `mmcblk0p23p2` | `/home` (label `pmOS_home`) |
| `mmcblk0p23p1` | Unused (the kernel and initramfs are kept in `/boot` on `/`) |

The initramfs finds `/` by its `pmOS_root` label, so it does not need the `mmcblk0p23` subpartitions to boot. The running system maps them with `kpartx` before mounting `/home`.

Create `/etc/fstab`:

```bash
sudo tee "$R/etc/fstab" >/dev/null <<'EOF'
# <file system>           <mount point> <type> <options>       <dump> <pass>
LABEL=pmOS_root           /             ext4   defaults        0      0
/dev/mapper/mmcblk0p23p2  /home         ext4   defaults,nofail 0      0
EOF
```

**Note**: `/etc/fstab` must not be empty. With an empty fstab, the initramfs tries to mount the `pmOS_boot` partition itself, can't find it, and stops the boot.

Create a service that maps the `mmcblk0p23` subpartitions before the filesystems are mounted.

At this point the rootfs is still minimal, so install OpenRC first (`pmbootstrap install` would install it anyway). This provides `/etc/init.d` and `rc-update`:

```bash
pmbootstrap chroot -r -- apk add openrc
sudo install -d "$R/etc/init.d"

sudo tee "$R/etc/init.d/sm-t560-subpartitions" >/dev/null <<'EOF'
#!/sbin/openrc-run

description="Map the subpartitions of mmcblk0p23 (/home is mmcblk0p23p2)"

depend() {
	need dev
	before fsck localmount
}

start() {
	ebegin "Mapping subpartitions of /dev/mmcblk0p23"
	kpartx -afs /dev/mmcblk0p23
	eend $? || return 1

	# Mount /home here instead of relying on localmount, which can run
	# before the mapping above exists (the fstab entry has nofail, so it
	# would silently leave /home unmounted)
	if ! mountpoint -q /home; then
		ebegin "Mounting /home"
		mount /home
		eend $?
	fi
}
EOF

sudo chmod 755 "$R/etc/init.d/sm-t560-subpartitions"
pmbootstrap chroot -r -- rc-update add sm-t560-subpartitions boot
```

### Prevent device suspend

```bash
sudo install -D -m 644 /dev/null "$SKEL/.cache/sxmo/sxmo.nosuspend"
```

This ensures that the generated installation includes:
```
/home/YOUR_USERNAME/.cache/sxmo/sxmo.nosuspend
```

### Sxmo profile: taller menu, keyboard layouts, and PATH

Start from Sxmo's profile template and append the settings. The template carries a `# configversion:` line; without it, Sxmo renames the profile to `profile.needs-migration` on first start and uses its defaults instead.

```bash
sudo install -D -m 644 \
    "$R/usr/share/sxmo/appcfg/profile_template" "$SKEL/.config/sxmo/profile"

sudo tee -a "$SKEL/.config/sxmo/profile" >/dev/null <<'EOF'

# Make the menu taller
export SXMO_DMENU_PORTRAIT_LINES=14
export SXMO_DMENU_LANDSCAPE_LINES=20

# Keyboard with Ctrl, Alt, Esc, arrows
export KEYBOARD=svkbd-mobile-intl
export KEYBOARD_ARGS="-l en,symbols,navigation"

# Use the scripts in ~/.local/bin (button handler, sxmo_dmenu.sh wrapper)
export PATH="$HOME/.local/bin:$PATH"
EOF
```
**Note**: `SXMO_DMENU_LANDSCAPE_LINES` is actually used in both portrait and landscape modes.

### Fix buttons

1. Create the button handler

The packages it needs (`python3`, `py3-evdev`, `xdotool`, `xset`) are added in step 9. The user is already in the `input` group by default.

```bash
sudo install -d "$SKEL/.local/bin" "$SKEL/.local/state"

sudo tee "$SKEL/.local/bin/sm-t560-buttons.py" >/dev/null <<'PY'
#!/usr/bin/env python3

import os
import re
import selectors
import subprocess
from evdev import InputDevice, list_devices, ecodes

os.environ.setdefault("DISPLAY", ":0")

def run(*args):
    return subprocess.run(args, check=False)

def key(name):
    run("xdotool", "key", "--clearmodifiers", name)

def menu_open():
    return subprocess.run(
        ["sxmo_dmenu.sh", "isopen"],
        stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL
    ).returncode == 0

def toggle_screen():
    result = subprocess.run(
        ["xset", "q"], capture_output=True, text=True
    )
    is_off = re.search(r"Monitor is Off", result.stdout)
    run("xset", "dpms", "force", "on" if is_off else "off")

def handle(device, code):
    if device == "sci-keypad":
        if code == 116:                 # POWER
            toggle_screen()
        elif code == 115:               # VOLUME UP
            key("Up")
        elif code == 114:               # VOLUME DOWN
            key("Down")
        elif code == 102:               # HOME
            if menu_open():
                key("Return")
            else:
                # Context menu of the focused window
                subprocess.Popen(["sxmo_appmenu.sh"])

    elif device == "sec_touchscreen":
        if code == 254:                 # MENU
            run("sxmo_keyboard.sh", "toggle")
        elif code == 158:               # BACK
            key("Escape")

devices = {
    d.name: d
    for d in (InputDevice(p) for p in list_devices())
    if d.name in ("sci-keypad", "sec_touchscreen")
}

if len(devices) != 2:
    raise RuntimeError(
        f"Missing input devices; found: {list(devices)}"
    )

# Grab only physical buttons, never the touchscreen.
devices["sci-keypad"].grab()

selector = selectors.DefaultSelector()
for dev in devices.values():
    selector.register(dev, selectors.EVENT_READ)

print("SM-T560 button handler started", flush=True)

while True:
    for ready, _ in selector.select():
        dev = ready.fileobj
        for event in dev.read():
            # Handle key-down only, ignore release and repeat.
            if event.type == ecodes.EV_KEY and event.value == 1:
                try:
                    print(f"{dev.name}: {event.code}", flush=True)
                    handle(dev.name, event.code)
                except Exception as e:
                    print(f"Button handler error: {e}", flush=True)
PY

sudo chmod 755 "$SKEL/.local/bin/sm-t560-buttons.py"
```

2. Configure automatic startup with Sxmo

Start from Sxmo's default start hook (it keeps its `# configversion:` line) and append the button handler:

```bash
HOOK="$SKEL/.config/sxmo/hooks/sxmo_hook_start.sh"

sudo install -D -m 755 \
    "$R/usr/share/sxmo/default_hooks/sxmo_hook_start.sh" "$HOOK"

sudo tee -a "$HOOK" >/dev/null <<'EOF'

# SM-T560 hardware button handler
(
    "$HOME/.local/bin/sm-t560-buttons.py" \
        >> "$HOME/.local/state/sm-t560-buttons.log" 2>&1
) &
EOF
```

### Fix audio

The packages it needs (`soc-sprd-audio-sc8830`, `alsa-utils`) are added in step 9.

```bash
sudo install -d "$SKEL/.config/pulse"

sudo tee "$SKEL/.config/pulse/default.pa" >/dev/null <<'EOF'
load-module module-native-protocol-unix
load-module module-alsa-sink device=hw:sprdphone,0 tsched=0 mmap=0 sink_name=sprd_out
set-default-sink sprd_out
EOF
```

```bash
sudo install -d "$R/etc/local.d"

sudo tee "$R/etc/local.d/sprdphone-audio.start" >/dev/null <<'EOF'
#!/bin/sh
/usr/bin/alsaucm -c sprdphone set _verb HiFi set _enadev Speaker
EOF

sudo chmod 755 "$R/etc/local.d/sprdphone-audio.start"
pmbootstrap chroot -r -- rc-update add local default
```

### Remove unused items from system menu

```bash
sudo tee "$SKEL/.local/bin/sxmo_dmenu.sh" >/dev/null <<'EOF'
#!/bin/sh

PROMPT=""
PREV=""

for ARG in "$@"; do
    if [ "$PREV" = "-p" ]; then
        PROMPT="$ARG"
    fi
    PREV="$ARG"
done

case "$PROMPT" in
    Sys)
        grep -Eiv '(^|[[:space:]])(Dialer|Texts|Contacts|Flashlight|Modem|Bluetooth)([[:space:]]|$)' |
            /usr/bin/sxmo_dmenu.sh "$@"
        ;;

    Networks)
        grep -Eiv 'Add APN|Add a GSM Network|Cellular Connection' |
            /usr/bin/sxmo_dmenu.sh "$@"
        ;;

    Config|Configuration)
        grep -Eiv '(^|[[:space:]])(Bluetooth|Adaptative Brightness|Adaptive Brightness|Rotate|Autorotate|Invert Colors)([[:space:]]|$)' |
            /usr/bin/sxmo_dmenu.sh "$@"
        ;;

    *)
        exec /usr/bin/sxmo_dmenu.sh "$@"
        ;;
esac
EOF

sudo chmod 755 "$SKEL/.local/bin/sxmo_dmenu.sh"
```

The `PATH` entry that makes this wrapper take precedence over `/usr/bin/sxmo_dmenu.sh` is already in the Sxmo profile above.

## 9. Generate the installation ZIP

```bash
pmbootstrap install --android-recovery-zip \
    --add=sxmo-surf,nano,htop,python3,py3-evdev,xdotool,xset,soc-sprd-audio-sc8830,alsa-utils,multipath-tools
```

| Packages | Purpose |
|---|---|
| `sxmo-surf` | Web browser |
| `nano`, `htop` | Extra tools |
| `python3`, `py3-evdev`, `xdotool`, `xset` | Button handler |
| `soc-sprd-audio-sc8830`, `alsa-utils` | Audio |
| `multipath-tools` | `kpartx`, used to map `mmcblk0p23p2` for `/home` |

Enter and confirm the password for your postmarketOS user when prompted.

This generates the recovery installer, including the boot image and root filesystem.

## 10. Patch the installation ZIP

The stock installer puts `/` inside `mmcblk0p23` (as the subpartition `mmcblk0p23p2`). This patch changes the installer inside the ZIP so that it:

- formats `mmcblk0p26` as `pmOS_root` and installs `/` there, unmounting it first if TWRP has it mounted,
- formats `mmcblk0p23p2` as `pmOS_home` and creates the home folder on it,
- keeps `/boot` on `/` instead of mounting `mmcblk0p23p1`,
- removes `modemmanager` and `bluetooth` from the OpenRC runlevels.

```bash
PMOS_ZIP="$W/chroot_buildroot_armv7/var/lib/postmarketos-android-recovery-installer/pmos-samsung-gtelwifi.zip"

(
set -e
T="$(mktemp -d)"
cd "$T"
unzip -q "$PMOS_ZIP" pmos_chroot chroot/bin/pmos_install

if grep -q 'SM-T560' pmos_chroot chroot/bin/pmos_install; then
    echo "The ZIP is already patched"; exit 1
fi

# TWRP side: unmount mmcblk0p26 if TWRP has it mounted (e.g. as /data)
cat > umount-root.sh <<'EOF'
# SM-T560: / goes to mmcblk0p26 (userdata), TWRP mounts it on /data and
# /sdcard. Collect the mounts first, unmounting while reading the mount
# table skips entries. Match by major:minor, not by device path.
P26="$(cat /sys/class/block/mmcblk0p26/dev)"
for attempt in 1 2 3; do
	mnts=""
	while read -r id parent majmin root mnt rest; do
		if [ "$majmin" = "$P26" ]; then
			mnts="$mnt $mnts"
		fi
	done < /proc/self/mountinfo
	if [ -z "$mnts" ]; then
		break
	fi
	for mnt in $mnts; do
		umount "$mnt" || umount -l "$mnt" || true
	done
done
echo "mmcblk0p26 ($P26) mounts left:"
grep " $P26 " /proc/self/mountinfo || true
echo "mmcblk0p26 holders:"
ls /sys/class/block/mmcblk0p26/holders/ || true
EOF

# Installer: / on mmcblk0p26, the old root subpartition becomes /home
cat > root-home.sh <<'EOF'

# SM-T560: install / on mmcblk0p26, reuse mmcblk0p23p2 for /home
HOME_PARTITION="$ROOT_PARTITION"
ROOT_PARTITION=/dev/block/mmcblk0p26

ui_print "Formatting home partition..."
mkfs.ext4 -O "^metadata_csum,^huge_file" -L 'pmOS_home' "$HOME_PARTITION"
EOF

cat > mount-home.sh <<'EOF'
# SM-T560: create the home folder on mmcblk0p23p2
mount -t ext4 -rw "$HOME_PARTITION" /mnt/pmOS/home
EOF

cat > services.sh <<'EOF'

# SM-T560: do not start modemmanager and bluetooth
ui_print "Disabling modemmanager and bluetooth..."
rm -f /mnt/pmOS/etc/runlevels/*/modemmanager /mnt/pmOS/etc/runlevels/*/bluetooth
EOF

sed -i '/^INSTALL_PART="\$(chroot "\$CHROOT" \/bin\/pmos_install_part)"$/r umount-root.sh' \
    pmos_chroot
sed -i \
    -e '/^partition_install_device || :$/r root-home.sh' \
    -e '/^mkdir \/mnt\/pmOS\/home$/r mount-home.sh' \
    -e '/^unzip -p pmos.zip rootfs.tar.gz | tar -xz -C \/mnt\/pmOS$/r services.sh' \
    -e '/^ui_print "Mounting pmOS_boot..."$/,/^}$/d' \
    chroot/bin/pmos_install

# Abort if any change did not apply (e.g. a newer installer version)
if [ "$(grep -c 'SM-T560' pmos_chroot)" != 1 ] ||
   [ "$(grep -c 'SM-T560' chroot/bin/pmos_install)" != 3 ] ||
   grep -q 'Mounting pmOS_boot' chroot/bin/pmos_install; then
    echo "ERROR: could not patch the installer, the ZIP was not changed"
    exit 1
fi

sudo zip -q -0 "$PMOS_ZIP" pmos_chroot chroot/bin/pmos_install
echo "ZIP patched"
)
```

The command must print `ZIP patched`. Each time you run step 9 again, it generates a fresh ZIP, so run this step again too.

## 11. Install through TWRP

**Warning**: the installation erases **everything** on `mmcblk0p26` and on `mmcblk0p23`.

Install with **ADB Sideload** as shown below. Do not copy the ZIP to the tablet and install it from `/sdcard`: if `mmcblk0p26` is the `userdata` partition, `/sdcard` lives on it, the partition stays busy while the ZIP is read, and the installer fails at "Formatting root partition...".

1. Power off the tablet.
2. Hold **Volume Up + Home + Power** to boot into TWRP.
3. Connect the tablet to Ubuntu over USB.
4. In TWRP, select **Advanced → ADB Sideload**, then swipe to start.
5. On Ubuntu, run:

```bash
pmbootstrap flasher --method=adb sideload
```

After installation finishes, select **Reboot → System** in TWRP.

**Note**: the terminal command can exit with an error even when the installation succeeded. Check the tablet to see the real outcome. The installer log is at `/tmp/postmarketos/pmos.log` in TWRP (`adb pull /tmp/postmarketos/pmos.log`).

## 12. Connect over SSH through USB

After postmarketOS has fully booted, connect the tablet to a Linux machine with a USB cable. You can access SSH through the USB network interface at `172.16.42.1`:

```bash
ssh YOUR_USERNAME@172.16.42.1
```

Replace `YOUR_USERNAME` with the username chosen during `pmbootstrap init`, and enter the password set during image generation. For example:

```bash
ssh john@172.16.42.1
```

SSH is enabled by default by the installation command used in this guide.

### Check the partition layout

```bash
df -h / /home
```

`/` must be on `/dev/mmcblk0p26` and `/home` on `/dev/mapper/mmcblk0p23p2`.

### Keep modemmanager and bluetooth disabled

Upgrading the Sxmo UI package (`apk upgrade`) adds both services back to the default runlevel. To disable them again:

```bash
sudo rc-update del modemmanager default
sudo rc-update del bluetooth default
```

## Boot display warning

**Expected behavior**: During boot, the screen will briefly display corrupted or garbled graphics before the desktop appears. This is normal for this device and does not indicate a failed installation. Allow the boot process to continue.

## 13. Troubleshooting

### Force power off

If the tablet freezes or becomes unresponsive, hold **Power + Volume Down** for approximately **15 seconds** to force it to power off.

### Enter the initramfs debug shell

To enter the early boot debug shell:

Power on the tablet.

Immediately hold **Power + Volume Up** for approximately **30 seconds**.

### Connect to the debug shell over USB

The debug shell provides Telnet access through the USB network interface.

1. Connect the tablet to a Linux computer using a USB data cable.
2. On the Linux computer, check whether the USB network interface is available:

```bash
ip -br addr
```

Look for a new network interface (typically `usb0` or `enx...`) with an IP address in the `172.16.42.0/24` subnet.

3. Connect to the tablet:

```bash
telnet 172.16.42.1
```

This opens a shell in the initramfs environment, allowing you to inspect logs and diagnose boot failures before the main operating system starts.

**Note**: Telnet access is intended for the early boot debug shell. For a successfully booted system, use SSH as described in Section 12.

### Root partition not found

The initramfs looks for the filesystem labeled `pmOS_root`. From the debug shell, check that exactly one partition, `/dev/mmcblk0p26`, has that label:

```bash
blkid | grep pmOS_root
```

If an SD card also has a `pmOS_root` partition, remove the card.

### /home is empty or not mounted

`/home` is mounted with `nofail`, so the system still boots (and SSH still works) if `mmcblk0p23p2` can't be mounted. Check the mapping service:

```bash
sudo rc-service sm-t560-subpartitions status
ls -l /dev/mapper/
sudo mount /home
```

## 14. Static screen rotation

Screen rotation is supported, but it must be set before Xorg starts (it can't be changed at runtime). To use the tablet in landscape mode, log in to the tablet over SSH and run the following commands.

### Rotate the screen

```bash
sudo mkdir -p /etc/X11/xorg.conf.d

sudo tee /etc/X11/xorg.conf.d/20-fbdev-rotate.conf >/dev/null <<'EOF'
Section "Device"
    Identifier "Framebuffer"
    Driver "fbdev"
    Option "Rotate" "CW"
EndSection
EOF
```

### Rotate the touchscreen so touches match the screen rotation

```bash
sudo tee /etc/X11/xorg.conf.d/30-touchscreen-rotate.conf >/dev/null <<'EOF'
Section "InputClass"
    Identifier "Rotated Touchscreen"
    MatchIsTouchscreen "on"
    Option "TransformationMatrix" "0 1 0 -1 0 1 0 0 1"
EndSection
EOF
```

Reboot the tablet to apply the rotation.

**Note**: in `~/.config/sxmo/profile`, set `SXMO_DMENU_LANDSCAPE_LINES=12` so the menu fits the screen.
