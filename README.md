<a name="languages"></a>

# ZimaBoard 2 · Proxmox VE · pfSense CE

**A virtualized firewall with room for your homelab.**  
**Un firewall virtualizzato che lascia spazio al resto dell'homelab.**

[🇬🇧 Read in English](#english) · [🇮🇹 Leggi in italiano](#italiano)

| Hardware | Hypervisor | Firewall |
| :---: | :---: | :---: |
| [ZimaBoard 2](https://www.zimaspace.com/products/single-board2-server) | [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment/overview) | [pfSense CE](https://www.pfsense.org/) |

Independent community guide / Guida indipendente della community.

---

<a name="english"></a>

## 🇬🇧 English

[Italiano](#italiano) · [Back to languages](#languages)

**Contents**

[Architecture](#en-architecture) · [Why virtualization](#en-why) · [Requirements](#en-requirements) · [eMMC installation](#en-emmc) · [Proxmox and networking](#en-proxmox) · [pfSense VM](#en-vm)

[Firewall](#en-firewall) · [Cutover and validation](#en-validation) · [Services](#en-services) · [Backup and recovery](#en-backup) · [Troubleshooting](#en-troubleshooting)

[Roadmap](#en-roadmap) · [References](#en-references) · [Community](#en-community)

[ZimaBoard 2 by ZimaSpace](https://www.zimaspace.com/products/single-board2-server) can be used as a dedicated firewall, but its hardware also makes it an interesting little virtualization host. This guide explores a different approach: run pfSense CE in a virtual machine on Proxmox VE, and reserve room for isolated infrastructure services.

The idea is simple: give the network gateway priority, while using the remaining resources for useful services rather than leaving them idle. Its x86 platform, dual 2.5 GbE ports and virtualization support make the board particularly interesting for this project (see the [official ZimaSpace specifications](https://www.zimaspace.com/products/single-board2-server)).

> [!NOTE]
> **Status:** Initial guide based on a working homelab architecture and official documentation. The examples below are deliberately generic. They are not a dump of a production configuration, and this is not a claim that every step has been validated on every release of the software.

<a name="en-architecture"></a>

### What you end up with

```mermaid
flowchart TD
    Internet --> ONT["Modem / ONT"]
    ONT --> WAN
    subgraph ZB["ZimaBoard 2 · Proxmox VE"]
        WAN["WAN port"] --> BW["WAN bridge"]
        BW --> FW["pfSense CE VM"]
        FW --> BL["LAN bridge"]
        BL --> LAN["LAN port"]
        BL --> Host["Proxmox management"]
        BL --> Services["Optional VMs / containers"]
    end
    LAN --> SW["Switch / access point"]
    SW --> Clients["LAN clients"]
```

- A virtualized firewall with a dedicated WAN and LAN path.
- Routing, DHCP, DNS and policy enforcement managed by pfSense.
- A Proxmox host that can run other workloads in separate VMs or containers, without placing them on the WAN.
- A rollback path using the previous router, and a recovery plan using independent backups.

<a name="en-why"></a>

### Why virtualization?

| Approach | Strength | Trade-off |
| --- | --- | --- |
| Bare metal firewall | Fewer layers and a narrowly dedicated device | No general-purpose hypervisor on the same board |
| pfSense VM on Proxmox | Logical isolation, flexible service placement, VM-level backups | More dependencies; host maintenance interrupts routing |

I prefer the second approach for a small homelab, provided that the firewall has enough reserved resources, never shares an exposed WAN bridge with unrelated workloads, and can restart before dependent services.

Virtualization is not high availability. If the physical board or hypervisor fails, the firewall VM stops too. Recovery and fallback matter more than simply running extra services.

<a name="en-requirements"></a>

### 1. Before you start

- A ZimaBoard 2 with two usable Ethernet interfaces, compatible power supply, storage for Proxmox and its guests, and a second computer for administration.
- A bootable USB drive, monitor and keyboard, and local console access.
- An existing router that remains available for the cutover and rollback.
- Your own ISP requirements: DHCP or PPPoE, any required VLAN tagging, credentials, maximum transmission unit (MTU), and IPv6 settings. Obtain these directly from the ISP or your existing setup.

Download installation media from [Proxmox](https://www.proxmox.com/en/downloads) and [Netgate](https://docs.netgate.com/pfsense/en/latest/install/download-installer-image.html). Check the published requirements and verify image checksums when provided. 

> [!CAUTION]
> The Proxmox installer erases the selected installation disk, so identify it with care.

Keep the existing router connected during initial setup. Configure and test the new firewall on a separate LAN subnet to avoid competing DHCP servers and duplicate gateway addresses.

<a name="en-emmc"></a>

#### Installation note: Proxmox and onboard eMMC

During the original setup, the Proxmox ISO installer detected the onboard eMMC but aborted with:

```text
unable to get device for partition 1 on device /dev/mmcblk0
```

Retrying with a different installer ISO and resetting the partition table did not resolve this symptom. The installation was ultimately completed. The useful clue is how Linux names eMMC partitions: for example, partition 1 of `/dev/mmcblk0` is `/dev/mmcblk0p1`, not `/dev/mmcblk01`.

> [!WARNING]
> For a new, always-on Proxmox installation, prefer a supported SATA SSD with suitable write endurance. The [Proxmox support forum](https://forum.proxmox.com/threads/unable-to-get-device-for-partition-1-on-device-dev-mmcblk0.42348/) documents the lack of standard installer support for eMMC and concerns about flash wear. The following is an unofficial, release-dependent workaround, not a recommended production configuration.

<details>
<summary><strong>Historical workaround and diagnosis (eMMC)</strong></summary>

1. Boot the installation USB in debug mode, then advance to the installer shell where the installation scripts are accessible.
2. Identify the target block device and distinguish it from the bootable USB and eMMC hardware boot areas. Use a read-only check:

   ```sh
   lsblk -o NAME,SIZE,RO,TYPE,MOUNTPOINTS
   ```

3. Consult [iBug's Install Proxmox VE on eMMC](https://ibug.io/blog/2022/03/install-proxmox-ve-emmc/) (2022, updated in 2024). It describes a targeted change to the installer's partition-device naming logic so that MMC devices use the `p` separator before the partition number. The documented file differs by release: `/usr/share/perl5/Proxmox/Sys/Block.pm` for VE 8 and `/usr/bin/proxinstall` for VE 7. Check the actual installer code before attempting any edit; no universal patch is claimed for later releases.
4. Only in a fresh installation environment, and only after backing up any existing data, follow the version-appropriate instructions if the code matches. Resume the installer and select the intended user-data disk, never an eMMC boot area or the installation USB.
5. After installation, remove the USB, confirm that the machine boots from the intended storage and verify the host and network before running pfSense.

The source is credited to iBug; this note does not claim that the exact patch was recorded in the original setup or tested on current Proxmox releases. Do not edit an already running host, repeatedly erase partition tables, or apply the workaround blindly. A supported SSD is the preferred fallback. Installing Proxmox on a matching Debian release is also documented in the [Proxmox administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html) for advanced users, but does not eliminate the endurance concerns of eMMC.

</details>

<a name="en-proxmox"></a>

### 2. Install Proxmox and separate the WAN from the LAN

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

> [!IMPORTANT]
> Use a local console to apply changes that could disrupt management access. Keep a copy of the previous network configuration and verify the cable assignments before moving the live connection.

<a name="en-vm"></a>

### 3. Create and install the pfSense VM

1. Upload the appropriate AMD64 installation ISO to Proxmox ISO storage.
2. Create a VM with adequate CPU, dedicated RAM and virtual disk space for the selected pfSense release and workload. Use the supported firmware, virtual storage and network choices in the official [Netgate Proxmox recipe](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html).
3. Attach two VirtIO virtual network adapters: one to the WAN bridge, the other to the LAN bridge. Record which adapter belongs to each side.
4. Boot the VM from the ISO. The [Netgate Installer](https://docs.netgate.com/pfsense/en/latest/install/netinstaller.html) needs working Internet access. Test it using a temporary DHCP uplink through the existing router, while the VM's LAN is isolated.
5. Select pfSense CE and its virtual disk. Complete installation, detach the ISO, set the virtual disk as the first boot device and reboot. You should now see the pfSense console rather than the installer.
6. Identify and assign WAN and LAN correctly. Do not copy interface names from somebody else's environment.

<a name="en-firewall"></a>

### 4. Configure the firewall

From a client on the new LAN, open the pfSense web interface. Set a strong administrative password, time zone and DNS configuration. Configure the LAN address and DHCP range using your own addressing plan; exclude the firewall and host management addresses from the DHCP pool.

Check **System → Advanced → Networking** and follow Netgate's current recommendations for [VirtIO offloading](https://docs.netgate.com/pfsense/en/latest/virtualization/virtio.html), including hardware checksum offloading. Do not apply speculative tuning.

Start with restrictive WAN rules and the LAN policies needed for your network. Do not expose the pfSense or Proxmox administration interfaces to the Internet.

<details>
<summary><strong>Advanced setup: DHCP, PPPoE and VLANs</strong></summary>

Choose the method required by your provider. If the service uses DHCP, a PPPoE configuration is unnecessary. If it requires PPPoE over a VLAN, create the required tagged interface on the WAN path, assign it to WAN, and configure PPPoE with the provider's credentials. Use the provider's documented MTU and VLAN ID. These values are not universal.

For initial tests behind an existing router, a private WAN address may be expected. Review any private-network blocking options for that temporary setup, then restore the appropriate production policy at cutover. See [Netgate's interface configuration documentation](https://docs.netgate.com/pfsense/en/latest/config/interface-configuration.html).

</details>

<a name="en-validation"></a>

### 5. Cut over and validate

Plan a maintenance window, since changing the gateway interrupts Internet connectivity. Save both firewall and hypervisor configurations privately before changing cables.

1. Disconnect the previous router from the modem/ONT.
2. Connect the modem/ONT to the ZimaBoard WAN port and the LAN port to the switch.
3. Verify that pfSense establishes the WAN connection, and that LAN clients receive the intended DHCP parameters and can resolve DNS and reach HTTPS websites.
4. Verify that Proxmox and pfSense are reachable from the intended LAN only.
5. Configure the firewall VM to start automatically before dependent services. After a controlled reboot, verify the whole network returns.

If cutover fails, stop and reconnect the previous router using the documented original cabling. Do not repeatedly make changes remotely without a local recovery route.

#### Acceptance checklist

- [ ] Correct physical WAN/LAN link and negotiated speed.
- [ ] WAN address, route and gateway available.
- [ ] LAN DHCP, DNS resolution and HTTPS connectivity work.
- [ ] Admin interfaces restricted to the intended management network.
- [ ] Any IPv6 or wireless dependencies tested separately.
- [ ] Firewall VM autostarts and network returns after a controlled reboot.
- [ ] Backups and rollback procedure verified independently.

Use `ethtool <physical-interface>` on Proxmox to inspect the negotiated physical speed if available. A virtual adapter's nominal speed is not an Internet throughput measurement. Measure actual performance separately from a wired LAN client.

<a name="en-services"></a>

### 6. Keep the rest of the homelab in its place

Only after routing is stable, add optional internal services in separate VMs or containers. Examples include a DNS filtering service, an internal reverse proxy, monitoring or a sandbox for experiments. These are possible workloads, not requirements or a list of deployed services.

- Allocate sufficient resources to the firewall first, limit competing workloads and avoid disk exhaustion.
- Start the firewall before services that depend on the network; keep essential routing independent of the experimental services.
- Avoid circular dependencies, such as a DNS service that cannot start without the firewall and a firewall that cannot operate until that DNS service starts.
- Keep other guests off the direct WAN bridge. Public-facing services require their own intentional network policy and isolation.

<a name="en-backup"></a>

### 7. Backup and disaster recovery

Export pfSense configuration through **Diagnostics → Backup & Restore** and protect the file, since it can include sensitive network information and secrets. Keep a separate backup of the VM and the Proxmox network/storage configuration. Store copies outside the device, with credentials accessible through a protected recovery process.

Test recovery in an isolated environment before claiming you can rebuild the system. Keep the old router available as a fallback. A successful scheduled backup alone does not demonstrate a successful restore.

<a name="en-troubleshooting"></a>

### Troubleshooting

<details>
<summary><strong>Open the troubleshooting table</strong></summary>

| Symptom | First things to check |
| --- | --- |
| ISO installation fails on eMMC | [Check the installation note](#en-emmc); prefer a supported SSD |
| VM loops back into its installer | Attached ISO and boot order; after installation, detach the ISO |
| Installer cannot download packages | Temporary uplink, DHCP, gateway, DNS and Internet reachability |
| WAN stays offline | Physical port mapping, provider-specific VLAN/PPPoE parameters, firewall logs |
| Clients get the wrong gateway | Duplicate DHCP servers or incorrect LAN addressing |
| Network works until the host reboots | VM autostart, boot order, dependencies and management connectivity |
| Firewall slows under load | Physical path, measured throughput, guest resources and competing workloads |

</details>

<a name="en-roadmap"></a>

### Next steps for the guide

This is a first public edition. Further improvements can add original, fully redacted photographs of the hardware, generic setup screenshots, and a reproducible test checklist for specific software releases.

To protect the network, this repository intentionally excludes private topology details, hostnames, real addresses, identifiers, access credentials, exported configuration files and logs. All documentation here is generic, and its Git history is independent of any private project.

<a name="en-references"></a>

### References and inspiration

- [ZimaSpace: ZimaBoard 2](https://www.zimaspace.com/products/single-board2-server) and [hardware documentation](https://www.zimaspace.com/docs/hardware/).
- [ZimaSpace: installing Proxmox and configuring a cluster on ZimaBoard](https://shop.zimaspace.com/blogs/zima-campaign-hub/configuring-a-cluster-in-proxmox-with-zimaboard), for exploring the platform beyond a single node.
- [Netgate: Virtualizing with Proxmox VE](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html)
- [Netgate: Installation walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html)
- [Netgate: VirtIO](https://docs.netgate.com/pfsense/en/latest/virtualization/virtio.html)
- [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Okami111's ZimaBoard 2 OPNsense firewall repository](https://github.com/Okami111/zimaboard2-opnsense-firewall), which inspired the guide format. Its approach uses OPNsense directly on the hardware; this guide instead focuses on pfSense under Proxmox. The wording and architecture diagram here are original.

<a name="en-community"></a>

### ZimaSpace and the community

An independent community project, not an official or sponsored guide. For hardware information, ideas and other projects: [ZimaSpace](https://www.zimaspace.com/) · [IceWhale Community Forum](https://community.zimaspace.com/) · [IceWhale on GitHub](https://github.com/IceWhaleTech).

[Discord](https://discord.gg/f9nzbmpMtU) · [Instagram](https://www.instagram.com/zima_space) · [X / @ZimaSpace](https://x.com/ZimaSpace) · [Facebook](https://www.facebook.com/zimaboard) · [YouTube](https://www.youtube.com/@ZimaSpace)

[Italiano](#italiano) · [Back to languages](#languages)


---

<a name="italiano"></a>

## 🇮🇹 Italiano

[English](#english) · [Torna alle lingue](#languages)

**Indice**

[Architettura](#it-architecture) · [Perché virtualizzare](#it-why) · [Prerequisiti](#it-requirements) · [Installazione su eMMC](#it-emmc) · [Proxmox e rete](#it-proxmox) · [VM pfSense](#it-vm)

[Firewall](#it-firewall) · [Migrazione e collaudo](#it-validation) · [Servizi](#it-services) · [Backup e ripristino](#it-backup) · [Risoluzione dei problemi](#it-troubleshooting)

[Sviluppi futuri](#it-roadmap) · [Riferimenti](#it-references) · [Community](#it-community)

[ZimaBoard 2 di ZimaSpace](https://www.zimaspace.com/it/products/single-board2-server) può essere utilizzato come firewall dedicato, ma le sue caratteristiche hardware lo rendono anche un interessante host di virtualizzazione compatto. Questa guida esplora un approccio diverso: eseguire pfSense CE in una macchina virtuale su Proxmox VE, lasciando risorse disponibili per altri servizi infrastrutturali isolati.

L'idea è semplice: dare priorità al gateway di rete e utilizzare le risorse rimanenti per servizi utili. La piattaforma x86, le due porte Ethernet da 2,5 GbE e il supporto alla virtualizzazione rendono questa scheda particolarmente interessante per il progetto (si vedano le [specifiche ufficiali ZimaSpace](https://www.zimaspace.com/it/products/single-board2-server)).

> [!NOTE]
> **Stato:** prima edizione della guida, basata su un'architettura homelab funzionante e sulla documentazione ufficiale. Gli esempi sono volutamente generici: non costituiscono un'esportazione della configurazione reale, né attestano che tutti i passaggi siano stati collaudati con ogni versione del software.

<a name="it-architecture"></a>

### Il risultato

```mermaid
flowchart TD
    Internet --> ONT["Modem / ONT"]
    ONT --> WAN
    subgraph ZB["ZimaBoard 2 · Proxmox VE"]
        WAN["Porta WAN"] --> BW["Bridge WAN"]
        BW --> FW["VM pfSense CE"]
        FW --> BL["Bridge LAN"]
        BL --> LAN["Porta LAN"]
        BL --> Host["Gestione Proxmox"]
        BL --> Services["VM / container opzionali"]
    end
    LAN --> SW["Switch / access point"]
    SW --> Clients["Client LAN"]
```

- Un firewall virtualizzato con percorsi WAN e LAN dedicati.
- Routing, DHCP, DNS e applicazione delle regole di rete gestiti da pfSense.
- Un host Proxmox capace di ospitare altri carichi di lavoro in VM o container separati, senza esporli direttamente alla WAN.
- Una procedura per tornare al router precedente e un piano di ripristino basato su backup indipendenti.

<a name="it-why"></a>

### Perché virtualizzare?

| Approccio | Vantaggio | Compromesso |
| --- | --- | --- |
| Firewall bare metal | Meno livelli software e dispositivo dedicato esclusivamente al firewall | Nessun hypervisor general purpose sulla stessa scheda |
| VM pfSense su Proxmox | Isolamento logico, flessibilità nella distribuzione dei servizi, backup della VM | Più dipendenze; la manutenzione dell'host interrompe il routing |

Per un piccolo homelab preferisco il secondo approccio, a condizione che il firewall disponga di risorse sufficienti e riservate, non condivida mai il bridge WAN con carichi di lavoro estranei e possa avviarsi prima dei servizi che dipendono da esso.

Virtualizzazione non significa alta disponibilità. Se la scheda fisica o l'hypervisor si guastano, anche la VM del firewall si arresta. La capacità di ripristino e un'alternativa funzionante sono più importanti della semplice possibilità di eseguire altri servizi.

<a name="it-requirements"></a>

### 1. Prima di iniziare

- Uno ZimaBoard 2 con due interfacce Ethernet utilizzabili, un alimentatore compatibile, spazio di archiviazione per Proxmox e le sue VM e un secondo computer per l'amministrazione.
- Una chiavetta USB avviabile, monitor, tastiera e accesso alla console locale.
- Un router esistente da mantenere disponibile per la migrazione e l'eventuale ripristino.
- I parametri del proprio operatore Internet: DHCP o PPPoE, eventuale VLAN, credenziali, MTU (Maximum Transmission Unit) e impostazioni IPv6. Recuperarli direttamente dall'operatore o dalla configurazione esistente.

Scaricare i supporti di installazione da [Proxmox](https://www.proxmox.com/en/downloads) e [Netgate](https://docs.netgate.com/pfsense/en/latest/install/download-installer-image.html). Controllare i requisiti dichiarati e verificare i checksum delle immagini, quando disponibili. 

> [!CAUTION]
> L'installer di Proxmox cancella il disco selezionato: identificarlo con attenzione.

Mantenere collegato il router esistente durante la configurazione iniziale. Configurare e collaudare il nuovo firewall su una sottorete LAN distinta, evitando server DHCP concorrenti e indirizzi gateway duplicati.

<a name="it-emmc"></a>

#### Nota di installazione: Proxmox sulla eMMC integrata

Durante il setup iniziale, l'installer ISO di Proxmox rilevava la eMMC integrata ma si interrompeva con questo errore:

```text
unable to get device for partition 1 on device /dev/mmcblk0
```

Il cambio dell'immagine ISO e i tentativi di ricreare la tabella delle partizioni non risolvevano il problema. L'installazione è stata poi completata. L'indizio utile riguarda la denominazione delle partizioni eMMC in Linux: la partizione 1 di `/dev/mmcblk0` è, ad esempio, `/dev/mmcblk0p1`, non `/dev/mmcblk01`.

> [!WARNING]
> Per una nuova installazione Proxmox operativa 24/7, è preferibile un SSD SATA supportato e adatto a sostenere le scritture. Il [forum di supporto Proxmox](https://forum.proxmox.com/threads/unable-to-get-device-for-partition-1-on-device-dev-mmcblk0.42348/) documenta la mancanza di supporto standard dell'installer per la eMMC e i rischi di usura della memoria flash. Quella che segue è una procedura non ufficiale, dipendente dalla versione, e non rappresenta una configurazione consigliata per la produzione.

<details>
<summary><strong>Workaround storico e diagnosi (eMMC)</strong></summary>

1. Avviare la chiavetta di installazione in modalità debug e raggiungere la shell dell'installer in cui sono disponibili gli script di installazione.
2. Identificare correttamente il dispositivo di destinazione, distinguendolo dalla chiavetta USB e dalle aree di avvio hardware della eMMC. Eseguire un controllo in sola lettura:

   ```sh
   lsblk -o NAME,SIZE,RO,TYPE,MOUNTPOINTS
   ```

3. Consultare l'articolo [Install Proxmox VE on eMMC di iBug](https://ibug.io/blog/2022/03/install-proxmox-ve-emmc/) (2022, aggiornato nel 2024). L'autore illustra una modifica mirata alla logica con cui l'installer determina il nome del dispositivo di partizione, aggiungendo il separatore `p` prima del numero per le memorie MMC. Il file documentato cambia in base alla release: `/usr/share/perl5/Proxmox/Sys/Block.pm` per VE 8 e `/usr/bin/proxinstall` per VE 7. Verificare sempre il codice effettivo dell'installer prima di modificare alcunché: non esiste qui una patch universale verificata per le release successive.
4. Soltanto in un ambiente di nuova installazione e dopo aver salvato eventuali dati esistenti, seguire le istruzioni relative alla versione se il codice corrisponde. Riprendere l'installazione e selezionare il dispositivo dati previsto, mai un'area di avvio hardware della eMMC o la chiavetta USB.
5. A installazione conclusa, rimuovere la chiavetta e verificare che la macchina si avvii dal supporto previsto. Collaudare host e rete prima di avviare pfSense.

Il workaround è attribuito a iBug. Non attesto che la patch esatta sia stata registrata durante il setup originale o collaudata sulle release attuali. Evitare di modificare un host già operativo, cancellare ripetutamente le tabelle delle partizioni o applicare il workaround alla cieca. Un SSD supportato rimane l'alternativa preferibile. La [guida amministrativa Proxmox](https://pve.proxmox.com/pve-docs/pve-admin-guide.html) documenta anche l'installazione su una versione compatibile di Debian per utenti esperti, ma ciò non risolve il tema dell'usura della eMMC.

</details>

<a name="it-proxmox"></a>

### 2. Installare Proxmox e separare WAN e LAN

Per l'avvio da USB e l'installazione di un sistema operativo alternativo, consultare anche la [guida ZimaSpace ai sistemi operativi di terze parti](https://www.zimaspace.com/docs/hardware/third-party-os-install). Seguire la guida ufficiale di installazione di Proxmox. Dopo l'installazione, controllare le interfacce di rete Linux con questi comandi in sola lettura:

```sh
ip -br link
ip -br addr
```

Identificare ogni porta fisica attraverso lo stato effettivo del collegamento: i nomi delle interfacce possono variare tra dispositivi e installazioni. In **Node → System → Network**, creare due bridge Linux:

| Bridge | Porta fisica | VM/container collegati | Gestione host |
| --- | --- | --- | --- |
| WAN | Porta collegata al modem/ONT | Soltanto interfaccia WAN di pfSense | Nessun indirizzo di gestione |
| LAN | Porta collegata allo switch LAN | Interfaccia LAN di pfSense ed eventuali guest interni | Solo dalla LAN |

Assegnare al bridge LAN un indirizzo IP di gestione appartenente alla propria sottorete LAN, senza assegnarlo al bridge WAN. Scegliere un gateway raggiungibile nella rete di prova ed evitare indirizzi duplicati.

Se l'operatore richiede una WAN con VLAN, il bridge WAN deve inoltrare correttamente il tag necessario. Applicare il tagging VLAN in un solo livello, quello previsto, senza duplicarlo. Approfondimento: [guida Netgate alla rete Proxmox](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html).

> [!IMPORTANT]
> Utilizzare una console locale per applicare modifiche che potrebbero interrompere l'accesso amministrativo. Conservare una copia della configurazione di rete precedente e verificare l'assegnazione dei cavi prima di spostare il collegamento in produzione.

<a name="it-vm"></a>

### 3. Creare e installare la VM pfSense

1. Caricare l'immagine ISO AMD64 appropriata nello storage ISO di Proxmox.
2. Creare una VM con CPU, RAM dedicata e spazio su disco virtuale adeguati alla versione di pfSense e al carico previsto. Utilizzare le opzioni supportate di firmware, storage virtuale e rete indicate nella [guida ufficiale Netgate per Proxmox](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html).
3. Collegare due schede di rete virtuali VirtIO: una al bridge WAN, l'altra al bridge LAN. Annotare l'associazione di ciascuna.
4. Avviare la VM dall'ISO. Il [Netgate Installer](https://docs.netgate.com/pfsense/en/latest/install/netinstaller.html) necessita di accesso a Internet. Per il collaudo, utilizzare temporaneamente un collegamento DHCP attraverso il router esistente, mantenendo isolata la LAN della VM.
5. Selezionare pfSense CE e il relativo disco virtuale. Completare l'installazione, scollegare l'ISO, impostare il disco virtuale come primo dispositivo di avvio e riavviare. Dovrebbe comparire la console di pfSense anziché l'installer.
6. Identificare e assegnare correttamente WAN e LAN. Non copiare i nomi delle interfacce di altre installazioni.

<a name="it-firewall"></a>

### 4. Configurare il firewall

Da un client collegato alla nuova LAN, aprire l'interfaccia web di pfSense. Impostare una password amministrativa robusta, il fuso orario e la configurazione DNS. Configurare l'indirizzo LAN e l'intervallo DHCP secondo il proprio piano di indirizzamento, escludendo dal pool gli indirizzi del firewall e di gestione dell'host.

Controllare **System → Advanced → Networking** e seguire le raccomandazioni Netgate aggiornate sul [VirtIO offloading](https://docs.netgate.com/pfsense/en/latest/virtualization/virtio.html), compreso l'offload hardware del checksum. Evitare ottimizzazioni non verificate.

Partire da regole WAN restrittive e dalle sole politiche LAN necessarie alla propria rete. Non esporre a Internet le interfacce di amministrazione di pfSense o Proxmox.

<details>
<summary><strong>Configurazione avanzata: DHCP, PPPoE e VLAN</strong></summary>

Scegliere il metodo richiesto dall'operatore. Se la connessione utilizza DHCP, non è necessario configurare PPPoE. Se richiede PPPoE su VLAN, creare l'interfaccia con il tag previsto sul percorso WAN, assegnarla alla WAN e configurare PPPoE con le credenziali dell'operatore. Utilizzare MTU e ID VLAN documentati dall'operatore: non sono valori universali.

Durante le prove dietro il router esistente, è possibile che la WAN riceva un indirizzo privato. Verificare le opzioni di blocco delle reti private per questa configurazione temporanea, poi ripristinare la politica appropriata al momento della migrazione in produzione. Consultare la [documentazione Netgate sulla configurazione delle interfacce](https://docs.netgate.com/pfsense/en/latest/config/interface-configuration.html).

</details>

<a name="it-validation"></a>

### 5. Migrare e collaudare

Pianificare una finestra di manutenzione: la sostituzione del gateway interrompe la connessione Internet. Salvare privatamente le configurazioni del firewall e dell'hypervisor prima di spostare i cavi.

1. Scollegare il router precedente dal modem/ONT.
2. Collegare il modem/ONT alla porta WAN dello ZimaBoard e la porta LAN allo switch.
3. Verificare che pfSense stabilisca il collegamento WAN, che i client LAN ricevano i parametri DHCP previsti, risolvano i nomi DNS e raggiungano siti HTTPS.
4. Verificare che Proxmox e pfSense siano raggiungibili esclusivamente dalla LAN di gestione prevista.
5. Configurare l'avvio automatico della VM firewall prima dei servizi dipendenti. Dopo un riavvio controllato, verificare che l'intera rete torni operativa.

Se la migrazione non riesce, fermarsi e ricollegare il router precedente secondo il cablaggio originale documentato. Non ripetere modifiche da remoto senza una possibilità di ripristino locale.

#### Checklist di collaudo

- [ ] Porte fisiche WAN/LAN corrette e velocità negoziata verificata.
- [ ] Indirizzo WAN, routing e gateway disponibili.
- [ ] DHCP LAN, risoluzione DNS e connessione HTTPS funzionanti.
- [ ] Interfacce amministrative limitate alla rete di gestione prevista.
- [ ] Eventuali dipendenze IPv6 o wireless collaudate separatamente.
- [ ] Avvio automatico della VM firewall e ripristino della rete dopo un riavvio controllato.
- [ ] Backup e procedura di ritorno alla configurazione precedente verificati in modo indipendente.

Usare `ethtool <physical-interface>` su Proxmox, se disponibile, per controllare la velocità negoziata dalla porta fisica. La velocità nominale di una scheda virtuale non misura la velocità della connessione Internet. Misurare separatamente le prestazioni effettive da un client LAN cablato.

<a name="it-services"></a>

### 6. Organizzare il resto dell'homelab

Aggiungere eventuali servizi interni, in VM o container separati, soltanto dopo aver stabilizzato il routing. Ne sono esempi un servizio di filtraggio DNS, un reverse proxy interno, un sistema di monitoraggio o un ambiente di sperimentazione. Sono possibili utilizzi, non requisiti né un elenco dei servizi effettivamente installati.

- Assegnare prima le risorse sufficienti al firewall, limitare i carichi concorrenti ed evitare l'esaurimento dello spazio su disco.
- Avviare il firewall prima dei servizi dipendenti dalla rete; mantenere il routing essenziale indipendente dai servizi sperimentali.
- Evitare dipendenze circolari, come un servizio DNS che non può partire senza il firewall e un firewall che non funziona finché quel DNS non è attivo.
- Tenere gli altri guest lontani dal bridge WAN diretto. I servizi esposti pubblicamente richiedono politiche di rete e isolamento progettati appositamente.

<a name="it-backup"></a>

### 7. Backup e disaster recovery

Esportare la configurazione di pfSense tramite **Diagnostics → Backup & Restore** e proteggere il file, poiché può contenere informazioni di rete riservate e credenziali. Conservare separatamente un backup della VM e delle configurazioni di rete e storage di Proxmox. Mantenere copie esterne al dispositivo, con credenziali accessibili attraverso una procedura di recupero protetta.

Collaudare il ripristino in un ambiente isolato prima di dichiarare che il sistema è ricostruibile. Tenere il router precedente disponibile come alternativa. Il buon esito di un backup pianificato, da solo, non dimostra che il ripristino funzioni.

<a name="it-troubleshooting"></a>

### Risoluzione dei problemi

<details>
<summary><strong>Apri la tabella di diagnostica</strong></summary>

| Sintomo | Prime verifiche |
| --- | --- |
| L'installazione ISO fallisce sulla eMMC | [Consultare la nota di installazione](#it-emmc); preferire un SSD supportato |
| La VM torna continuamente all'installer | ISO collegata e ordine di avvio; scollegare l'ISO dopo l'installazione |
| L'installer non scarica i pacchetti | Collegamento temporaneo, DHCP, gateway, DNS e raggiungibilità Internet |
| La WAN rimane offline | Associazione delle porte fisiche, parametri VLAN/PPPoE dell'operatore, log del firewall |
| I client ricevono il gateway sbagliato | Server DHCP duplicati o indirizzamento LAN errato |
| La rete funziona fino al riavvio dell'host | Avvio automatico della VM, ordine di avvio, dipendenze e accessibilità della gestione |
| Il firewall rallenta sotto carico | Percorso fisico, prestazioni misurate, risorse dei guest e carichi concorrenti |

</details>

<a name="it-roadmap"></a>

### Prossimi sviluppi della guida

Questa è una prima edizione pubblica. I prossimi miglioramenti potranno includere fotografie originali dell'hardware opportunamente anonimizzate, schermate generiche di configurazione e una checklist di collaudo riproducibile per versioni specifiche dei software.

Per proteggere la rete, il repository esclude intenzionalmente i dettagli della topologia privata, hostname, indirizzi reali, identificativi, credenziali di accesso, file di configurazione esportati e log. Tutta la documentazione è generica e la cronologia Git è indipendente da qualsiasi progetto privato.

<a name="it-references"></a>

### Riferimenti e ispirazione

- [ZimaSpace: ZimaBoard 2 (IT)](https://www.zimaspace.com/it/products/single-board2-server) e [documentazione hardware](https://www.zimaspace.com/docs/hardware/).
- [ZimaSpace: installazione di Proxmox e configurazione di un cluster su ZimaBoard](https://shop.zimaspace.com/blogs/zima-campaign-hub/configuring-a-cluster-in-proxmox-with-zimaboard), per approfondire le possibilità della piattaforma oltre il singolo nodo.
- [Netgate: virtualizzazione con Proxmox VE](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html)
- [Netgate: guida all'installazione](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html)
- [Netgate: VirtIO](https://docs.netgate.com/pfsense/en/latest/virtualization/virtio.html)
- [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Repository di Okami111 sul firewall OPNsense per ZimaBoard 2](https://github.com/Okami111/zimaboard2-opnsense-firewall), da cui ho tratto ispirazione per il formato della guida. Il suo approccio prevede OPNsense direttamente sull'hardware; questa guida si concentra invece su pfSense virtualizzato su Proxmox. Il testo e il diagramma dell'architettura sono originali.

<a name="it-community"></a>

### ZimaSpace e la community

Progetto indipendente della community, non una guida ufficiale né sponsorizzata. Per approfondimenti sull'hardware, idee e altri progetti: [ZimaSpace](https://www.zimaspace.com/it) · [IceWhale Community Forum](https://community.zimaspace.com/) · [IceWhale su GitHub](https://github.com/IceWhaleTech).

[Discord](https://discord.gg/f9nzbmpMtU) · [Instagram](https://www.instagram.com/zima_space) · [X / @ZimaSpace](https://x.com/ZimaSpace) · [Facebook](https://www.facebook.com/zimaboard) · [YouTube](https://www.youtube.com/@ZimaSpace)

[English](#english) · [Torna alle lingue](#languages)
