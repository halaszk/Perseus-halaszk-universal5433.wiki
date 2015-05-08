# Features / changelist:
Some functions and code ported from perseus kernels THX AndreiLux for this!
This kernel is based on N910CXXU1BOB4 and perseus.

**Kernel V0.1-V1.0:**
* Updated to BOC5 sourcedrop
* merged mainstream source updates from SM-G920F source (Galaxy S6)
* Merged GPU DVFS governor driver from SM-G920F
* exFat working.
* init.d support
* Variety of hotfix patches from upstream updated to their final forms.
* NFS (in-kernel), CIFS, NTFS (as modules) supported.
* Auto-rooting kernel.
* Undervolting support. (controlled it from synapse)
* Overclocking support for CA57 cores up to 2.1GHz
* Overclocking support for CA53 cores up to 1.8GHz
* GPU-MALI: added 800MHz, 733MHz OC freqs 
* Added GPU Voltage and Clock Control interface
* You can check your stored MALI-GPU settings with this software:
[Download MaliStatus-T628MP6.apk](http://198.178.123.199/megosztasok/N900/MaliStatus-T628MP6.apk)
* Added Internal-and-Memory-and-ISP-frequency-voltage-control, it can controlled by Synapse
* Custom LED controls implemented; Exposed most variable controls for the notification LED via sysfs and Synapse (LED tab).
* The kernel will remove the main KNOX related APKs from the ROM by itself.
* The kernel auto-install Synapse from AndreiLux.
* I/O controls from Synapse
* Cortexbrain script functions from Dorimanx SGSII kernel with auto screen on/off module
* Added new PM kernel driver from Yank555.lu
* Kernel sched optimizes
* Added governor selectable for synapse
* Added and updated ROW I/O scheduler to latest version
* Enabled new power_suspend interface by default
* Added dynamic sync control interface uses new power_suspend interface (default enabled it)
* ARM: add support for kernel mode NEON and enable it. Force use to it for boost benchmark and performance
* Updated ZRAM from linux 3.15 base
* Updated zsmalloc from linux 3.15 base
* Added ZRAM control to synapse (Default disabled)
* Decrease RX wakelock time on WIFI driver to reduce wifi_os wakelock and you can controlled it by synapse
* Enabled AIO in kernel configuration
* MMC: disable crc for better performance
* ETC.! See more details under github-commits!