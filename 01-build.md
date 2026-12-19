# 01: Building the Lab

This document covers how I built the virtual environment for the lab, from the virtual network to a working Windows Server install. Later sections (static IP, domain controller promotion, and joining the client) will be added as I complete them.

## Environment

| Component | Details |
| --- | --- |
| Host | My Windows PC running VirtualBox [VERSION] |
| Virtual network | VirtualBox NAT Network `corp-net`, 10.0.2.0/24 |
| DC01 | Windows Server 2025 Standard Evaluation (Desktop Experience), 4 GB RAM, 2 vCPUs, 60 GB dynamic disk, EFI enabled |
| WS01 | Windows 11 Enterprise Evaluation (to be added) |

## Part 1: Virtual network

I created a NAT Network instead of using the default NAT adapter. The default NAT setting gives every VM its own isolated network, which would prevent the client from ever reaching the domain controller. A NAT Network puts all of the lab VMs on one shared subnet while still giving them internet access through the host.

Settings used:

- Name: `corp-net`
- IPv4 prefix: `10.0.2.0/24`
- DHCP: enabled for now, since the client will use it. The server will be given a static address in the next part.

![NAT Network configuration](../screenshots/Session2/s2-nat-network.png)

## Part 2: Creating the DC01 virtual machine

I created the VM with the Server 2025 evaluation ISO and chose to skip VirtualBox's unattended installation. Unattended setup selects the edition automatically and can install Server Core, which has no desktop interface, so I preferred to run the installer manually and choose the edition myself.

I enabled EFI because modern Windows installs expect UEFI firmware, and I attached the network adapter to `corp-net` so the server would share a subnet with the future client.

![DC01 network settings](../screenshots/Session2/s2-DC01-network-settings.png)

## Part 3: Installing Windows Server 2025

During setup I chose **Windows Server 2025 Standard Evaluation (Desktop Experience)**. The evaluation license is free for 180 days, which is far longer than this project needs. I used a custom install onto the empty virtual disk and then set a password for the local Administrator account.

![Edition selection](../screenshots/Session2/s2-edition-selection.png)
![Server Manager after first login](../screenshots/Session2/s2-initial-server-state.png)

After the first login I installed VirtualBox Guest Additions, which enables automatic screen resizing and a shared clipboard between the host and the VM. I then shut the server down and took a snapshot named `Fresh install`, so that I can return to a clean server if a later step goes wrong.

## What I learned

- Why a NAT Network is required for VMs that need to communicate with each other, as opposed to plain NAT.
- The difference between Server Core and Desktop Experience, and why the edition choice matters during setup.

## Next

Part 4 will rename the server to DC01, assign it the static IP 10.0.2.10, install Active Directory Domain Services, and promote it to the domain controller for a new forest named `corp.local`.
