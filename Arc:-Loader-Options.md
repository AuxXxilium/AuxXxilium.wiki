### USB Mount (only nonDT)
* false = USB Device as Device (Default)
* true = USB Device as Internal (If supported)
* force = USB Device are Forced to Load as Internal

### Cmdline Options
* disable_mtrr_trim (Disables kernel trim any uncacheable memory out.)
* intel_idle.max_cstate=1 (Set the maximum C-state depth allowed by the intel_idle driver.)
* pcie_port_pm=off (Disable the power management of the PCIe port.)
* pci=realloc=off (Disable reallocating PCI bridge resources.)
* libata.force=noncq (Disable NCQ for all SATA ports.)
* i915.enable_guc=2 (Enable the GuC firmware on Intel graphics hardware.(value: 1,2 or 3))
* i915.max_vfs=7 (Set the maximum number of virtual functions (VFs) that can be created for Intel graphics hardware.)
* Additional Cmdline Options -> [Linux Kernel Parameters](https://static.lwn.net/kerneldoc/admin-guide/kernel-parameters.html)

### DirectBoot

* Set Arc - Advanced - Direct Boot - "true"
* Only use if you have problems to start the DSM
* Only use if your Hardware will not be found while boot to DSM
* Only use if you have other problems while booting (especially on HP Clients and Microserver)
* Make sure you have rebuilded the Loader after setting Direct Boot to true.