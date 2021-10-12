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

Generate the installation script from the Azure portal
The script to automate the download and installation, and to establish the connection with Azure Arc, is available from the Azure portal. To complete the process, perform the following steps:

From your browser, go to the Azure portal.

On the Servers - Azure Arc page, select Add at the upper left.

On the Select a method page, select the Add servers using interactive script tile, and then select Generate script.

On the Generate script page, select the subscription and resource group where you want the machine to be managed within Azure. Select an Azure location where the machine metadata will be stored. This location can be the same or different, as the resource group's location.

On the Prerequisites page, review the information and then select Next: Resource details.

On the Resource details page, provide the following:

In the Resource group drop-down list, select the resource group the machine will be managed from.
In the Region drop-down list, select the Azure region to store the servers metadata.
In the Operating system drop-down list, select the operating system that the script is configured to run on.
If the machine is communicating through a proxy server to connect to the internet, specify the proxy server IP address or the name and port number that the machine will use to communicate with the proxy server. Enter the value in the format http://<proxyURL>:<proxyport>.
Select Next: Tags.
On the Tags page, review the default Physical location tags suggested and enter a value, or specify one or more Custom tags to support your standards.

Select Next: Download and run script.

On the Download and run script page, review the summary information, and then select Download. If you still need to make changes, select Previous.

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
