### CPU:
  + Intel (up to 12th Gen without E-Cores)
  + AMD (working for me with 5600X)

### Ethernet:
  + Marvel FastLinQ / Aquantia AQtion AQC107 / AQC111 / AQC113 (atlantic)
  + Broadcom NetXtreme BCM5719 (tg3)
  + Intel E1000 / E1000e (e1000 / e1000e)
  + Intel i211 / i219 / i350 (igb)
  + Intel i225 / i226 (igc)
  + Intel 82599ES SFI/SFP+
  + Realtek R8125 (r8125)
  + Realtek R8168 / R8111 (r8168)
  + Realtek R8169 (r8169)
  + VMWare VMXNet3 (vmxnet3)
  + VirtIO Net

### SCSI:
  + VMWare PVSCSI (vmw_pvscsi)
  + VirtIO SCSI
  + LSI HBA (mpt3sas)
  + Adaptec HBA (aacraid)
  + HP P420i (hpsa)

### SATA:
  + VMWare SATA (ahci)
  + Intel Native SATA 3rd to 12th Gen (ahci)
  + AMD Native SATA (ahci)
  + Asmedia SATA Controller (ahci) 

### Hypervisor:
  + VMware vSphere ESXi (latest 7.0 and 8.0 Builds)
  + unRaid (depends on config)
  + Proxmox (depends on config)

### NVMe
  + WD Red SN700
  + WD Black SN850(X)
  + WD Blue SN570
  + Samsung 970 Evo (Plus)
  + Samsung 980/980 Pro

### GPU
  + Intel iGPU: 4th Gen / 7th / 8th Gen (i915) (DSM Platform: apollolake/geminilake)
  + Intel iGPU: up to 13th Gen (i915) (DSM Platform: epyc7002)
  + Nvidia GPU (with Community Package: https://github.com/pdbear/syno_nvidia_gpu_driver