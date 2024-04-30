### Important for Native Installation

  - Reset Bios/UEFI to default
  - Set onboard SATA Controller to AHCI Mode
  - Disable Fastboot/Quiet Boot
  - Disable Secure Boot
  - Use USB Stick as first Boot device

### Recommended for Native Installation

  - Use UEFI (if possible)
  - Enable ACPI Support but disable C1E Support (We need this for CPU Frequency Scaling)
  - Set CPU Power/Performance Mode to OS Controlled (if possible)
  - Disable all unused Devices - DSM only can handle 8 PCI Strings

---

### Recommended for Raid/HBA

  - Disable SATA Controller if you use a Raid or HBA Controller and your SATA Controller has no drives

---

### If you encounter Problems with boot

  - Disable Serial Console in ILO, IPMI and so on...
  - Disable rBAR
  - Disable SR-IOV

---

### If you have Problems with VMM

  - Enable Vanderpool / SVM / VT-x / AMD-V
  - Possible you have to disable, but not needed on every System: Intel VT-d or AMD IOMMU