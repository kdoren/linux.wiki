### Building PREEMPT_RT kernel for Raspberry Pi

You can clone this repo for pre-patched sources if that meets your needs (you want different config options for same version).  
Otherwise, you can work with upstream sources:  
* Find and checkout a raspberrypi/linux commit which has a matching rt patch set
* Typically, the commit will be titled "Merge remote-tracking branch 'stable/linux-5.10.y' into rpi-5.10.y" by "popcornmix"
* get the matching patch set from https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/5.10/older
* Pi3 operation requires the same raspberry-pi rt patches that were used on the "official" rpi-4.19.y-rt kernel.
  - Rebased patch set is here:  https://raw.githubusercontent.com/kdoren/linux/rpi-5.10.35-rt/0001-usb-dwc_otg-fix-system-lockup.patch


Example:  raspberrypi/linux has a merge commit for linux 5.10.59, and there exists rt patch set for 5.10.59.

**To build:**   
Get kernel sources and apply any patches:
```
git clone https://github.com/raspberrypi/linux.git
wget https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/5.10/older/patch-5.10.59-rt51.patch.xz
wget https://raw.githubusercontent.com/kdoren/linux/rpi-5.10.35-rt/0001-usb-dwc_otg-fix-system-lockup.patch
cd linux
# checkout the merge commit for raspberrypi linux 5.10.59
git checkout -b rpi-5.10.59-rt  22201d4868f66aa7773d5c4bad7bab1795ee6757
xzcat ../patch-5.10.59-rt51.patch.xz | patch -p1
cat ../0001-usb-dwc_otg-fix-system-lockup.patch | patch -p1
```

Install any build prerequisites:  [[Kernel-Build-Prerequisites]]

Then configure and build. 

In "make menuconfig", I use options: PREEMPT_RT, 1000 Hz timer, performance CPU governor.  
Building 64-bit PREEMPT_RT kernel requires disabling KVM.  
Make sure to save the config in the default file ".config"  

**32-bit kernel:**
```
export KERNEL=kernel7l
export ARCH=arm
make bcm2711_defconfig
make menuconfig
make -j4 zImage modules dtbs
make -j4 bindeb-pkg
```

**64-bit kernel**  
64-bit kernel has additional issues:  
* KVM must be disabled before PREEMPT_RT can be selected.
* CROSS_COMPILE must be set if building on 32-bit system
* need to make "Image", not "zImage"
* when booting, in config.txt, "arm_64bit=1" must be set  
```
export ARCH=arm64
export KERNEL=kernel8
export CROSS_COMPILE=/opt/aarch64/bin/aarch64-linux-gnu-
make bcm2711_defconfig
make menuconfig
make -j4 Image modules dtbs
make -j4 bindeb-pkg
```
