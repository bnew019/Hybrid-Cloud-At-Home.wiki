Welcome to the Hybrid-Cloud-At-Home wiki! - This will create a dump of all steps taken in this project.


# Windows Server 2022:

## Download from here:
https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022

## Create as a VM:
Transfer to VMware data store and use as a cdrom to create a new VM on boot
Resources:
```
1 VCPU
4GB RAM
32GB HDD
```

## Install:
```
Windows Server 2022 Standard Evaluation (Desktop Experience) x64 8/7/2021
Set up Administrator password
Make accessible to other computers on the network
Enable remote desktop
Configure IPv4 properties for the IP address 192.168.0.12
Connect on RDP from Windows desktop to 192.168.0.12 using Administrator account
Download all Windows updates
```

Install Azure CLI:
https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli

# Raspberry Pi:

Download Raspbian using the Windows installer for SD card:
https://www.raspberrypi.org/%20downloads/

Before first boot, add a file named "ssh" to the /boot/ partition to enable SSH connections on first start.

Run first boot installs:
`ssh -l pi 192.1268.0.13`
default password = raspberry

Update IP address if required:
`sudo nano /etc/dhcpcd.conf`

At the bottom, add the following lines, replacing the emboldened names with your own network details:

```
interface wlan0
static ip_address=192.168.0.13/24
static routers=192.168.0.1
static domain_name_servers=192.168.0.1
```

`sudo raspi-config`

Update Locale settings etc

Enable VNC Viewer interface

Enable SSH interface if its not already





   curl https://packages.microsoft.com/config/debian/stretch/multiarch/prod.list > ./microsoft-prod.list
   sudo cp ./microsoft-prod.list /etc/apt/sources.list.d/
   curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
   sudo cp ./microsoft.gpg /etc/apt/trusted.gpg.d/

## Set up the Azure Monitor Agent:
Download the installation package:

`wget https://aka.ms/azcmagent -O ~/Install_linux_azcmagent.sh`


Install the connected machine agent:

`bash ~/Install_linux_azcmagent.sh`



# Azure

Closest Region to me that supports Azure Arc is Australia East, lets set up the Resource Group there

Create new Resource Group:
Name = AzureArc
Location = Australia East


Create the Arc-Server
https://docs.microsoft.com/en-us/azure/azure-arc/servers/onboard-portal
** This didn't work so used the below method:

Install Windows Admin Centre (WAC) into local computer

Connect to Windows server using IP address and user name password

Log into Azure account

In Azure Hybrid Centre create a new Azure Arc connection connected to the Resource Group created in Azure: AzureArc







# VMware:

VMware ESXi 6.5 running on HP N54L as hypervisor on which to install Windows Server 2022


# Networking:

## Home network:

```
Subnet = 255.255.0.0
Default Gateway = 192.168.0.1
VMware management = 192.168.0.11
Windows Server = 192.168.0.12
Raspberry Pi = 192.168.0.13
```
