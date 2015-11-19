#Note installazione 

##Configurazione interfacce rete

Tutte le interfacce sulla rete 34 devono chiamarsi allo stesso modo siccome sono impostate nei file di configurazione

PWD per le macchine: 0CPr3gion3

http://10.101.32.25:8006 per acesso alla GUI di proxmox, le due macchine sono 24 (ocp-pve1) 25 (ocp-pve2)

Al momento la rete 66 per tunnel gre al momento non serve 

Per i servizi e' stato impostato il VIP (per il momento): 10.101.32.15  
 
 Per creare il bond sulle macchine che lo necessitano: eth0  sul 32, devo creare nel file config il bondmgdt (master) e eth1 (primary) sulla 34
 bondmgdt ha gli IP ecc, eth1 imposto bond master e primary
 
 Il bond non ha il gateway, siccome e' sulla stessa rete si parlano dirette. 
  
**NOTA** Il bonding al momento non funziona, il 34 e' sulla eth1 semplicemente.

10.101.7.0 e la rete per ceph

Le macchine sono tre per gli hyper, puppet master, controller e RHMK per ogni proxmox

sul ocp-pve2 ci sono 

per i nodi su proxmox
storage net v59

vbr0 eth3
vrb1 eth1
vrbr2 eth4
vrbr3 eth0 10.101.32 (mettiamo solo questa da proxmox poi da dentro sistemo le altre, con la 32 ho accesso a internet)
come disco 50 GB, 4 core e 8196 come memoria

RHMK sono 200 GB

pve1 2 controller e 1 RHMK
pve2 


10.101.32.1 gateway
10.101.12.10 dns
10.101.12.49 ntp
domain nam nessuno



IP controller 46 e 47



librarian per le dipendenze

se lascio start su non per puppet non mi controlla se sono coerente alla configurazione iniziale, altrimenti imposti io quante volte al giorno fa il check.




manifest site.pp con la definizione dei nodi
hieradata/common.yaml con i parametri comuni


rabbit utilizza gli host name e non gli ip, per cui dobbiamo configurare /etc/hosts con i nomi per la 34 in modo da poter utilizzare quelli


collassiamo tutto sulla rete 7 per ceph, che pero' ha nomi ocp-osd e non dfs-osd

Nota controllare cosa vuol dire connettivita' via proxy


Utilizziamo gpt su tutti i dischi e il jurnal (uso gdisk e xfsprogs) mkf.xfs 

:set bg=dark


la 32 diventa pubblica/management  a parte rabbit che sta sulla 34