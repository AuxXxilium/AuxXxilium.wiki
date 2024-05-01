### Hypervisor supported
* VMware ESXi
* QEMU/KVM Based (like Proxmox, unRAID)
* XEN based (NOT supported - possible you get it working)
* Hyper-V (NOT supported - possible you get it working)

### For all VM
* ARC Loader Disk at SATA 0:0
* Data Disks at SATA 0:1 - 0:7 / SATA x:0 - x:7 /  SCSI x:0 - x:7
* Do not use some kind of virtual LSI Logic SAS with Virtual Disks (Disk Serials are the same and DSM can't identify the Disk correctly)
* Arc Loader should build a custom Drivemap automatically (DT)
* Arc Loader will show you Drivemap Options to choose (nonDT)

### VMware ESXi Settings
* Networking - vSwitch - Edit - Security - MAC address changes - ACCEPT
* Networking - vSwitch - Edit - Security - Allow forged transmits - ACCEPT
* For VMM, Container, Docker: Networking - vSwitch - Edit - Security - Promiscuous mode - ACCEPT
* Disable Swap Systemwide in ESXi Settings: Host - Manage - Swap - Enabled - NO

### Open VM Tools for ESXi
* Get VM Shutdown/Reboot from Hypervisor Menu and advanced Features working
* Download Open-VM-Tools for DSM: [Open-VM-Tools](https://github.com/AuxXxilium/synology-dsm-open-vm-tools/releases/latest)

### Qemu Guest Agent for Proxmox/Unraid
* Use Community Package from Package Center
* https://xpenology.com/forum/topic/69482-qemu-guest-agent-install/

### Proxmox Settings

Youtube Tutorial: https://youtu.be/OSmWmQ30PuI and https://youtu.be/veg1jRxsSx0

Thanks to @diegomtnz for this Video.