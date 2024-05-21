### Addons

`>>> Make sure you only select additional Addons you need! <<<`

* **disks**: Patches Syno Storage Map to match your Config (always selected)
* **eudev**: Eudev Daemon - to get your Devices working (always selected)
* **localrss**: Local RSS Server for DSM Installation (always selected)
* **misc**: Utilities we need (always selected)
* **wol**: WOL enable Wake on LAN (always selected)
* **acpid**: ACPI Daemon - to use ACPI Features (always selected)
* **updatenotify**: Notify User inside DSM if Arc Update is available (always selected)
---
`Note: Some App specific Patches need a reboot after App Installation to apply.`

* **amepatch**: Patch for Syno AME (Don't use with Arc Patch)
* **bootwait**: Checks if all Device are ready before proceed to Boot
* **codecpatch**: Patch for Synocodectool (Don't use with Arc Patch)
* **cpuinfo**: Adds real CPU Informations to Control Panel
* **expands**: Update ca.cert & usb.ids
* **hdddb**: Adds your Drives to DSM DriveDB
* **hostspatch**: Prevent DSM from calling Home, can break Syno Services
* **i915**: Patch i915 Modul for some Intel iGPU (Only Apollolake & Geminilake Models)
* **nvmecache**: Create NVMe Cache on DS918+, DS419+, DS719+, DS1019+, DS1621xs+ and RS1619xs+
* **nvmevolume**: Create NVMe Storage Volume in DSM
* **nvmesystem**: Install DSM to NVMe Disk (If not using SA6400, it will not be possible to create a Storage Pool on NVMe Disk)
* **powersched**: Allows to use Timed Power Feature
* **sensores**: Install sensors package to monitor temperature of CPU and other components
* **surveillancepatch**: Patch [Surveillance Station 9.1.2](https://global.synologydownload.com/download/Package/spk/SurveillanceStation/9.1.2-10854/SurveillanceStation-x86_64-9.1.2-10854.spk) on all non DVA Models
(Feed will reload every hour, needed to bypass Security/Timebomb in DSM)

`To remove an Addon you need to deselect it in List, rebuild Loader and select "Force Reinstall DSM" in Grub`