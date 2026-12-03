# Proxmox HomeLab

## Overview

After building and completing my NAS project, there was still more that I wanted to learn and explore. My goal all along was eventually to build my Cybersecurity Homelab, which I can now say is started! Since I am currently studying for certifications such as Security+ and CCNA, I wanted somewhere where I could practice the skills and material I was learning throughout these courses. I decided it was time to finally build my homelab where I would be constantly expanding and building on this project. For my lab, I chose to run Proxmox as the OS for my specific wants and needs. I was also exploring the idea of virtualizing my NAS, which is another reason I chose Proxmox to run my lab on.

### Goals for my Lab

My first goal for my Homelab is going to be practicing and learning Proxmox, as it is different than a NAS OS. Once I have a more concrete understanding of Proxmox, I will learn spinning up VM's and LXC's, as well as cloning them for quicker deployment in the future. One thing that is also very important to learn for labbing is snapshots / backups / restores in the event that I break a VM. After having a concrete understanding of VM's and Linux Containers, my first goal will be establishing a secure ACL, possibily utilizing Active Directory. My next goal will be to setup and secure a firewall, so that I can safely practice and experiment in my Homelab environment.

### Skills Practiced

- Practiced understanding of physical networking.
- Configuring network interfaces with static IP's to ensure reachability.

### Skills being Learned

- Virtualization
- Linux Containers
- Firewall Setup
- Interface & Rule Management
- Isolation and Defense in Depth

---

 ## Current Hardware

 - Operating System: Proxmox
 - Processor: AMD Ryzen 5 5500
 - Motherboard: Gigabyte B550M DS3H AC R2
 - Graphics Card: Zotac Mini GTX 1060
 - Installed RAM: 16GB Total (2x 8GB G.SKILL DDR4 3200)
 - Storage:
     - 1x Inland TN320 512GB NVMe SSD
 - Network: Ethernet

## Technologies Used


| Category   | Technology                      |
| ---------- | ------------------------------- |
| OS         | Proxmox                         |
| Storage    | ZFS / LVM                       |
| Networking | VLANs, Switches / Nodes         |
| Security   | ACL, IPS / IDS, Firewalls       |
| Services   | Pihole, Proxies, VM's / LXC's   |
| Monitoring | Logs, Wireshark                 |

---

## Current VM's and Services Running

 - PiHole
 - Caddy Proxy Manager
 - Home Assistant
 - Attack Boxes and Exploitable Targets
 - Isolated Sandboxes
 - Jellyfin
 - <a href="https://github.com/Nikolas-Guidone/OPNsense">OPNsense</a>

## Stages of my Homelab

<a href="Insert-link">Stage 1</a> - Physical build and OS install 

Stage 2 - Building first VM's / LXC's 

--

## Future Projects / Labs

- Active Directory Lab
- SIEM server
