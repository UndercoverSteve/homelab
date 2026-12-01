# Homelab

A hands-on lab for building sysadmin and networking skills: virtualization, storage, routing and switching, and Windows Server administration.

<img src="images/rack-2026-11-30.jpg" alt="Homelab rack, November 2026" width="450">

## Hardware

| Device | Role | Notes |
|---|---|---|
| GL.iNet Flint 2 (GL-MT6000) | Main router | OpenWrt-based; routes between home network and lab |
| Cisco Catalyst 3650-24 (`LabSwitchA`) | Lab switch | VLAN 10 for lab hosts |
| 3x mini-PCs (`pve1`–`pve3`) | Proxmox VE cluster | 8 GB RAM each |
| TrueNAS SCALE server (`nas1`) | Storage | Boots from internal SSD; `vmpool` (1 TB SSD) and `bulkpool` (3-disk RAIDZ1) |

## Network at a glance

```
Internet
   |
Flint 2 (192.168.8.1 home / 192.168.10.1 lab)
   |  home Wi-Fi + LAN: 192.168.8.0/24
   |
   +-- LAN2 (routed lab port)
          |
     LabSwitchA Gi1/0/1 (access, VLAN 10)
          |
     VLAN 10 - 192.168.10.0/24: nas1, pve1-3, switch management
```

## Status

X = Finished
O = Work in progress

- [x] Proxmox cluster with shared NFS storage from nas1
- [x] Lab subnet routed by the Flint 2, reachable from the home network
- [x] Catalyst switch managed in-band over SSH
- [O] DC01: Windows Server 2025, AD DS forest `lab.lan`
- [ ] Group Policy and file server
- [ ] Proxmox backup jobs to `bulkpool`
- [ ] Jellyfin media server

## Skills practiced

Proxmox VE clustering, ZFS and NFS storage, Cisco IOS-XE (VLANs, SVIs, VTP, SSH), OpenWrt routing and firewall zones, IP addressing and subnetting, layered network troubleshooting.
