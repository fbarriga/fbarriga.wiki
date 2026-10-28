# Install postmarketOS on the Samsung Galaxy Tab E SM-T560

This guide targets **SM-T560 / samsung-gtelwifi / armv7**, using **Simple X Mobile** and the historical **kpartx-based initramfs 3.8.12-r0**. TWRP must already be installed on the tablet.

Run all commands on Ubuntu, in the same terminal unless instructed otherwise.

## 1. Install dependencies and pmbootstrap

```bash
sudo apt update
sudo apt install git python3 python3-pip pipx adb

pipx install pmbootstrap
pipx ensurepath
```

Open a new terminal before continuing. The pmbootstrap version is pinned to the version used in this session.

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
| Additional packages | Leave empty |
| Timezone, locale, and keymap | Your preferred values |
| Other settings | Accept the defaults |

If prompted about the device being unsupported or archived, accept to continue with this device.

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

### Enable SECCOMP and SYN_COOKIES on the kernel
```bash
CONFIG=$(find $W -type f -name 'config-samsung-gtelwifi.armv7' -print -quit)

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

## 8. Generate the installation ZIP

```bash
pmbootstrap install --android-recovery-zip
```

Enter and confirm the password for your postmarketOS user when prompted.

This generates the recovery installer, including the boot image and root filesystem.

## 9. Install through TWRP

1. Power off the tablet.
2. Hold **Volume Up + Home + Power** to boot into TWRP.
3. Connect the tablet to Ubuntu over USB.
4. In TWRP, select **Advanced → ADB Sideload**, then swipe to start.
5. On Ubuntu, run:

```bash
pmbootstrap flasher --method=adb sideload
```

After installation finishes, select **Reboot → System** in TWRP.

**Notes**: the terminal command can exit with an error, check the tablet to see the real outcome, sometimes it install correctly but the command shows an error.

## 10. Connect over SSH through USB

After postmarketOS has fully booted, connect the tablet to a Linux machine with a USB cable. You can access SSH through the USB network interface at `172.16.42.1`:

```bash
ssh YOUR_USERNAME@172.16.42.1
```

Replace `YOUR_USERNAME` with the username chosen during `pmbootstrap init`, and enter the password set during image generation. For example:

```bash
ssh john@172.16.42.1
```

SSH is enabled by default by the installation command used in this guide.