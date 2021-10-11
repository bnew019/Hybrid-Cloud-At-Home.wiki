Welcome to the Hybrid-Cloud-At-Home wiki! - This will create a dump of all steps taken in this project.


# Windows Server 2022:

Download from here:
https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022

Transfer to VMware data store and use to create a new VM
Resources:
1 VCPU
4GB RAM
32GB HDD

Install:
Windows Server 2022 Standard Evaluation (Desktop Experience) x64 8/7/2021


# Raspberry Pi:

Download Raspbian using the Windows installer for SD card:
https://www.raspberrypi.org/%20downloads/

Before first boot, add a file named "ssh" to the /boot/ partition to enable SSH connections on first start.



# VMware:

VMware ESXi 6.5 running on HP N54L as hypervisor on which to install Windows Server 2022


# Networking:

## Home network:
Default Gateway = 192.168.0.1

VMware management = 192.168.0.11

Windows Server = 192.168.0.12

Raspberry Pi = 192.168.0.13


