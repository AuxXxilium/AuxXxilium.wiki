# Welcome to Wiki for Arc Loader

This is the old Wiki -> New Location [FAQ & Wiki](https://auxxxilium.tech/wiki/)

## Important
* It is highly recommended to use a fast USB flash drive (USB 3.0 or better) otherwise you will get a kernel panic.
* You must have at least 4GB of RAM, both in Native/Baremetal and VMs.
* Upgrade DSM 6 to DSM 7 can cause some Issue, please use clean Disks for DSM 7 (Partition Layout and Size changed).
* The DSM kernel is only compatible with SATA Controller, not HBA/Raid/etc. For Device-Tree Models (DT) SATA and HBA Controller are working, SCSI/Raid Controller are in experimental Stage. For nonDT Models, all Type of Controller (like HBA/Raid/SCSI Controller) may work.
* Arc will NOT run (now and in Future) on every Hardware! Every Module/Driver must be ported to get Support for this Device.

## Limitations

* x64 / x86-64 / amd64 capable CPU
* DHCP Server necessary
* Min 1 Sata/SAS Drive for System installation (Except SA6400 with nvmesystem Addon)
* Max 8 Drives per Satacontroller
* Max 26 Drives per System
* Max 8 NIC per System
* If you use "Arc Patch" you can only use each Model once in your Account.