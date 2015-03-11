```bash
sudo lshw -short
[sudo] password for zcb: 
H/W path        Device     Class          Description
=====================================================
                           system         HP Compaq Pro 6380 MT (QV986AV)
/0                         bus            339A
/0/0                       memory         64KiB BIOS
/0/4                       processor      Intel(R) Core(TM) i5-3470 CPU @ 3.20GHz
/0/4/5                     memory         256KiB L1 cache
/0/4/6                     memory         1MiB L2 cache
/0/4/7                     memory         6MiB L3 cache
/0/2b                      memory         6GiB System Memory
/0/2b/0                    memory         DIMMProject-Id-Version: lshwReport-Msgid-Bugs-To: FULL NAME <EMAIL@ADDRESS>POT
/0/2b/1                    memory         2GiB DIMM DDR3 Synchronous 1333 MHz (0.8 ns)
/0/2b/2                    memory         DIMMProject-Id-Version: lshwReport-Msgid-Bugs-To: FULL NAME <EMAIL@ADDRESS>POT
/0/2b/3                    memory         4GiB DIMM DDR3 Synchronous 1333 MHz (0.8 ns)
/0/100                     bridge         Xeon E3-1200 v2/3rd Gen Core processor DRAM Controller
/0/100/1                   bridge         Xeon E3-1200 v2/3rd Gen Core processor PCI Express Root Port
/0/100/1/0                 display        GT218 [GeForce 205]
/0/100/14                  bus            7 Series/C210 Series Chipset Family USB xHCI Host Controller
/0/100/16                  communication  7 Series/C210 Series Chipset Family MEI Controller #1
/0/100/16.3                communication  7 Series/C210 Series Chipset Family KT Controller
/0/100/19       eth0       network        82579LM Gigabit Network Connection
/0/100/1a                  bus            7 Series/C210 Series Chipset Family USB Enhanced Host Controller #2
/0/100/1b                  multimedia     7 Series/C210 Series Chipset Family High Definition Audio Controller
/0/100/1d                  bus            7 Series/C210 Series Chipset Family USB Enhanced Host Controller #1
/0/100/1e                  bridge         82801 PCI Bridge
/0/100/1f                  bridge         Q75 Express Chipset LPC Controller
/0/100/1f.2                storage        7 Series/C210 Series Chipset Family 4-port SATA Controller [IDE mode]
/0/100/1f.3                bus            7 Series/C210 Series Chipset Family SMBus Controller
/0/100/1f.5                storage        7 Series/C210 Series Chipset Family 2-port SATA Controller [IDE mode]
/0/1            scsi0      storage        
/0/1/0.0.0      /dev/sda   disk           500GB ST500DM002-1BD14
/0/1/0.0.0/1    /dev/sda1  volume         100GiB Windows NTFS volume
/0/1/0.0.0/2    /dev/sda2  volume         100GiB Windows NTFS volume
/0/1/0.0.0/3    /dev/sda3  volume         265GiB Extended partition
/0/1/0.0.0/3/5  /dev/sda5  volume         259GiB Linux filesystem partition
/0/1/0.0.0/3/6  /dev/sda6  volume         6085MiB Linux swap / Solaris partition
/1                         power          To Be Filled By O.E.M.

[26874/26874] STAMP obj/build/gyp_groups.actions_depends.stamp

real	134m43.347s
user	513m5.096s
sys	18m29.424s
```