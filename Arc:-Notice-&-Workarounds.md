### First boot
* The first boot after DSM installation can take up to 20 minutes. So stay patient.

### Network:
* If you have an issue that your DSM is not shown in Network: Switch LKM "prod" or "dev" both can work, depends on Hardware.
* If you don’t get an ip while boot, shut down and power on Device. (do not restart and check that fastboot/silentboot is disabled)
* If you encounter issues with Syno Connection, disable IPv6 and DoT / DoH.
* If you use Realtek Chips, go to Modules in Arc and deselect one of r8168 / r8169 / r8169_lk ... - Build and boot again.

### Disks:
* If your SAS Disks are not detected: Make sure your Disks use 512e or 4kn Blocksize.
* Disks need a unique Serial, this can cause Issues with Raid/SCSI Controller. Best to use HBA and avoid using LSI Logic SAS in Hypervisor.

### USB Mount (only nonDT):
* false = USB Device as Device (Default)
* true = USB Device as Internal (If supported)

### HP Systems:
* If you have an issue that your DSM is not booting correctly: Set Directboot to "true". (Some HP Systems(Mostly HP Microserver will only work with Directboot.)
* If you use a HP P420i Controller -> https://www.youtube.com/watch?v=JuaezJd4C3I

### nVidia GPU
* This should work for the most Systems: https://github.com/pdbear/syno_nvidia_gpu_driver

### SA6400 and i915
* i915 Modules are builtin for up to 13th Gen. So try this first.
* It is possible you need to add a specific cmdline value. Cmdline Menu in Loader for Details.
* If integrated i915 isn't working: https://blog.jim.plus/blog/post/jim/synology-sa6400-with-i915

### i915 on other supported Models
* Add i915 Addon
* Check the output of ssh commands: `lspci -nnk` (Your iGPU should have Device Class [0300] | `lsmod` look for i915 is loaded | `cat /dev/dri` there should be some output | `dmesg | grep i915`

![Screenshot 2023-12-19 225533](https://github.com/AuxXxilium/AuxXxilium/assets/67025065/8d42c3ed-9c3b-498d-8e99-48344b56d738)
