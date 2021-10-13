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
Update Timezone
```

Install Azure CLI:
https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli

# Raspberry Pi:

*** Turns out that Raspberry Pi is not supported by Azure Monitor and fails on the Linux install scripts. Take two is with Ubuntu on the Raspberry Pi


# Ubuntu:

Run first boot installs:
`ssh -l ubuntu 192.1268.0.13`
default password = ubuntu

Update IP address if required:

If your Ubuntu cloud instance is provisioned with cloud-init, you’ll need to disable it. To do so create the following file:

`sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`

Copy and paste in the line below

`network: {config: disabled}`

Update the IP address:

`sudo nano /etc/netplan/50-cloud-init.yaml`

Copy and paste in:

```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens3:
      dhcp4: no
      addresses:
        - 192.168.0.13/16
      gateway4: 192.168.0.1
      nameservers:
          addresses: [8.8.8.8, 1.1.1.1]
```

Reload the IP config:

`sudo netplan apply`




At the bottom, add the following lines, replacing the emboldened names with your own network details:

```
interface wlan0
static ip_address=192.168.0.13/24
static routers=192.168.0.1
static domain_name_servers=192.168.0.1
```





## Set up the Azure Monitor Agent:
Download the installation package:

`wget https://aka.ms/azcmagent -O ~/Install_linux_azcmagent.sh`


Install the connected machine agent:

`bash ~/Install_linux_azcmagent.sh`





wget --content-disposition https://aka.ms/dependencyagentlinux -O InstallDependencyAgent-Linux64.bin
sudo sh InstallDependencyAgent-Linux64.bin -s

Create Log Analytics Workspace in the same Resource Group


Monitoring > INsights > Enable
Set it to the new Log Analytics Workspace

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
Ubuntu Server = 192.168.0.13
```
