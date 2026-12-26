# ZimaBoard 2 as a virtualized router and firewall

**Proxmox VE + pfSense CE: a firewall that leaves room for the rest of the homelab.**

**English** | [Italiano](README.it.md)

[ZimaBoard 2 by ZimaSpace](https://www.zimaspace.com/products/single-board2-server) can be used as a dedicated firewall, but its hardware also makes it an interesting little virtualization host. This guide explores a different approach: run pfSense CE in a virtual machine on Proxmox VE, and reserve room for isolated infrastructure services.

The idea is simple: give the network gateway priority, while using the remaining resources for useful services rather than leaving them idle. Its x86 platform, dual 2.5 GbE ports and virtualization support make the board particularly interesting for this project (see the [official ZimaSpace specifications](https://www.zimaspace.com/products/single-board2-server)).

> **Status:** Initial guide based on a working homelab architecture and official documentation. The examples below are deliberately generic. They are not a dump of a production configuration, and this is not a claim that every step has been validated on every release of the software.

## What you end up with

```mermaid
flowchart LR
    Internet --> ONT[Modem or ONT]
    ONT --> WAN[Physical WAN port]
    WAN --> BW[Proxmox WAN bridge]
    BW --> FW[pfSense CE VM]
    FW --> BL[Proxmox LAN bridge]
    BL --> LAN[Physical LAN port]
    LAN --> SW[LAN switch / access point]
    SW --> Clients[LAN clients]
    BL --> Host[Proxmox management]
    BL --> Services[Optional isolated VMs / containers]
```

- A virtualized firewall with a dedicated WAN and LAN path.
- Routing, DHCP, DNS and policy enforcement managed by pfSense.
- A Proxmox host that can run other workloads in separate VMs or containers, without placing them on the WAN.
- A rollback path using the previous router, and a recovery plan using independent backups.

## Why virtualization?

| Approach | Strength | Trade-off |
| --- | --- | --- |
| Bare metal firewall | Fewer layers and a narrowly dedicated device | No general-purpose hypervisor on the same board |
| pfSense VM on Proxmox | Logical isolation, flexible service placement, VM-level backups | More dependencies; host maintenance interrupts routing |

I prefer the second approach for a small homelab, provided that the firewall has enough reserved resources, never shares an exposed WAN bridge with unrelated workloads, and can restart before dependent services.

Virtualization is not high availability. If the physical board or hypervisor fails, the firewall VM stops too. Recovery and fallback matter more than simply running extra services.

## 1. Before you start

- A ZimaBoard 2 with two usable Ethernet interfaces, compatible power supply, storage for Proxmox and its guests, and a second computer for administration.
- A bootable USB drive, monitor and keyboard, and local console access.
- An existing router that remains available for the cutover and rollback.
- Your own ISP requirements: DHCP or PPPoE, any required VLAN tagging, credentials, maximum transmission unit (MTU), and IPv6 settings. Obtain these directly from the ISP or your existing setup.

Download installation media from [Proxmox](https://www.proxmox.com/en/downloads) and [Netgate](https://docs.netgate.com/pfsense/en/latest/install/download-installer-image.html). Check the published requirements and verify image checksums when provided. The Proxmox installer erases the selected installation disk, so identify it with care.

Keep the existing router connected during initial setup. Configure and test the new firewall on a separate LAN subnet to avoid competing DHCP servers and duplicate gateway addresses.

## 2. Install Proxmox and separate the WAN from the LAN

For USB boot and alternative operating systems, also consult the [ZimaSpace third-party OS installation guide](https://www.zimaspace.com/docs/hardware/third-party-os-install). Follow the official Proxmox installation guide. After installation, check the Linux network interfaces with read-only commands:

```sh
ip -br link
ip -br addr
```

Identify each physical port from its actual link state; interface names can vary between devices and installations. Under **Node → System → Network**, create two Linux bridges:

| Bridge | Physical port | Attached guests | Host management |
| --- | --- | --- | --- |
| WAN | Port connected to the modem/ONT | pfSense WAN interface only | No management address |
| LAN | Port connected to the LAN switch | pfSense LAN and appropriate internal guests | LAN only |

Assign a management IP on the LAN bridge in your own LAN subnet, not on the WAN bridge. Choose a gateway that is reachable in the current test network and avoid duplicate addresses.

If an ISP requires a tagged WAN, the WAN bridge must forward the required tag correctly. Apply VLAN tagging in one intended layer, not twice. Learn more in [Netgate's Proxmox networking guide](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html).

**Important:** use a local console to apply changes that could disrupt management access. Keep a copy of the previous network configuration and verify the cable assignments before moving the live connection.

## 3. Create and install the pfSense VM

1. Upload the appropriate AMD64 installation ISO to Proxmox ISO storage.
2. Create a VM with adequate CPU, dedicated RAM and virtual disk space for the selected pfSense release and workload. Use the supported firmware, virtual storage and network choices in the official [Netgate Proxmox recipe](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html).
3. Attach two VirtIO virtual network adapters: one to the WAN bridge, the other to the LAN bridge. Record which adapter belongs to each side.
4. Boot the VM from the ISO. The [Netgate Installer](https://docs.netgate.com/pfsense/en/latest/install/netinstaller.html) needs working Internet access. Test it using a temporary DHCP uplink through the existing router, while the VM's LAN is isolated.
5. Select pfSense CE and its virtual disk. Complete installation, detach the ISO, set the virtual disk as the first boot device and reboot. You should now see the pfSense console rather than the installer.
6. Identify and assign WAN and LAN correctly. Do not copy interface names from somebody else's environment.

## 4. Configure the firewall

From a client on the new LAN, open the pfSense web interface. Set a strong administrative password, time zone and DNS configuration. Configure the LAN address and DHCP range using your own addressing plan; exclude the firewall and host management addresses from the DHCP pool.

Check **System → Advanced → Networking** and follow Netgate's current recommendations for [VirtIO offloading](https://docs.netgate.com/pfsense/en/latest/virtualization/virtio.html), including hardware checksum offloading. Do not apply speculative tuning.

Start with restrictive WAN rules and the LAN policies needed for your network. Do not expose the pfSense or Proxmox administration interfaces to the Internet.

### DHCP or PPPoE?

Choose the method required by your provider. If the service uses DHCP, a PPPoE configuration is unnecessary. If it requires PPPoE over a VLAN, create the required tagged interface on the WAN path, assign it to WAN, and configure PPPoE with the provider's credentials. Use the provider's documented MTU and VLAN ID. These values are not universal.

For initial tests behind an existing router, a private WAN address may be expected. Review any private-network blocking options for that temporary setup, then restore the appropriate production policy at cutover. See [Netgate's interface configuration documentation](https://docs.netgate.com/pfsense/en/latest/config/interface-configuration.html).

## 5. Cut over and validate

Plan a maintenance window, since changing the gateway interrupts Internet connectivity. Save both firewall and hypervisor configurations privately before changing cables.

1. Disconnect the previous router from the modem/ONT.
2. Connect the modem/ONT to the ZimaBoard WAN port and the LAN port to the switch.
3. Verify that pfSense establishes the WAN connection, and that LAN clients receive the intended DHCP parameters and can resolve DNS and reach HTTPS websites.
4. Verify that Proxmox and pfSense are reachable from the intended LAN only.
5. Configure the firewall VM to start automatically before dependent services. After a controlled reboot, verify the whole network returns.

If cutover fails, stop and reconnect the previous router using the documented original cabling. Do not repeatedly make changes remotely without a local recovery route.

### Acceptance checklist

- [ ] Correct physical WAN/LAN link and negotiated speed.
- [ ] WAN address, route and gateway available.
- [ ] LAN DHCP, DNS resolution and HTTPS connectivity work.
- [ ] Admin interfaces restricted to the intended management network.
- [ ] Any IPv6 or wireless dependencies tested separately.
- [ ] Firewall VM autostarts and network returns after a controlled reboot.
- [ ] Backups and rollback procedure verified independently.

Use `ethtool <physical-interface>` on Proxmox to inspect the negotiated physical speed if available. A virtual adapter's nominal speed is not an Internet throughput measurement. Measure actual performance separately from a wired LAN client.

## 6. Keep the rest of the homelab in its place

Only after routing is stable, add optional internal services in separate VMs or containers. Examples include a DNS filtering service, an internal reverse proxy, monitoring or a sandbox for experiments. These are possible workloads, not requirements or a list of deployed services.

- Allocate sufficient resources to the firewall first, limit competing workloads and avoid disk exhaustion.
- Start the firewall before services that depend on the network; keep essential routing independent of the experimental services.
- Avoid circular dependencies, such as a DNS service that cannot start without the firewall and a firewall that cannot operate until that DNS service starts.
- Keep other guests off the direct WAN bridge. Public-facing services require their own intentional network policy and isolation.

## 7. Backup and disaster recovery

Export pfSense configuration through **Diagnostics → Backup & Restore** and protect the file, since it can include sensitive network information and secrets. Keep a separate backup of the VM and the Proxmox network/storage configuration. Store copies outside the device, with credentials accessible through a protected recovery process.

Test recovery in an isolated environment before claiming you can rebuild the system. Keep the old router available as a fallback. A successful scheduled backup alone does not demonstrate a successful restore.

## Troubleshooting

| Symptom | First things to check |
| --- | --- |
| VM loops back into its installer | Attached ISO and boot order; after installation, detach the ISO |
| Installer cannot download packages | Temporary uplink, DHCP, gateway, DNS and Internet reachability |
| WAN stays offline | Physical port mapping, provider-specific VLAN/PPPoE parameters, firewall logs |
| Clients get the wrong gateway | Duplicate DHCP servers or incorrect LAN addressing |
| Network works until the host reboots | VM autostart, boot order, dependencies and management connectivity |
| Firewall slows under load | Physical path, measured throughput, guest resources and competing workloads |

## Next steps for the guide

This is a first public edition. Further improvements can add original, fully redacted photographs of the hardware, generic setup screenshots, and a reproducible test checklist for specific software releases.

To protect the network, this repository intentionally excludes private topology details, hostnames, real addresses, identifiers, access credentials, exported configuration files and logs. All documentation here is generic, and its Git history is independent of any private project.

## References and inspiration

- [ZimaSpace: ZimaBoard 2](https://www.zimaspace.com/products/single-board2-server) and [hardware documentation](https://www.zimaspace.com/docs/hardware/).
- [ZimaSpace: installing Proxmox and configuring a cluster on ZimaBoard](https://shop.zimaspace.com/blogs/zima-campaign-hub/configuring-a-cluster-in-proxmox-with-zimaboard), for exploring the platform beyond a single node.
- [Netgate: Virtualizing with Proxmox VE](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html)
- [Netgate: Installation walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html)
- [Netgate: VirtIO](https://docs.netgate.com/pfsense/en/latest/virtualization/virtio.html)
- [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Okami111's ZimaBoard 2 OPNsense firewall repository](https://github.com/Okami111/zimaboard2-opnsense-firewall), which inspired the guide format. Its approach uses OPNsense directly on the hardware; this guide instead focuses on pfSense under Proxmox. The wording and architecture diagram here are original.

## ZimaSpace and the community

An independent community project, not an official or sponsored guide. For hardware information, ideas and other projects: [ZimaSpace](https://www.zimaspace.com/) · [IceWhale Community Forum](https://community.zimaspace.com/) · [IceWhale on GitHub](https://github.com/IceWhaleTech).

[Discord](https://discord.gg/f9nzbmpMtU) · [Instagram](https://www.instagram.com/zima_space) · [X / @ZimaSpace](https://x.com/ZimaSpace) · [Facebook](https://www.facebook.com/zimaboard) · [YouTube](https://www.youtube.com/@ZimaSpace)
