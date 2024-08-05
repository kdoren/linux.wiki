Note:  The current Raspberry Pi OS is now 64-bit Debian "Bookworm", which has new requirements for kernel deb packages (names must end with -rpi-v8 or -rpi-2712 (no + sign at the end), and file README must exist in the deb package /overlays directory.  Releases posted in this repo starting with 6.6.35-rt34 (Aug 2024) comply with this, but earlier releases do not.  Also, the official Raspberry Pi OS now are configured as low-latency desktop preemption model, which likely eliminates the need to post low-latency kernel builds here.

We'll need to first install the desired deb package using apt,
then set the bash variable KERN to the release being installed.
The instructions below are all run as root ("sudo su" to become root)

To install from .deb package, first install the desired linux-image deb package file (change as appropriate):
```
apt install ./linux-image-6.6.35-rt34-rpi-2712_6.6.35-1_arm64.deb   # Raspberry Pi 5
apt install ./linux-image-6.6.35-rt34-rpi-v8_6.6.35-1_arm64.deb     # Raspberry Pi 4
```
Then set bash variable KERN to the release being installed (change as appropriate):
```
export KERN=6.6.35-rt34-rpi-2712   # Raspberry Pi 5
export KERN=6.6.35-rt34-rpi-v8     # Raspberry Pi 4
```

Then run the following commands (copy and paste the entire block):
```
KERNDIR=/boot/$KERN
CONFDIR=/boot
[[ -d /boot/firmware ]] && KERNDIR=/boot/firmware/$KERN && CONFDIR=/boot/firmware
mkdir -p /$KERNDIR/
cp -dr /usr/lib/linux-image-$KERN/* /$KERNDIR/
mv $KERNDIR/overlays $KERNDIR/o
[[ -d /usr/lib/linux-image-$KERN/broadcom ]] && cp -d /usr/lib/linux-image-$KERN/broadcom/* /$KERNDIR/
touch /$KERNDIR/o/README
cp /boot/vmlinuz-$KERN /$KERNDIR/
cp /boot/initrd.img-$KERN /$KERNDIR/
cp /boot/System.map-$KERN /$KERNDIR/
cp /boot/config-$KERN /$KERNDIR/
cp /$CONFDIR/cmdline.txt /$KERNDIR/
cat >> /$CONFDIR/config.txt << EOF

[all]
kernel=vmlinuz-$KERN
initramfs initrd.img-$KERN
os_prefix=$KERN/
overlay_prefix=o/$(if [[ "$KERN" =~ 'v8' ]]; then echo -e "\narm_64bit=1"; fi)
[all]
EOF

```

Then reboot.
```
$ uname -a
Linux raspberrypi 6.6.35-rt34-rpi-2712 #1 SMP PREEMPT_RT Mon Aug  5 02:04:40 PDT 2024 aarch64 GNU/Linux
```
multiple kernels can be installed on the same system.
In that case, in config.txt, change [all] to [none] at beginning of config.txt section for all but the desired boot kernel.

overlay prefix/subdirectory is set to "o/' instead of "overlays/" to avoid overlay load failures with long filenames.