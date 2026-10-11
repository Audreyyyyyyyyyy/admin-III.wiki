# Lab 1: Installation and Discovery of the Proxmox Hypervisor (Group 19)

**Students who participated in this lab:**

- Audrey Ravalison
- Brian Marchal

**Group:** 19 | **Date:** 08/10/2026
**Use of generative AI:** spelling correction and rewording

---

## Table of contents

1. [Introduction](#1-introduction)
2. [Current state of the infrastructure](#2-current-state-of-the-infrastructure)
3. [Procedures](#3-procedures)
4. [Final tests and validation](#4-final-tests-and-validation)
5. [Problems encountered](#5-problems-encountered)
6. [Management procedures](#6-management-procedures)
7. [Conclusion](#7-conclusion)
8. [Bibliography](#8-bibliography)

---

## 1. Introduction

In this lab we started to build a small company network on virtual machines. We installed a pfSense firewall (used as a router for now), a Proxmox hypervisor and a Debian VM. The goal is that the Debian VM can reach the Internet through the firewall [1].

Our group number is 19, so we used these values from the lab:

| Item | Value |
|---|---|
| VLAN ID (GID0) | 190 |
| VM subnet (10.GID.0.0/24) | 10.19.0.0/24 |
| pfSense WAN (172.31.90.GID) | 172.31.90.19 |
| pfSense LAN (172.31.80.2GID) | 172.31.80.219 |
| Proxmox management IP (172.31.80.GID) | 172.31.80.19 |
| Jump server (groups 16 to 20) | 193.190.65.82:33894 |
## 2. Current state of the infrastructure

### 2.1 Network zones

- **stuWan**: connection to the Internet.
- **stuMgm**: management network, used to reach the firewall and the hypervisor.
- **stuVmNet**: network of the VMs. It is shared between all groups, so we use our own VLAN (190).

### 2.2 Addressing plan

**pfSense (fwns1901)**
- WAN (`vtnet0`): `172.31.90.19/24`, gateway `172.31.90.254`.
- LAN (`vtnet1`): `172.31.80.219/24`, no gateway. This is the management network.
- OPT1 (`vtnet2`): no IP, it carries the VLAN.
- OPT2 (`vtnet2.190`): `10.19.0.254/24`. This is the gateway of the VMs.

**Proxmox (hyps1901)**
- Management interface (`nic0`): `172.31.80.19/24`, gateway `172.31.80.254`, FQDN `hyps1901.lab.ephec-ti.be`.
- Bridge `vmnets`: no IP, VLAN aware.

**Debian VM**
- Interface `ens18`: IP given by DHCP (10.19.0.50 to 10.19.0.100), gateway `10.19.0.254`, VLAN tag 190.

### 2.3 What is in place

- **pfSense**: the WAN and the LAN have their static IP (Figure 3). VLAN 190 is created on `vtnet2` and the interface OPT2 has the address `10.19.0.254/24` (Figures 4 to 6). There is an "allow any/any" rule on OPT2 (Figure 7) and a Kea DHCP server with the pool 10.19.0.50 to 10.19.0.100 (Figure 10).
- **Proxmox**: installed on the disk `/dev/vda` with the management IP `172.31.80.19/24` (Figures 12 and 13). We created a ZFS volume (Figure 15) and the bridge `vmnets`.
- **Debian VM**: it gets the address `10.19.0.50/24` by DHCP and can reach the Internet (Figure 18).

---

## 3. Procedures


### 3.0 Prerequisites

- Our group number (GID = 19) and our account `stu19` on the common hypervisor [1].
- Access to the EPHEC network, or to the VDI if we work from home [1].
- The MAC address of each network card of the firewall VM and of the hypervisor VM.

| Item | Our value |
|---|---|
| Group number (GID) | 19 |
| VLAN ID (GID0) | 190 |
| VM subnet (10.GID.0.0/24) | 10.19.0.0/24 |
| Jump server (groups 16 to 20) | 193.190.65.82:33894 |

### 3.1 Connecting to the school Proxmox

1. Open `https://hyp-01.lab.ephec-ti.be` (link given in the lab PDF).
2. Log in with `stu19` and the password. Choose the realm **Proxmox VE authentication server**.
3. Change the default password right away.
4. Open the **Hardware** tab of the firewall VM and of the hypervisor VM, and write down the MAC address of each network card with its network (stuWan, stuMgm, stuVmNet).



**Check:** we see exactly three VMs (one firewall and two hypervisors).


**Possible problems:**

- If the login fails, the realm is probably wrong. We have to select **Proxmox VE authentication server**.
- If we see more than three VMs, or none, we are probably not logged in with our own account. We have to use `stu19`.

### 3.2 Installing pfSense

1. Start the firewall VM and open the **Console** tab.
2. Start the installation of **pfSense CE** and follow the installer until the end.
3. Choose as WAN the interface connected to **stuWan** (check the MAC address from step 3.1).
4. Reboot. The pfSense configuration menu appears.

### 3.3 Assigning the interfaces and the IP addresses

**Goal:** tell pfSense which network card does what, and give a static IP to the WAN and the LAN. **We do not enable DHCP on these two interfaces**, because they are shared with other groups.

**Assignment:** `vtnet0` is the **WAN**, `vtnet1` is the **LAN** (it is actually the management network) and `vtnet2` is **OPT1** (VM network).

**WAN IP (menu option 2, interface 1):**

1. For the IPv4 address of the WAN, we answered **n** when pfSense asked if we wanted to use DHCP.
2. IPv4 address: `172.31.90.19/24`.
3. Upstream gateway: `172.31.90.254`.
4. We answered **y** when pfSense asked if this gateway should be the default gateway.
5. For IPv6, we answered **n** to DHCP6 and we left the IPv6 address empty.

<img width="622" height="355" alt="image" src="https://github.com/user-attachments/assets/0679ae17-f854-4aa1-b3d5-965dc572a532" />

*Figure 2: Configuration of the WAN interface in the pfSense console.*
**What to look at:** the address `172.31.90.19/24` was accepted. The first gateway we typed (`172.31.90.254/24`) was refused with "not an IPv4 IP address!". We typed it again without the mask and it worked.

**LAN IP (menu option 2, interface 2):** same procedure, with the address `172.31.80.219/24`, no gateway, no IPv6, and **no DHCP server**.


<img width="612" height="347" alt="Screenshot 2026-10-08 085748" src="https://github.com/user-attachments/assets/04f836c8-23e7-40f6-b832-0cf5e6c6c3b6" />


*Figure 3: pfSense menu after the configuration. The WAN (`vtnet0`) has `172.31.90.19/24` and the LAN (`vtnet1`) has `172.31.80.219/24`. OPT1 (`vtnet2`) has no IP for now. At the top, pfSense gives the address of its web page: `https://172.31.80.219/`.*

**Check:** the menu shows the two IP addresses.

**Possible problems:**

- If pfSense says "not an IPv4 IP address!", the gateway was probably typed with the mask (`/24`). It has to be typed alone, so we typed `172.31.90.254`. This is what happened to us (Figure 2).
- If there is no Internet on pfSense later, the WAN and the LAN may be swapped. We can redo option **1) Assign Interfaces** and compare the MAC addresses.
- If we answered "y" to DHCP by mistake, we redo option **2** for this interface and answer **n**.

### 3.4 Accessing the pfSense web interface

The management network is private, so we use the **jump server**.

1. From an EPHEC computer (or the VDI), open **Remote Desktop Connection**.
2. Enter `193.190.65.82:33894` (groups 16 to 20) and log in with our personal credentials.
3. On the jump server, open a browser and go to `https://172.31.80.219`.
4. Log in to pfSense and change the default password.


**Check:** we see the pfSense dashboard.

**Possible problems:**

- If the page does not load, we are probably on our own PC and not on the jump server. We have to open the browser inside the Remote Desktop session.
- If the browser shows a certificate warning, it is normal because pfSense uses a self-signed certificate. We click "Advanced", then "Continue".
- If the Remote Desktop connection does not work, the port is probably wrong. Groups 16 to 20 use port `33894`.

### 3.5 Creating the VLAN for the VMs

**Goal:** the VM network is shared between all groups. A VLAN keeps our traffic separate from the others [3].

1. Go to **Interfaces > Assignments > VLANs** and click **Add**.
2. **Parent Interface:** `vtnet2` (OPT1).
3. **VLAN Tag Type:** keep the default **C-Tag (0x8100)**, the standard 802.1Q tag.
4. **VLAN Tag:** `190` (VLAN ID = GID0).
5. **Description:** `vlangroupe19`. Click **Save**.


<img width="742" height="487" alt="Screenshot 2026-10-08 141909" src="https://github.com/user-attachments/assets/b1968920-3428-46bc-beee-c1d5a68f9ef7" />

*Figure 4: Creation of VLAN 190 on `vtnet2`.*
**What to look at:** the parent interface is `vtnet2` (opt1), the tag type is the default C-Tag, and the VLAN tag is 190.

6. Go to **Interfaces > Assignments**, select the VLAN in "Available network ports" and click **Add**. A new interface **OPT2** (`vtnet2.190`) appears.
7. Click **OPT2** and configure it: tick **Enable interface**, IPv4 Configuration Type **Static IPv4**, IPv6 **None**, IPv4 address `10.19.0.254` / `24`, upstream gateway **None**.
8. Click **Save**, then **Apply Changes**.


<img width="798" height="810" alt="Screenshot 2026-10-08 142044" src="https://github.com/user-attachments/assets/74552576-416a-4911-be1d-84e260bc76f4" />


*Figure 5: OPT2 configured with the address `10.19.0.0/24`.*
**What to look at:** the address field contains `10.19.0.0`. This is the network address of the subnet, and pfSense refuses it.


<img width="802" height="872" alt="Screenshot 2026-10-08 142155" src="https://github.com/user-attachments/assets/571e794e-ceb5-4b6d-b969-d44d33a31fc8" />

*Figure 6: pfSense error "This IPv4 address is the network address and cannot be used".*
**What to look at:** the red banner is the error from the first try. The field now contains `10.19.0.254`, the correct address (the last usable address, used as the gateway of the VMs), which we saved.

**Check:** in **Status > Interfaces**, OPT2 is "up" with the IP `10.19.0.254`.

**Possible problems:**

- If pfSense says "This IPv4 address is the network address and cannot be used", we typed the address of the subnet (`10.19.0.0`) instead of a host address. We used `10.19.0.254`. This is what happened to us (Figures 5 and 6).
- If the interface stays "down", "Enable interface" is probably not ticked. We tick it, then click **Save** and **Apply Changes**.
- If the VLAN is on the wrong network card, the parent interface is wrong. It has to be `vtnet2`.
- If a change seems ignored, we probably forgot to click **Apply Changes**. We click it and wait a few seconds.

### 3.6 Firewall rule

**Goal:** by default pfSense blocks the traffic on a new interface. This rule lets the traffic of our VM network go to the other interfaces, especially to the WAN for Internet access [1].

1. Go to **Firewall > Rules** and select the tab **OPT2**.
2. Click **Add** and create a rule: Action **Pass**, Protocol **Any**, Source **Any**, Destination **Any**. Description: `fireWall vlan190`.
3. Click **Save**, then **Apply Changes**.


<img width="802" height="272" alt="Screenshot 2026-10-08 142612" src="https://github.com/user-attachments/assets/c7c7d292-9587-406b-9a01-292beff2e17a" />

*Figure 7: Allow any/any rule on OPT2.*
**What to look at:** the rule (IPv4, source `*`, destination `*`) is listed under the tab **OPT2**, and the green banner confirms that the changes were applied.

**Check:** the rule appears under **Firewall > Rules > OPT2**.

**Possible problem:**

- If the VMs cannot reach the Internet later, the rule may be missing or on the wrong interface. We have to create it under the **OPT2** tab, and not under WAN or LAN.

### 3.7 DHCP server for the VMs

**Goal:** give an IP address automatically to our VMs.

1. Go to **Services > DHCP Server** and select the tab **OPT2**.
2. Tick **Enable DHCP server on OPT2 interface**.
3. Address pool range: from `10.19.0.50` to `10.19.0.100`. Click **Save**.


<img width="816" height="607" alt="Screenshot 2026-10-08 142901" src="https://github.com/user-attachments/assets/6ac09afc-da5b-479e-a472-01553dd5a2c6" />

*Figure 8: DHCP server on OPT2 (ISC DHCP).*
**What to look at:** DHCP is enabled on OPT2, the subnet is `10.19.0.0/24` and the pool is `10.19.0.50` to `10.19.0.100`. The yellow banner at the top says that ISC DHCP is at end-of-life.

Because of this warning, we switched to the newer backend **Kea DHCP**: **System > Advanced > Networking**, "Server Backend" = **Kea DHCP**, then **Save** [4].


<img width="710" height="217" alt="Screenshot 2026-10-08 142940" src="https://github.com/user-attachments/assets/2f1c1c49-0f35-478d-8caa-4575da748a8d" />


*Figure 9: Server backend changed to Kea DHCP.*
**What to look at:** the radio button **Kea DHCP** is selected and the green banner confirms the change.

After the switch, the DHCP server on OPT2 was disabled, so we ticked **Enable** again and entered the pool again.


<img width="732" height="757" alt="Screenshot 2026-10-08 143504" src="https://github.com/user-attachments/assets/54979356-11ff-4b94-a965-4233979ee246" />


*Figure 10: Final DHCP configuration on OPT2 (Kea).*
**What to look at:** "DHCP Backend" is Kea, **Enable** is ticked, and the pool is `10.19.0.50` to `10.19.0.100`.

**Check:** later, **Status > DHCP Leases** shows our VM.

**Possible problems:**

- After we changed the backend to Kea, the DHCP server on OPT2 was disabled. We ticked **Enable** again and typed the pool again. This is what happened to us (Figure 10).
- If the VM gets no IP, DHCP may not be enabled on OPT2, or the VM may have the wrong VLAN tag. We check both (the tag must be 190).
- If DHCP is enabled on the LAN or the WAN by mistake, we disable it right away, because these networks are shared with other groups.

### 3.8 pfSense validation

From the pfSense console, we use option **7) Ping host** with `www.google.com`.


<img width="722" height="795" alt="Screenshot 2026-10-08 144641" src="https://github.com/user-attachments/assets/2d38f634-ab90-4a82-ac40-8a17c6bd48b1" />


*Figure 11: Ping from the pfSense console to www.google.com.*
**What to look at:** the replies come from `142.251.154.119` and "3 packets transmitted, 3 packets received". The name was resolved, so the firewall has Internet access **and** DNS.

**Check:** the ping answers.

**Possible problems:**

- If `8.8.8.8` answers but not `www.google.com`, it is a DNS problem. 
- If nothing answers, the WAN IP, the gateway or the interface assignment may be wrong. We check step 3.3.

### 3.9 Installing Proxmox

1. On the common hypervisor, start the VM `hyp1901`.
2. Choose the installation with the graphical interface.
3. Select the 8 GB disk.
4. On the management network page, choose the interface connected to **stuMgm** (check the MAC address) and enter:
   - IP: `172.31.80.19/24`
   - Gateway: `172.31.80.254`
   - DNS: `172.31.80.254`
   - FQDN: `hyps1901.lab.ephec-ti.be`
5. Ignore the low space warning [1].

<img width="1020" height="786" alt="Screenshot 2026-10-08 150349" src="https://github.com/user-attachments/assets/e61d862a-8ad9-4922-b80d-cff47d7e3b2b" />

*Figure 12: Management network page of the Proxmox installer.*
**What to look at:** the interface is `nic0` (MAC `bc:24:11:57:1c:b3`), the FQDN is `hyps1901.lab.ephec-ti.be`, and the address is `172.31.80.19/24` with gateway and DNS `172.31.80.254`.


<img width="1062" height="847" alt="Screenshot 2026-10-08 150437" src="https://github.com/user-attachments/assets/1c424637-7490-4bbf-b902-8aad2a93a63f" />

*Figure 13: Summary page before the installation.*
**What to look at:** the disk is `/dev/vda`, the country is Belgium, the keymap is `fr-be`, the management interface is `nic0` and the network values are the same as in Figure 12.

6. Click **Install**. The machine reboots automatically.


<img width="746" height="196" alt="Screenshot 2026-10-08 151253" src="https://github.com/user-attachments/assets/0c002ddf-631d-4c1a-b2e5-03070a1ab28b" />


*Figure 14: Login prompt of the new hypervisor.*
**What to look at:** the prompt shows `hyps1901`. The installation worked and we can log in as `root`.

**Check:** the Proxmox login page opens at `https://172.31.80.19:8006` from the jump server.

**Possible problems:**

- If we cannot reach Proxmox after the installation, we probably chose the wrong network card. We compare the MAC address with the one from step 3.1, then we reinstall or edit `/etc/network/interfaces` .
- If we chose the wrong disk, we have to reinstall, because the lab requires the 8 GB disk.

### 3.10 Configuring Proxmox

From the jump server, we open `https://172.31.80.19:8006` (port 8006 is the Proxmox GUI) [1]. We do not confuse this GUI with the common hypervisor.

**a) Linux bridge `vmnets`**

1. Select the node, go to **System > Network > Create > Linux Bridge**.
2. Name: `vmnets`. No IP. Tick **VLAN aware**.
3. Bridge ports: the physical interface connected to **stuVmNet**.
4. Click **Create**, then **Apply Configuration**.

<!-- TODO: add screenshot of the vmnets bridge -->

**b) ZFS volume**

1. Go to **Disks > ZFS > Create: ZFS**.
2. Choose **RAID 1 (Mirror)** with the two available disks.


<img width="1061" height="900" alt="Screenshot 2026-10-08 153611" src="https://github.com/user-attachments/assets/34672826-7e56-4f88-9997-efdf1ab77a53" />


*Figure 15: Disks > ZFS on the node `hyps1901`.*
**What to look at:** the pool named `ZFS` exists (size 16.64 GB, all free). The task log at the bottom shows "ZFS Storage ZFS - Create". If one disk fails, the data stays on the other one [5].

**c) Debian ISO**

1. Go to **local > ISO Images > Download from URL**.
2. Enter the URL of the Debian netinst ISO given in the lab [1][6] and click **Download**.


<img width="1055" height="947" alt="Screenshot 2026-10-08 154148" src="https://github.com/user-attachments/assets/b6f901d0-3f51-4af7-8953-8b9f72ab80ac" />


*Figure 16: "Download from URL" window for the Debian netinst ISO.*
**What to look at:** the URL ends with `debian-13.1.0-amd64-netinst.iso` and the file name field is filled in.

This step gave us an error, explained in section 5.

**Check:** the bridge `vmnets` is "active", the ZFS pool is "ONLINE", and the ISO is in **local**.

**Possible problems:**

- If the VMs have no network later, the bridge `vmnets` may not be VLAN aware, or it may have the wrong port. We edit the bridge and check both. We also have to click **Apply Configuration**, otherwise nothing changes.
- If the ISO download fails with "404 Not Found", the file name does not exist anymore on the Debian server. This is what happened to us (Figure 17 and section 5).
- If the ZFS volume cannot be created, the disks may already be in use. We have to select the two free disks and not the system disk.

### 3.11 Validating the VLAN configuration

1. Go to **Network > Create > Linux VLAN**. Name: `vmnets.190`. IP: `10.19.0.253/24`. Click **Apply Configuration**.
2. In the Proxmox shell, run `ping 10.19.0.254`.
3. **Remove the IP** from `vmnets.190` afterwards. An IP on a non-management network exposes the hypervisor [1].

<!-- TODO: add screenshot of the ping to 10.19.0.254 -->

**Check:** `ping 10.19.0.254` answers, then the IP is removed.

### 3.12 Creating the Debian VM

1. Click **Create VM**.
2. **OS**: select the Debian ISO.
3. **Disks**: 8 GB, Bus/Device **VirtIO Block**.
4. **Network**: bridge `vmnets`, **VLAN tag 190**, **Firewall disabled**.
5. Keep the default values for the rest. Start the VM and install Debian.

<!-- TODO: add screenshots of the VM settings and of `ip a` / ping in the VM -->

**Check:** `ip a` in the VM shows an address in `10.19.0.50` to `10.19.0.100`.

**Possible problem:**

- If the Debian installer says "no network" or cannot get an IP, we check the VLAN tag (it must be 190), the firewall option of the VM (it must be disabled) and the DHCP server on OPT2.

---

## 4. Final tests and validation

| Test | Expected result | Result |
|---|---|---|
| Access pfSense from the jump server | OK | OK |
| `ping www.google.com` from pfSense | OK | OK (Figure 11) |
| `ping 10.19.0.254` from Proxmox | OK | *(to confirm)* |
| Debian VM gets an IP by DHCP (`ip a`) | IP in 10.19.0.50 to 100 | *(to confirm)* |
| `ping www.google.com` from the Debian VM | OK | *(to confirm)* |


<img width="986" height="720" alt="Screenshot 2026-10-08 164832" src="https://github.com/user-attachments/assets/8fcf06ad-c00a-4163-909e-73c7319253ec" />



*The interface `ens18` has the address `10.19.0.50/24`, marked `dynamic`, so it comes from our DHCP server. The ping to `8.8.8.8` gets replies, so the VM reaches the Internet through VLAN 190, pfSense and the WAN.*


---


## 5. Problems we had

### Problem 1: error on the WAN gateway (Figure 2)

When we typed the gateway of the WAN, pfSense said "not an IPv4 IP address!". We had written `172.31.90.254/24`, but the gateway must be written without `/24`. We typed `172.31.90.254` and it worked.

### Problem 2: error on the OPT2 address (Figures 5 and 6)

On OPT2 we typed `10.19.0.0/24` and pfSense said "This IPv4 address is the network address and cannot be used". `10.19.0.0` is the name of the whole network, not an address for a machine. We used `10.19.0.254` instead, which is the gateway of our VMs.

### Problem 3: ISC DHCP warning (Figures 8 to 10)

After we set up the DHCP server, a yellow banner said that ISC DHCP is at end-of-life. We changed the DHCP backend to Kea (Figure 9). Then the DHCP server on OPT2 was off, so we ticked **Enable** again and typed the pool again (Figure 10).

### Problem 4: 404 error on the Debian ISO (Figure 17)

We tried to download the ISO with `wget` in the Proxmox shell, but the server answered "404 Not Found". This means that the file name from the lab was not found on the Debian server, so the problem was not our Internet connection. *(Write here what you did to solve it.)*

<img width="1055" height="947" alt="Screenshot 2026-10-08 154148" src="https://github.com/user-attachments/assets/7e73bc5d-74fc-4da1-9826-0af7b3d2ad05" />

*Figure 17: `wget` in the Proxmox shell. The server answers "404 Not Found" for the file name of the lab.*


<img width="727" height="277" alt="Screenshot 2026-10-08 160140" src="https://github.com/user-attachments/assets/4bc143f9-4c97-4bdd-8484-92d223e560d8" />


*Figure 17: Download test from the Proxmox shell with `wget`.*
**What to look at:** the server answers "404 Not Found" for the file name given in the lab, so the file name itself is the problem and not the Internet connection (the connection to `cdimage.debian.org` is established).

---

## 6. Management procedures

### 6.1 Backing up the pfSense configuration

1. Go to **Diagnostics > Backup & Restore**.
2. Click **Download configuration as XML**.
3. Store the file outside the VM. To restore, use the **Restore** section of the same page [7].

### 6.2 Adding a new VM to the network

1. In Proxmox, click **Create VM**.
2. Network: bridge `vmnets`, **VLAN tag 190**, firewall disabled.
3. After boot, check with `ip a` that the VM received an address in `10.19.0.50` to `10.19.0.100`.

### 6.3 Checking that everything works

- **pfSense interfaces:** in **Status > Interfaces**, the WAN, the LAN and OPT2 must be "up".
- **DHCP:** in **Status > DHCP Leases**, each VM must have an address.
- **ZFS volume:** in Proxmox, in **Disks > ZFS**, the health must be "ONLINE".
- **Internet from a VM:** `ping 8.8.8.8` must get replies.

### 6.4 Restarting after a shutdown

Start the firewall first, then the hypervisor, then the VMs. Without the firewall, the VMs get no DHCP address and no Internet.

---

## 7. Conclusion

We now have a working firewall, a Proxmox hypervisor, and a Debian VM isolated in its own VLAN. We learned how to use VLANs to separate the traffic of several groups on a shared network, how to read pfSense error messages, and how a Linux bridge connects VMs to the physical network.

---

## 8. Bibliography

[1] EPHEC, *Network administration: Lab courses, Installation and discovery of the Proxmox hypervisor* [course document], 2025.

[2] Proxmox Server Solutions GmbH, "Network Configuration," *Proxmox VE Wiki*. [Online]. Available: https://pve.proxmox.com/wiki/Network_Configuration (accessed DD/MM/YYYY).

[3] Netgate, "VLAN Configuration," *pfSense Documentation*. [Online]. Available: https://docs.netgate.com/pfsense/en/latest/vlan/index.html (accessed DD/MM/YYYY).

[4] Netgate, "DHCP Server," *pfSense Documentation*. [Online]. Available: https://docs.netgate.com/pfsense/en/latest/services/dhcp/index.html (accessed DD/MM/YYYY).

[5] Proxmox Server Solutions GmbH, "ZFS on Linux," *Proxmox VE Wiki*. [Online]. Available: https://pve.proxmox.com/wiki/ZFS_on_Linux (accessed DD/MM/YYYY).

[6] Debian Project, "Debian on CD / netinst images." [Online]. Available: https://www.debian.org/distrib/netinst (accessed DD/MM/YYYY).

[7] Netgate, "Backup and Restore," *pfSense Documentation*. [Online]. Available: https://docs.netgate.com/pfsense/en/latest/backup/index.html (accessed DD/MM/YYYY).
