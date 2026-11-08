
# Lab 2: Clustering and SAN 
 
Students who participated in this lab:
- Audrey Ravalison
- Brian Marchal
Group: 19 | Date: 08/11/2026
Use of generative AI: spelling correction and rewording
 
## Table of contents
1. Introduction
2. Current state of the infrastructure
3. Procedures
4. Final tests and validation
5. Problems we had
6. Management procedures
7. Conclusion
8. Source
---
 
## 1. Introduction
 
In this lab we took the infrastructure of lab 1 and made it bigger. We installed a **second Proxmox**, we put the two Proxmox together in a **cluster**, and we added a **shared storage** (a SAN with iSCSI) so that both hypervisors can use the same disk. The goal is that we can move a VM from one hypervisor to the other without any problem.
 
Our group number is 19, so we used these values:
 
| Item | Value |
|---|---|
| Cluster name (cluster-GID) | cluster-19 |
| Proxmox 1 (hyps1901) management IP | 172.31.80.19 |
| Proxmox 2 (hyps1902) management IP (+100) | 172.31.80.119 |
| Bridge san, Proxmox 1 / Proxmox 2 | 10.250.0.19 / 10.250.0.119 |
| Bridge migration, Proxmox 1 / Proxmox 2 | 10.250.1.19 / 10.250.1.119 |
| iSCSI portal | 10.250.0.204 |
| Jump server (groups 16 to 20) | 193.190.65.82:33894 |
 
### Small vocabulary (how we understood it)
- **Cluster**: several hypervisors linked together, so they work like one big thing and we can see everything in one place.
- **SAN**: a network only for storage. The servers see the disk like it was a disk inside the machine.
- **iSCSI**: the way the servers talk to the SAN. It goes over the normal TCP/IP network, so it is easier to set up than Fibre Channel.
- **LUN**: a "disk" given by the SAN to the servers.
- **LVM**: a tool of Linux to cut and manage disk space. Here we use it on top of the iSCSI disk.
---
 
## 2. Current state of the infrastructure
 
### 2.1 Network zones
- **stuMgm**: management network, to reach pfSense and the hypervisors.
- **stuVmNet**: network of the VMs (with our VLAN 190 from lab 1).
- **stuSan**: network to talk with the storage (SAN). It uses MTU 9000.
- **stuMig**: network used by the cluster and for the migration of the VMs.
### 2.2 Addressing plan
 
| | Proxmox 1 (hyps1901) | Proxmox 2 (hyps1902) |
|---|---|---|
| Management (vmbr0) | 172.31.80.19/24 | 172.31.80.119/24 |
| Bridge san (MTU 9000) | 10.250.0.19/24 | 10.250.0.119/24 |
| Bridge migration | 10.250.1.19/24 | 10.250.1.119/24 |
| Bridge vmnets (VLAN aware) | no IP | no IP |
 
### 2.3 What is in place
- Two Proxmox (hyps1901 and hyps1902) with the bridges san, migration and vmnets.
- One cluster called **cluster-19** with the 2 nodes (Figure 4).
- One iSCSI storage **san-iscsi** (Figure 5) and one shared LVM on top of it.
- Two Debian VMs from lab 1 (LABO1 and VM 101).
---
 
## 3. Procedures
 
### 3.0 Prerequisites
- The Debian VM of lab 1 and a **second Debian VM**.
- A **second Proxmox** (hyps1902). We installed it like in lab 1, with the management IP of the first one **+100** on the last number (172.31.80.19 gives 172.31.80.119).
- Access to the jump server (193.190.65.82:33894) from the VDI, because the 172.31.x.x network is private.
Possible problems:
- If we cannot reach `https://172.31.80.19:8006`, we are probably not inside the jump server. We have to open the browser **inside** the Remote Desktop session.
- If a ping to 172.31.80.x gives "Impossible de joindre le réseau de destination", the PC is not on the jump (we had this at the start).
### 3.1 Table of the network interfaces
On each Proxmox we opened the Shell and typed `ip -br link` to see the name and the MAC of each card. Then in **System > Network** we looked at which bridge uses which card. We compared the MAC with the list on hyp01.lssystem.be to know which card goes to which network (stuSan, stuMig, stuVmNet).
 
**Proxmox 1 (hyps1901)**
 
| MAC address | Name in Linux | Bridge in Proxmox | Network |
|---|---|---|---|
| ... | nic0 | vmbr0 | stuMgm |
| ... | nic1 | vmnets | stuVmNet |
| ... | nic2 (enp0s20) | migration | stuMig |
| ... | nic3 (enp0s21) | san | stuSan |
 
**Proxmox 2 (hyps1902)**
 
| MAC address | Name in Linux | Bridge in Proxmox | Network |
|---|---|---|---|
| ... | ... | ... | ... |
 
> Note for us: fill the MACs and check the nic names with your real tables before saving the page.
 
### 3.2 Creating the 3 bridges
On **each** Proxmox: select the node, go to **System > Network > Create > Linux Bridge**.
 
**Bridge san**
- Name: `san`
- IPv4/CIDR: `10.250.0.19/24` on Proxmox 1 and `10.250.0.119/24` on Proxmox 2
- Bridge ports: the card connected to **stuSan**
- Advanced > MTU: `9000`
**Bridge migration**
- Name: `migration`
- IPv4/CIDR: `10.250.1.19/24` on Proxmox 1 and `10.250.1.119/24` on Proxmox 2
- Bridge ports: the card connected to **stuMig**
**Bridge vmNet**
- No IP, tick **VLAN aware**
- Bridge ports: the card connected to **stuVmNet**
Then we clicked **Apply Configuration** on each Proxmox.
 
<img src="https://github.com/user-attachments/assets/a45210c4-44b2-4fd0-b7a5-e212f7e1ac0f" alt="Figure 4" width="600">
<img width="1868" height="978" alt="image" src="https://github.com/user-attachments/assets/a45210c4-44b2-4fd0-b7a5-e212f7e1ac0f" />
 
*Figure 1: Creation of the bridge "migration" on hyps1901. What to look at: the bridge san already exists with 10.250.0.19/24, and the pending changes at the bottom show the MTU 9000 on nic3.*
 
Check: we tested that both Proxmox can ping each other on the two new networks.
 
<img width="1860" height="792" alt="image" src="https://github.com/user-attachments/assets/9f14d832-9b3e-4ac9-ba85-e50618e4687c" />
 
*Figure 2: Ping from hyps1901 to 10.250.1.119 (migration) and to 10.250.0.119 (san). What to look at: 0% packet loss and very small times (less than 1 ms), so the two bridges work.*
 
Possible problems:
- If we click Create but nothing changes, we forgot **Apply Configuration**.
- If the ping does not work, the bridge is probably on the wrong card. We compare the MAC addresses again (step 3.1).
- We never touch the management bridge (vmbr0), or we lose the access to the web page.
### 3.3 Creating the cluster
We did this **only on Proxmox 1** (the one with the VMs). Be careful: Proxmox does not let us change or delete a cluster after, so we checked everything before clicking.
 
1. Datacenter > Cluster > **Create Cluster**.
2. Cluster name: `cluster-19`.
3. Cluster network (Link 0): `10.250.1.19` (the bridge migration).
4. Click **Create** and wait for "TASK OK".

<img width="1853" height="988" alt="image" src="https://github.com/user-attachments/assets/e0291299-c58c-43ed-8ec9-3f95da94a9ec" />
 
*Figure 3: Creation of the cluster. What to look at: the name is cluster-19 and the link 0 uses 10.250.1.19, which is the IP of the bridge migration.*
 
5. Click **Join Information** and then **Copy Information**.
### 3.4 Joining the cluster with the second Proxmox
1. On Proxmox 2: Datacenter > Cluster > **Join Cluster**.
2. Paste the information we copied.
3. Type the **root password of Proxmox 1**.
4. Link 0: `10.250.1.119` (migration IP of Proxmox 2).
5. Click **Join**. The page reloads, so we log in again.
Check: in the shell of Proxmox 1 we typed `pvecm status`.
 
<img width="1770" height="697" alt="image" src="https://github.com/user-attachments/assets/748d1830-b910-4a04-8c63-278d4bbdd393" />
 
*Figure 4: Result of `pvecm status`. What to look at: the cluster is called cluster-19, there are 2 nodes, the expected votes and the total votes are 2, and the flag says "Quorate". It means both nodes are in the cluster and they agree together. On the left of the screen we can also see hyps1902 under the Datacenter.*
 
Possible problems:
- If the join fails, we check that the two migration IPs can ping each other (10.250.1.19 and 10.250.1.119).
- If the second Proxmox already has VMs, the join is refused, so it has to be empty.
### 3.5 Migration network
We told the cluster to use our migration network when it moves a VM:
Datacenter > Options > **Migration Settings** > Edit > Network: `10.250.1.0/24` > OK.
 
Why: like this, the big copy of a VM goes on its own network and does not disturb the management network.
 
### 3.6 Configuring the SAN (iSCSI)
On the Datacenter level (so it is for all the nodes): Datacenter > Storage > Add > **iSCSI**.
 
- ID: `san-iscsi`
- Portal: `10.250.0.204`. The rule was 10.250.0.2HYPID, and our virtual machines run on **hyp-04**, so 204.
- Target: the one ending with `group19`. We had to be careful here, because the list contains the targets of all the groups.
- Nodes: All (No restrictions)
- **Use LUNs directly**: not ticked, because we want to put LVM on top.

<img width="798" height="305" alt="image" src="https://github.com/user-attachments/assets/978a7546-308c-4c72-a295-07bc340df5fe" />
 
*Figure 5: Window "Add: iSCSI". What to look at: the portal is 10.250.0.204, the target ends with group19, Nodes is on "All (No restrictions)" and "Use LUNs directly" is not ticked.*
 
Check: the new storage san-iscsi appears under both nodes and in its Content tab we see the LUN of our group.
 
Possible problems:
- If no target appears in the list, the portal IP is wrong or the san bridge does not work. We ping 10.250.0.204 from the shell.
- If we choose the target of another group, we would work on the disk of someone else. We check that it says `group19`.
### 3.7 Shared LVM
Datacenter > Storage > Add > **LVM**.
 
- ID: `lvm-san`
- Base storage: `san-iscsi`
- Base volume: the LUN of our group (19)
- Volume group: `vg-19`
- **Shared**: ticked (this is important, it tells Proxmox that both nodes see the same disk)
- Nodes: All (No restrictions)
Check: the storage lvm-san appears under hyps1901 **and** hyps1902.
 
![Figure 6: LVM storage](PUT-IMAGE-6-HERE)
 
*Figure 6: (screenshot of the LVM storage, to add).*
 
Possible problems:
- If we forget to tick **Shared**, Proxmox thinks each node has its own disk and the migration will not work well.
- If the base volume list is empty, the iSCSI storage was not created correctly (step 3.6).
---
 
## 4. Final tests and validation
 
| Test | Expected result | Result |
|---|---|---|
| Ping between the Proxmox on the san network (10.250.0.119) | OK | OK (Figure 2) |
| Ping between the Proxmox on the migration network (10.250.1.119) | OK | OK (Figure 2) |
| `pvecm status` shows 2 nodes and Quorate | OK | OK (Figure 4) |
| The iSCSI storage sees the target of group 19 | OK | OK (Figure 5) |
| The 2 Debian VMs ping each other (before migration) | OK | OK / to confirm |
| Migration of one VM to the second Proxmox with lvm-san as storage | OK | OK / to confirm |
| The 2 VMs still ping each other (after migration) | OK | OK / to confirm |
 
![Figure 7: migration and ping](PUT-IMAGE-7-HERE)
 
*Figure 7: (screenshot of the migration task and of the ping after the migration, to add).*
 
---
 
## 5. Problems we had
 
**Problem 1: error when updating the packages**
In the task list of Proxmox we saw "Update package database" with an error (command apt-get). The reason is that Proxmox is installed with the **paid (enterprise) repositories** and we have no subscription. We did not need the updates for the lab, so we did not block on it. To fix it we can disable the enterprise repositories and add the **No-Subscription** repository (Node > Updates > Repositories).
 
**Problem 2: no access to the 172.31.x.x addresses at the beginning**
At the start the ping to 172.31.80.19 gave "Impossible de joindre le réseau de destination". We were on the VDI and not inside the jump server. These addresses are private, so we had to connect to the jump (193.190.65.82:33894) with Remote Desktop and open the browser there.
 
> Add here the other problems you had during the lab (if there are some), like in lab 1.
 
---
 
## 6. Management procedures
 
### 6.1 Adding a new Proxmox to the cluster
1. Install Proxmox and give it an IP in 172.31.80.x.
2. Create the bridges san, migration and vmNet like in step 3.2.
3. On Proxmox 1: Cluster > Join Information > Copy Information.
4. On the new node: Cluster > Join Cluster, paste, type the root password and the migration IP.
### 6.2 Migrating a VM
1. Right-click on the VM > **Migrate**.
2. Target node: the other Proxmox.
3. Target storage: **lvm-san**. This is important, if we keep the local storage Proxmox copies the whole disk.
4. Wait for "TASK OK" and check that the VM is still running and has network.
### 6.3 Checking that everything works
- Cluster: `pvecm status` must say 2 nodes and Quorate.
- Storage: in the tree, san-iscsi and lvm-san must be visible under both nodes.
- Network: the two Proxmox must ping each other on 10.250.0.x and 10.250.1.x.
### 6.4 Restarting after a shutdown
Same order as lab 1: first the firewall (pfSense), then the hypervisors, then the VMs. With a cluster of 2 nodes, we start both Proxmox, because with only one node the cluster has no quorum and some actions are blocked.
 
---
 
## 7. Conclusion
 
We now have a cluster of two Proxmox with a shared storage. We learned the difference between local storage and a SAN, how iSCSI and LVM work together, and why a cluster needs its own network (migration) and why the MTU 9000 is used on the san network. The thing that we found the most stressful was creating the cluster, because we cannot go back after.
 
---
 
## 8. Source
 
EPHEC, Network administration: Lab courses, Lab 2 Clustering and SAN
 
Claude a terminé sa réponse.






































Lab 2 clustering and san · MD
# Lab 2: Clustering and SAN (Group 19)
 
Students who participated in this lab:
- Audrey Ravalison
- Brian Marchal
Group: 19 | Date: 08/11/2026
Use of generative AI: spelling correction and rewording
 
## Table of contents
1. Introduction
2. Current state of the infrastructure
3. Procedures
4. Final tests and validation
5. Problems we had
6. Management procedures
7. Conclusion
8. Source
---
 
## 1. Introduction
 
In this lab we took the infrastructure of lab 1 and made it bigger. We installed a **second Proxmox**, we put the two Proxmox together in a **cluster**, and we added a **shared storage** (a SAN with iSCSI) so that both hypervisors can use the same disk. The goal is that we can move a VM from one hypervisor to the other without any problem.
 
Our group number is 19, so we used these values:
 
| Item | Value |
|---|---|
| Cluster name (cluster-GID) | cluster-19 |
| Proxmox 1 (hyps1901) management IP | 172.31.80.19 |
| Proxmox 2 (hyps1902) management IP (+100) | 172.31.80.119 |
| Bridge san, Proxmox 1 / Proxmox 2 | 10.250.0.19 / 10.250.0.119 |
| Bridge migration, Proxmox 1 / Proxmox 2 | 10.250.1.19 / 10.250.1.119 |
| iSCSI portal | 10.250.0.204 |
| Jump server (groups 16 to 20) | 193.190.65.82:33894 |
 
### Small vocabulary (how we understood it)
- **Cluster**: several hypervisors linked together, so they work like one big thing and we can see everything in one place.
- **SAN**: a network only for storage. The servers see the disk like it was a disk inside the machine.
- **iSCSI**: the way the servers talk to the SAN. It goes over the normal TCP/IP network, so it is easier to set up than Fibre Channel.
- **LUN**: a "disk" given by the SAN to the servers.
- **LVM**: a tool of Linux to cut and manage disk space. Here we use it on top of the iSCSI disk.
---
 
## 2. Current state of the infrastructure
 
### 2.1 Network zones
- **stuMgm**: management network, to reach pfSense and the hypervisors.
- **stuVmNet**: network of the VMs (with our VLAN 190 from lab 1).
- **stuSan**: network to talk with the storage (SAN). It uses MTU 9000.
- **stuMig**: network used by the cluster and for the migration of the VMs.
### 2.2 Addressing plan
 
| | Proxmox 1 (hyps1901) | Proxmox 2 (hyps1902) |
|---|---|---|
| Management (vmbr0) | 172.31.80.19/24 | 172.31.80.119/24 |
| Bridge san (MTU 9000) | 10.250.0.19/24 | 10.250.0.119/24 |
| Bridge migration | 10.250.1.19/24 | 10.250.1.119/24 |
| Bridge vmnets (VLAN aware) | no IP | no IP |
 
### 2.3 What is in place
- Two Proxmox (hyps1901 and hyps1902) with the bridges san, migration and vmnets.
- One cluster called **cluster-19** with the 2 nodes (Figure 4).
- One iSCSI storage **san-iscsi** (Figure 5) and one shared LVM on top of it.
- Two Debian VMs from lab 1 (LABO1 and VM 101).
---
 
## 3. Procedures
 
### 3.0 Prerequisites
- The Debian VM of lab 1 and a **second Debian VM**.
- A **second Proxmox** (hyps1902). We installed it like in lab 1, with the management IP of the first one **+100** on the last number (172.31.80.19 gives 172.31.80.119).
- Access to the jump server (193.190.65.82:33894) from the VDI, because the 172.31.x.x network is private.
Possible problems:
- If we cannot reach `https://172.31.80.19:8006`, we are probably not inside the jump server. We have to open the browser **inside** the Remote Desktop session.
- If a ping to 172.31.80.x gives "Impossible de joindre le réseau de destination", the PC is not on the jump (we had this at the start).
### 3.1 Table of the network interfaces
On each Proxmox we opened the Shell and typed `ip -br link` to see the name and the MAC of each card. Then in **System > Network** we looked at which bridge uses which card. We compared the MAC with the list on hyp01.lssystem.be to know which card goes to which network (stuSan, stuMig, stuVmNet).
 
**Proxmox 1 (hyps1901)**
 
| MAC address | Name in Linux | Bridge in Proxmox | Network |
|---|---|---|---|
| ... | nic0 | vmbr0 | stuMgm |
| ... | nic1 | vmnets | stuVmNet |
| ... | nic2 (enp0s20) | migration | stuMig |
| ... | nic3 (enp0s21) | san | stuSan |
 
**Proxmox 2 (hyps1902)**
 
| MAC address | Name in Linux | Bridge in Proxmox | Network |
|---|---|---|---|
| ... | ... | ... | ... |
 
> Note for us: fill the MACs and check the nic names with your real tables before saving the page.
 
### 3.2 Creating the 3 bridges
On **each** Proxmox: select the node, go to **System > Network > Create > Linux Bridge**.
 
**Bridge san**
- Name: `san`
- IPv4/CIDR: `10.250.0.19/24` on Proxmox 1 and `10.250.0.119/24` on Proxmox 2
- Bridge ports: the card connected to **stuSan**
- Advanced > MTU: `9000`
**Bridge migration**
- Name: `migration`
- IPv4/CIDR: `10.250.1.19/24` on Proxmox 1 and `10.250.1.119/24` on Proxmox 2
- Bridge ports: the card connected to **stuMig**
**Bridge vmNet**
- No IP, tick **VLAN aware**
- Bridge ports: the card connected to **stuVmNet**
Then we clicked **Apply Configuration** on each Proxmox.
 
![Figure 1: creation of the bridge migration](PUT-IMAGE-1-HERE)
 
*Figure 1: Creation of the bridge "migration" on hyps1901. What to look at: the bridge san already exists with 10.250.0.19/24, and the pending changes at the bottom show the MTU 9000 on nic3.*
 
Check: we tested that both Proxmox can ping each other on the two new networks.
 
![Figure 2: ping between the two Proxmox](PUT-IMAGE-2-HERE)
 
*Figure 2: Ping from hyps1901 to 10.250.1.119 (migration) and to 10.250.0.119 (san). What to look at: 0% packet loss and very small times (less than 1 ms), so the two bridges work.*
 
Possible problems:
- If we click Create but nothing changes, we forgot **Apply Configuration**.
- If the ping does not work, the bridge is probably on the wrong card. We compare the MAC addresses again (step 3.1).
- We never touch the management bridge (vmbr0), or we lose the access to the web page.
### 3.3 Creating the cluster
We did this **only on Proxmox 1** (the one with the VMs). Be careful: Proxmox does not let us change or delete a cluster after, so we checked everything before clicking.
 
1. Datacenter > Cluster > **Create Cluster**.
2. Cluster name: `cluster-19`.
3. Cluster network (Link 0): `10.250.1.19` (the bridge migration).
4. Click **Create** and wait for "TASK OK".
![Figure 3: Create Cluster window](PUT-IMAGE-3-HERE)
 
*Figure 3: Creation of the cluster. What to look at: the name is cluster-19 and the link 0 uses 10.250.1.19, which is the IP of the bridge migration.*
 
5. Click **Join Information** and then **Copy Information**.
### 3.4 Joining the cluster with the second Proxmox
1. On Proxmox 2: Datacenter > Cluster > **Join Cluster**.
2. Paste the information we copied.
3. Type the **root password of Proxmox 1**.
4. Link 0: `10.250.1.119` (migration IP of Proxmox 2).
5. Click **Join**. The page reloads, so we log in again.
Check: in the shell of Proxmox 1 we typed `pvecm status`.
 
![Figure 4: pvecm status](PUT-IMAGE-4-HERE)
 
*Figure 4: Result of `pvecm status`. What to look at: the cluster is called cluster-19, there are 2 nodes, the expected votes and the total votes are 2, and the flag says "Quorate". It means both nodes are in the cluster and they agree together. On the left of the screen we can also see hyps1902 under the Datacenter.*
 
Possible problems:
- If the join fails, we check that the two migration IPs can ping each other (10.250.1.19 and 10.250.1.119).
- If the second Proxmox already has VMs, the join is refused, so it has to be empty.
### 3.5 Migration network
We told the cluster to use our migration network when it moves a VM:
Datacenter > Options > **Migration Settings** > Edit > Network: `10.250.1.0/24` > OK.
 
Why: like this, the big copy of a VM goes on its own network and does not disturb the management network.
 
### 3.6 Configuring the SAN (iSCSI)
On the Datacenter level (so it is for all the nodes): Datacenter > Storage > Add > **iSCSI**.
 
- ID: `san-iscsi`
- Portal: `10.250.0.204`. The rule was 10.250.0.2HYPID, and our virtual machines run on **hyp-04**, so 204.
- Target: the one ending with `group19`. We had to be careful here, because the list contains the targets of all the groups.
- Nodes: All (No restrictions)
- **Use LUNs directly**: not ticked, because we want to put LVM on top.
![Figure 5: Add iSCSI](PUT-IMAGE-5-HERE)
 
*Figure 5: Window "Add: iSCSI". What to look at: the portal is 10.250.0.204, the target ends with group19, Nodes is on "All (No restrictions)" and "Use LUNs directly" is not ticked.*
 
Check: the new storage san-iscsi appears under both nodes and in its Content tab we see the LUN of our group.
 
Possible problems:
- If no target appears in the list, the portal IP is wrong or the san bridge does not work. We ping 10.250.0.204 from the shell.
- If we choose the target of another group, we would work on the disk of someone else. We check that it says `group19`.
### 3.7 Shared LVM
Datacenter > Storage > Add > **LVM**.
 
- ID: `lvm-san`
- Base storage: `san-iscsi`
- Base volume: the LUN of our group (19)
- Volume group: `vg-19`
- **Shared**: ticked (this is important, it tells Proxmox that both nodes see the same disk)
- Nodes: All (No restrictions)
Check: the storage lvm-san appears under hyps1901 **and** hyps1902.
 
![Figure 6: LVM storage](PUT-IMAGE-6-HERE)
 
*Figure 6: (screenshot of the LVM storage, to add).*
 
Possible problems:
- If we forget to tick **Shared**, Proxmox thinks each node has its own disk and the migration will not work well.
- If the base volume list is empty, the iSCSI storage was not created correctly (step 3.6).
---
 
## 4. Final tests and validation
 
| Test | Expected result | Result |
|---|---|---|
| Ping between the Proxmox on the san network (10.250.0.119) | OK | OK (Figure 2) |
| Ping between the Proxmox on the migration network (10.250.1.119) | OK | OK (Figure 2) |
| `pvecm status` shows 2 nodes and Quorate | OK | OK (Figure 4) |
| The iSCSI storage sees the target of group 19 | OK | OK (Figure 5) |
| The 2 Debian VMs ping each other (before migration) | OK | OK / to confirm |
| Migration of one VM to the second Proxmox with lvm-san as storage | OK | OK / to confirm |
| The 2 VMs still ping each other (after migration) | OK | OK / to confirm |
 
![Figure 7: migration and ping](PUT-IMAGE-7-HERE)
 
*Figure 7: (screenshot of the migration task and of the ping after the migration, to add).*
 
---
 
## 5. Problems we had
 
**Problem 1: error when updating the packages**
In the task list of Proxmox we saw "Update package database" with an error (command apt-get). The reason is that Proxmox is installed with the **paid (enterprise) repositories** and we have no subscription. We did not need the updates for the lab, so we did not block on it. To fix it we can disable the enterprise repositories and add the **No-Subscription** repository (Node > Updates > Repositories).
 
**Problem 2: no access to the 172.31.x.x addresses at the beginning**
At the start the ping to 172.31.80.19 gave "Impossible de joindre le réseau de destination". We were on the VDI and not inside the jump server. These addresses are private, so we had to connect to the jump (193.190.65.82:33894) with Remote Desktop and open the browser there.
 
> Add here the other problems you had during the lab (if there are some), like in lab 1.
 
---
 
## 6. Management procedures
 
### 6.1 Adding a new Proxmox to the cluster
1. Install Proxmox and give it an IP in 172.31.80.x.
2. Create the bridges san, migration and vmNet like in step 3.2.
3. On Proxmox 1: Cluster > Join Information > Copy Information.
4. On the new node: Cluster > Join Cluster, paste, type the root password and the migration IP.
### 6.2 Migrating a VM
1. Right-click on the VM > **Migrate**.
2. Target node: the other Proxmox.
3. Target storage: **lvm-san**. This is important, if we keep the local storage Proxmox copies the whole disk.
4. Wait for "TASK OK" and check that the VM is still running and has network.
### 6.3 Checking that everything works
- Cluster: `pvecm status` must say 2 nodes and Quorate.
- Storage: in the tree, san-iscsi and lvm-san must be visible under both nodes.
- Network: the two Proxmox must ping each other on 10.250.0.x and 10.250.1.x.
### 6.4 Restarting after a shutdown
Same order as lab 1: first the firewall (pfSense), then the hypervisors, then the VMs. With a cluster of 2 nodes, we start both Proxmox, because with only one node the cluster has no quorum and some actions are blocked.
 
---
 
## 7. Conclusion
 
We now have a cluster of two Proxmox with a shared storage. We learned the difference between local storage and a SAN, how iSCSI and LVM work together, and why a cluster needs its own network (migration) and why the MTU 9000 is used on the san network. The thing that we found the most stressful was creating the cluster, because we cannot go back after.
 
---
 
## 8. Source
 
EPHEC, Network administration: Lab courses, Lab 2 Clustering and SAN
 

