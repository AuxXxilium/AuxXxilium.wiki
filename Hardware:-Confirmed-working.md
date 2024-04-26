### CPU:
  + Intel (up to 12th Gen without E-Cores)
  + AMD (working for me with 5600X)

### Ethernet:
  + Marvel FastLinQ / Aquantia AQtion AQC107 / AQC111 / AQC113 (atlantic)
  + Broadcom NetXtreme BCM5719 (tg3)
  + Intel i210 / i217 / i219 / 825xx / X520 / X540 / X710 (e1000 / e1000e)
  + Intel i211 / i350 (igb)
  + Intel i225 / i226 (igc)
  + Realtek R8125 (r8125)
  + Realtek R8168 / R8111 (r8168)
  + Realtek R8169 (r8169)
  + VMWare VMXNet3 (vmxnet3)
  + VirtIO Net

### SCSI/SAS:
  + VMWare PVSCSI (vmw_pvscsi)
  + VirtIO SCSI
  + LSI 92xx/93xx HBA (mpt3sas)
  + Adaptec HBA (aacraid)
  + HP P420i/P440ar (hpsa)

### SATA:
  + VMWare SATA (ahci)
  + Intel Native SATA 3rd to 12th Gen (ahci)
  + AMD Native SATA (ahci)
  + Asmedia SATA Controller (ahci)
  + HP B120i (ahci)

### Hypervisor:
  + VMware vSphere ESXi (latest 7.0 and 8.0 Builds)
  + unRaid (depends on config)
  + Proxmox (depends on config)

### NVMe:
  + Lexar NM790
  + WD Red SN700
  + WD Black SN770 / SN850(X)
  + WD Blue SN570
  + Samsung 970 Evo (Plus)
  + Samsung 980 (Pro)

### GPU:
  + Intel iGPU: up to 10th Gen (i915) (DSM Platform: apollolake/geminilake)
  + Intel iGPU: up to 13th Gen (i915) (DSM Platform: epyc7002)
  + Nvidia GPU (with Community Package: https://github.com/pdbear/syno_nvidia_gpu_driver) <- Please read https://blog.kkk.rs/archives/17 first!