
# Lab 2: Clustering and SAN 
 
Students who participated in this lab:
- Audrey Ravalison
- Brian Marchal
Group: 19 | Date: 08/11/2026
Use of generative AI: spelling correction and rewording
 
## 1. Introduction
 
In this lab we installed a second Proxmox, we put the two Proxmox in a **cluster**, and we added a **SAN** (shared storage with iSCSI). With a SAN both Proxmox see the same disk, so we can move a VM from one to the other without copying its whole disk.
 
Our values: cluster `cluster-19`, Proxmox 1 = hyps1901 (172.31.80.19), Proxmox 2 = hyps1902 (172.31.80.119, so +100), iSCSI portal 10.250.0.204 (our VMs run on hyp-04).
 
## 2. Procedures
 
### 2.1 Table of the network interfaces
On each Proxmox we opened the Shell and typed `ip -br link` to see the name and the MAC of each card. Then we went to the Network page of the node to see which bridge is linked to which card.
 
| Proxmox | MAC address | Name in Linux | Bridge in Proxmox |
|---|---|---|---|
| hyps1901 | bc:24:11:57:1c:b3 | nic0 | vmbr0 |
| hyps1901 | bc:24:11:df:6a:bb | nic1 | vmnets |
| hyps1901 | bc:24:11:3a:68:31 | nic2 | migration |
| hyps1901 | bc:24:11:33:59:18 | nic3 | san |
| hyps1902 | bc:24:11:41:40:9d | nic0 | vmbr0 |
| hyps1902 | bc:24:11:76:c3:8e | nic1 | vmnets |
| hyps1902 | bc:24:11:77:3e:11 | nic2 | migration |
| hyps1902 | bc:24:11:ef:df:1b | nic3 | san |
 
### 2.2 Creating the 3 bridges
On each Proxmox we went to the Network page of the node and created the three Linux Bridges with the values of the table below. At the end we clicked on **Apply Configuration**.
 
| Bridge | IP (Proxmox 1 / Proxmox 2) | Options |
|---|---|---|
| san | 10.250.0.19/24 / 10.250.0.119/24 | card of stuSan, MTU 9000 |
| migration | 10.250.1.19/24 / 10.250.1.119/24 | card of stuMig |
| vmNet | no IP | card of stuVmNet, VLAN aware |
 
<img src="https://github.com/user-attachments/assets/a45210c4-44b2-4fd0-b7a5-e212f7e1ac0f" alt="Figure 4" width="600">
 
*Figure 1: Creation of the bridge migration. The bridge san already exists and the MTU 9000 is in the pending changes.*
 
To check, we pinged the second Proxmox on both networks.
 
<img src="https://github.com/user-attachments/assets/9f14d832-9b3e-4ac9-ba85-e50618e4687c" alt="Figure 4" width="600">
 
*Figure 2: Ping from hyps1901 to 10.250.1.119 and 10.250.0.119. 0% packet loss, so the bridges work.*
 
### 2.3 Creating the cluster
We did this only on Proxmox 1, and we checked everything before clicking because we cannot undo it. In the Cluster page of the Datacenter, we clicked on Create Cluster and called it `cluster-19`. For the link 0 we chose the IP of the bridge migration (10.250.1.19). Then we clicked on Join Information and copied it.
 
<img src="https://github.com/user-attachments/assets/e0291299-c58c-43ed-8ec9-3f95da94a9ec" alt="Figure 4" width="600"> 
 
*Figure 3: Creation of the cluster cluster-19 on 10.250.1.19.*
 
### 2.4 Joining the cluster
On Proxmox 2, in the Cluster page of the Datacenter, we clicked on Join Cluster. We pasted the information, typed the root password of Proxmox 1 and used 10.250.1.119 as link 0. After that, in the Options of the Datacenter, we changed the Migration Settings to use the network 10.250.1.0/24 for the migrations.
 
<img src="https://github.com/user-attachments/assets/e0291299-c58c-43ed-8ec9-3f95da94a9ec" alt="Figure 4" width="600"> 
 
*Figure 4: `pvecm status`. The cluster has 2 nodes and says "Quorate", so it works.*
 
### 2.5 SAN and shared LVM
In the Storage page of the Datacenter, we clicked on Add and chose iSCSI. We named it `san-iscsi`, we used the portal `10.250.0.204` and we chose the target ending with `group19`, we took care to choose our group. Nodes stays on All and we did not tick "Use LUNs directly".
 
<img width="798" height="305" alt="image" src="https://github.com/user-attachments/assets/978a7546-308c-4c72-a295-07bc340df5fe" />
 
*Figure 5: Add iSCSI with the target of group 19.*
 
Then, in the same Storage page, we clicked on Add again and chose LVM. The base storage is `san-iscsi`, the base volume is the one of our group, and we ticked **Shared**. Nodes stays on All.
 
## 3. Final tests and validation
 
- The two Proxmox ping each other on san and on migration (Figure 2).
- `pvecm status` shows 2 nodes and Quorate (Figure 4).
- The 2 Debian VMs ping each other, we migrated one to the other Proxmox with the new LVM as storage, and they still ping each other.
## 4. Problems we had
 
- At the beginning we could not reach 172.31.80.19 because we were on the VDI and not inside the jump server. We connected to the jump with Remote Desktop and used the browser there.
- The task list shows an error "Update package database". Proxmox uses the paid repositories and we have no subscription. We did not need it for the lab.
## 5. Conclusion
 
We now have a cluster of two Proxmox with a shared storage. We learned why a SAN is useful and how iSCSI and LVM work together. The most stressful part was creating the cluster, because we cannot go back after.
 
