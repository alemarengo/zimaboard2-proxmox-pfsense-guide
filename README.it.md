<a name="languages"></a>

# ZimaBoard 2 · Proxmox VE · pfSense CE

**Un firewall virtualizzato che lascia spazio al resto dell'homelab.**

[🇬🇧 English / Guida bilingue](README.md#english) · [🇮🇹 Italiano](#italiano)

<a name="italiano"></a>

## 🇮🇹 Italiano

[English](README.md#english) · [Torna alle lingue](#languages)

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

[English](README.md#english) · [Torna alle lingue](#languages)
