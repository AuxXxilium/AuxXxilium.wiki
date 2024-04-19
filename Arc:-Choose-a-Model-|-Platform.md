### Notice
`Not every Model will run on every Hardware!`

`If you select a nonDT Model - you need to rebuild Loader after you changed Disks/Drive amount.`

### All Platforms
* Support for SATA Controller
* NVMe Cache working

### broadwell / broadwellnk - nonDT

* Hardwaresupport for Intel (may work on AMD eq. HP Microserver Gen7)
* Up to 16 Threads (broadwell) / 24 Threads (broadwellnk)
* Support for RAID/SCSI/HBA Controller
* USB Storage as Internal or External

### broadwellnkv2 - DT

* Hardwaresupport for Intel (may work on AMD eq. HP Microserver Gen7)
* 24 Threads
* Support for HBA Controller
* No Support for RAID/SCSI Controller
* USB Storage as External

### r1000 / v1000 - DT

* Hardwaresupport for AMD (may work on Intel)
* Up to 16 Threads
* Support for HBA Controller
* No Support for RAID/SCSI Controller
* USB Storage as External

### apollolake - nonDT

* Hardwaresupport for Intel (may work on AMD)
* Up to 8 Threads
* Possible to get i915 (Intel Graphics up to 10th Gen) working
* Support for RAID/SCSI/HBA Controller
* USB Storage as Internal or External

### geminilake - DT

* Hardwaresupport for Intel (may work on AMD)
* Up to 8 Threads
* Possible to get i915 (Intel Graphics up to 10th Gen) working
* Support for HBA Controller
* No Support for RAID/SCSI Controller
* USB Storage as External

### denverton* - nonDT

* Hardwaresupport for Intel (may work on AMD)
* Up to 16 Threads
* Support for RAID/SCSI/HBA Controller
* USB Storage as Internal or External
* CPU need FMA3/MOVBE Instructions

### epyc7002 - DT

* Hardwaresupport for AMD (working on most Intel)
* Up to 24 Threads (Up to 128 Threads with Custom Kernel)
* Possible to get i915 (Intel Graphics up to 13th Gen) working
* Support for HBA Controller
* No Support for RAID/SCSI Controller
* USB Storage as External
* Possible to use Custom Kernel (Switch in Loader)
* Possible to use NVMe only (need Addon)

`* Some Nvidia Graphics are working out of the Box.`
If not, you can use every Platform and [Community Package](https://github.com/AuxXxilium/AuxXxilium/wiki/Arc:-Notice-&-Workarounds#nvidia-gpu).