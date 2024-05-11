## DSM Reinstall Mode
- Only DSM System will be reinstalled and your DSM will be deleted (in some cases) / Data on Disks should not be touched

## DSM Recovery Mode
- can be used to access files on Disks without booting DSM

### New Options > 24.3.26 (To use these, it is possible that you have to clean your browser cache)

**In Recovery Mode you can choose:**
* http://ip:5000/web_index.html <- Mixed Mode with Webterminal and Fileexplorer
* http://ip:7681/ <- WebTerminal Access
* http://ip:7304/ <- Fileexplorer
* http://ip/webman/clean_system_disk.cgi <- Clean System Disk (Logs and Update Files)
* http://ip/webman/reboot_to_loader.cgi <- Reboot to Config Mode
* http://ip/webman/get_logs.cgi <- To get Bootlog

**In Reinstall Mode you can choose:**
* http://ip/webman/clean_system_disk.cgi <- Clean System Disk (Logs and Update Files)
* http://ip/webman/reboot_to_loader.cgi <- Reboot to Config Mode
* http://ip/webman/get_logs.cgi <- To get Bootlog