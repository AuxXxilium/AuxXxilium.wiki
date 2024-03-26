## Use Arc Loader

To use this project, download the latest Image available and 'burn' it to a `USB Stick` or `virtual SATA Disk 0:0 in Hypervisor`. Set first Bootdevice in Bios to match the Bootmedia and follow the Informations on the screen. When booting, the user can call the "arc.sh" command from the computer itself, access via SSH. You can also use the virtual Terminal (ttyd) by typing the Address provided on the Screen `http://(IP):7681`. The loader will automatically increase the Size of the last Partition and use the free Space as Cache.

### DSM Installation

* DSM will be installed to all Disks in System, at first Installation or later if you create a Storage Pool!
* It is not possible to install DSM to a specified Disk if you connect more Disks!

### Use Display Output

* You can use a connected Display to setup the Loader. Loader will be shown automatically.

### Use Webterminal

* You can use Webterminal: `http://IP:7681` to setup the Loader. Loader will be shown automatically.

### Use SSH

* You can use SSH: User: `root` Password: `arc` to setup the Loader. Loader can be launched with `arc.sh`.

### Reboot to Arc from DSM

* Reboot to Loader from DSM `loader-reboot.sh config` or `/usr/sbin/loader-reboot.sh config`.

### Arc Update

* Best option is to replace the Bootmedia with the new Arc Version
* Or you can select "Upgrade Loader" in Arc Update Section
* All Subversions have to be lower or equal to Arc Release. ( Arc 23.11.1 and Addons 23.10.28 -> working / Arc 23.11.1 and Addons 23.11.4 -> not working)
* It is possible to restore your Config in Loader, but not all Versions work with new Loader.
* If you have activated hardware encryption, you will loose your hardware key for encryption.
* If you Update from a pre 24.2.1 Release, you need to do a `DSM force Reinstall`.

### DSM Update

* You can Update to every new Version of DSM until the Buildnumber will not change, without Loader Update.

`Note: All build later than 23.10.1b have livepatching - If a new DSM Version is found and your Loader doesn’t support it, the Loader will try to get latest source from Github. If there is no Update at this time, you only have to wait for the new files and boot again. `

### New Options since 24.3.26

**In DSM Junior (Install) and Recovery Mode you should be able to use the following commands:**
* http://ip/webman/clean_system_disk.cgi <- Clean System Disk (Logs and Update Files)
* http://ip/webman/reboot_to_loader.cgi <- Reboot to Config Mode
* http://ip/webman/get_logs.cgi <- To get Bootlog

**In Recovery Mode you can additionally choose:**
* http://ip:7304/ <- Fileexplorer

**In Config Mode you can choose:**
* http://ip:7681/ <- WebTerminal Access
* http://ip:7304/ <- Fileexplorer