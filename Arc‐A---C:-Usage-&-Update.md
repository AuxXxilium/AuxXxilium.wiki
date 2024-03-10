## Use Arc Loader

To use this project, download the latest Image available and 'burn' it to a `USB Stick` or `virtual SATA Disk 0:0 in Hypervisor`. Set first Bootdevice in Bios to match the Bootmedia and follow the Informations on the screen. When booting, the user can call the "arc.sh" command from the computer itself, access via SSH. You can also use the virtual Terminal (ttyd) by typing the Address provided on the Screen `http://(IP):7681`. The loader will automatically increase the Size of the last Partition and use the free Space as Cache.

### DSM Installation

* DSM will be installed to all Disks in System, at first Installation or later if you create a Storage Pool!
* It is not possible to install DSM to a specified Disk if you connect more Disks!

### Reboot to Arc from DSM

* Reboot to Loader from DSM `loader-reboot.sh config` or `/usr/sbin/loader-reboot.sh config`.

### Arc Update

* Best option is to replace the Bootmedia with the new Arc Version
* Or you use Reboot to Config `loader-reboot.sh config` - There is an automated Check and Installation for Updates

### DSM Update

* You can Update to every new Version of DSM until the Buildnumber will not change, without Loader Update.

`Note: All build later than 23.10.1b have livepatching - If a new DSM Version is found and your Loader doesn’t support it, the Loader will try to get latest source from Github. If there is no Update at this time, you only have to wait for the new files and boot again. `