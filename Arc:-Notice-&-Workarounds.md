### First boot
* The first boot after DSM installation can take up to 20 minutes. So stay patient.

### AME Workaround (If Arc Patch isn't working)
* Select random Serial/Mac while configure the Loader
* Add Amepatch and codecpatch to get AME working.
* In this case you will loose QC Functions.

### QC Workaround
* Select Arc Patch and Build
* It is possible that you will not be able to use AME (on SA6400).

### Network
* If you don’t get an ip while boot, shut down and power on (not restart) Device. Check for fastboot/silentboot is disabled.
* If you encounter issues with Syno Connection or DSM Installation, disable IPv6 and DoT / DoH.
* If you have an issue that your DSM is not shown in Network: Switch LKM "prod" or "dev" both can work, depends on Hardware.

### Disks
* If your SAS Disks are not detected: Make sure your Disks use 512e or 4kn Blocksize.
* Disks need a unique Serial, this can cause Issues with Raid/SCSI Controller. Best to use HBA and avoid using LSI Logic SAS in Hypervisor.

### Disks: Hibernation / HDD Sleep
* Statement from Synology Support to Hdd Hibernation:

`We actually recommend turning off hibernation, as the constant sleeping and waking of the drives can cause more wear and tear on the drives, and NAS class or higher drives are designed to run 24/7.`

Possible this will help: [Syno Tutorial](https://kb.synology.com/en-au/DSM/tutorial/What_stops_my_Synology_NAS_from_entering_System_Hibernation#:~:text=Your%20Synology%20NAS%20cannot%20hibernate,temporarily%20for%20read%2Fwrite%20operations)

### HP Systems
* If you have an issue that your DSM is not booting correctly: Set Directboot to "true". (Some HP Systems(Mostly HP Microserver will only work with Directboot.)
* If you use a HP P420i Controller -> https://www.youtube.com/watch?v=JuaezJd4C3I

### nVidia GPU
* This should work for the most Systems: https://github.com/pdbear/syno_nvidia_gpu_driver
* Check for working GPU `nvidia-smi`

### SA6400 and i915
* i915 Modules are builtin for up to 13th Gen. So try this first.
* It is possible you need to add a specific cmdline value. Cmdline Menu in Loader for Details.
* If integrated i915 isn't working: https://blog.jim.plus/blog/post/jim/synology-sa6400-with-i915

### i915 on other supported Models
* Add i915 Addon
* Check the output of ssh commands: `lspci -nnk` (Your iGPU should have Device Class [0300] | `lsmod` look for i915 is loaded | `cat /dev/dri` there should be some output | `dmesg | grep i915`

![Screenshot 2023-12-19 225533](https://github.com/AuxXxilium/AuxXxilium/assets/67025065/8d42c3ed-9c3b-498d-8e99-48344b56d738)

### New Options > 24.3.26 (To use these, it is possible that you have to clean your browser cache)

**In Recovery Mode you can choose:**
* http://ip:5000/web_index.html <- Mixed Mode with Webterminal and Fileexplorer
* http://ip:7681/ <- WebTerminal Access
* http://ip:7304/ <- Fileexplorer
* http://ip/webman/clean_system_disk.cgi <- Clean System Disk (Logs and Update Files)
* http://ip/webman/reboot_to_loader.cgi <- Reboot to Config Mode
* http://ip/webman/get_logs.cgi <- To get Bootlog

**In Config Mode you can choose:**
* http://ip/webman/clean_system_disk.cgi <- Clean System Disk (Logs and Update Files)
* http://ip/webman/reboot_to_loader.cgi <- Reboot to Config Mode
* http://ip/webman/get_logs.cgi <- To get Bootlog