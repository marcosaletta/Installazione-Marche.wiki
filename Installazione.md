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
vlan-65 eth4
vrbr0 eth3
vrbr1 su bond0 netv59 (filesystem)
vrbr0 che va su eth0

come disco 50 GB, 4 core e 8196 come memoria

