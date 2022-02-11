The PREEMPT_RT and PREEMPT kernels posted here have default CPU governor set to "performance".

However, Raspberry Pi OS images may have a startup script enabled which sets the performance governor to "ondemand".

To check current setting:
```
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
ondemand
ondemand
ondemand
ondemand
```

check if raspi-config service is running:
```
service --status-all | grep raspi-config
 [ + ]  raspi-config
```

install rcconf package, and use it to disable raspi-config service.  
rcconf can also be run without arguments view/set other rc-type services.
```
sudo apt -y install rcconf
sudo rcconf --off raspi-config
reboot
```

Check:
```
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
performance
performance
performance
performance
```

