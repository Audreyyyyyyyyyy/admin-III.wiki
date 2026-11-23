# Lab 3: Active Directory (Group 19)

Students who participated in this lab:

- Audrey Ravalison
- Brian Marchal

Group: 19 | Date: 23/11/2026 | Use of generative AI: *[to be completed by the group]*

> **Status of this page: work in progress.** Every step has a status: ✅ done, 🔄 in progress, ⏳ not done yet.
> The steps marked ⏳ describe what we are going to do. They will be rewritten in the past tense, with figures, when we have done them.

## Table of contents

1. Introduction
2. Current state of the infrastructure
3. Procedures
4. Final tests and validation
5. Problems encountered
6. Management procedures
7. Conclusion
8. Source

## 1. Introduction

In this third lab we explore the Active Directory service. On the Proxmox cluster built in labs 1 and 2, we deploy two Windows Server 2025 VMs: one is the Domain Controller (DC) of the domain `grp19.lab`, the other is a client workstation in a different subnet. Then we manage the directory with the ADUC console and we apply Group Policies (GPO).

We keep the values of the previous labs:

| Item | Value |
|---|---|
| VLAN ID (GID0) | 190 |
| VM subnet of the server (10.GID.0.0/24) | 10.19.0.0/24 |
| Gateway of the server subnet (pfSense OPT2) | 10.19.0.254 |
| Subnet of the client (planned) | 10.19.1.0/24, VLAN 191, gateway 10.19.1.254 ⏳ |
| Domain name (TLD .lab) | grp19.lab (NetBIOS name: GRP19) |
| IP of the Domain Controller | 10.19.0.10/24 (outside the DHCP pool 10.19.0.50 to 10.19.0.100) |
| Hypervisors (cluster of lab 2) | hyps1901 and hyps1902 |
| Jump server (groups 16 to 20) | 193.190.65.82:33894 |

### Progress overview

| Step | Status |
|---|---|
| 3.1 Storage modification on the hypervisors | ✅ |
| 3.2 Downloading the ISO files | ✅ |
| 3.3 Creating the server VM | ✅ |
| 3.4 Installing Windows Server 2025 | ✅ |
| 3.5 Basic configuration of the server (name, time zone, IP) | 🔄 (gateway to correct) |
| 3.6 Roles and promotion to Domain Controller | 🔄 (AD DS and DNS running, DHCP and File Server to check) |
| 3.7 Checking the installation with dcdiag | 🔄 |
| 3.8 Exploring the DNS and DHCP consoles | ⏳ |
| 3.9 Managing AD with ADUC (OUs, user, group) | ⏳ |
| 3.10 Preparing the second subnet (pfSense and Proxmox) | ⏳ |
| 3.11 Creating and installing the client VM | ⏳ |
| 3.12 Joining the client to the domain | ⏳ |
| 3.13 Group Policies (NTP, password complexity, RDP) | ⏳ |
| 3.14 Answers to the questions | ⏳ |

## 2. Current state of the infrastructure

### 2.1 Network zones

- **stuWan**: connection to the Internet.
- **stuMgm**: management network, used to reach the firewall and the hypervisors.
- **stuVmNet**: network of the VMs, shared between all groups. We use our own VLAN (190). For the client we plan to use a second VLAN (191), so that the two Windows VMs are in separate subnets, as required by the lab.

### 2.2 Addressing plan

**pfSense (fwns1901)**

- WAN (vtnet0): 172.31.90.19/24, gateway 172.31.90.254.
- LAN (vtnet1): 172.31.80.219/24, management network.
- OPT2 (vtnet2.190): 10.19.0.254/24. This is the gateway of the server subnet. Kea DHCP gives 10.19.0.50 to 10.19.0.100.
- OPT3 (vtnet2.191): 10.19.1.254/24, gateway of the client subnet ⏳ (not created yet).

**Proxmox cluster**

- hyps1901: management IP 172.31.80.19/24. The bridge `vmnets` has no IP and is VLAN aware.
- Disks of the VMs: shared LVM storage on the iSCSI SAN (lab 2).
- ISO files: a directory storage with the content type "ISO image" (created in step 3.1).

**Windows VMs**

| VM | Role | Node | Network | IP | Status |
|---|---|---|---|---|---|
| G19-DC01 | Domain Controller, DNS, DHCP, File Server | hyps1901 | vmnets, VLAN 190 | 10.19.0.10/24, gateway 10.19.0.254, DNS = itself | ✅ created, 🔄 being configured |
| G19-CLIENT01 | Client workstation | hyps1901 | vmnets, VLAN 191 | 10.19.1.10/24, gateway 10.19.1.254, DNS 10.19.0.10 | ⏳ |

### 2.3 What is in place and what is not

**In place**

- The storage for the ISO files (directory) and the ISO files of Windows Server 2025 and of the VirtIO drivers.
- The server VM, with Windows Server 2025 and the VirtIO drivers installed.
- The AD DS and DNS services of the Domain Controller are running (`DNS`, `NTDS` and `Netlogon` are all "Running").

**Not done yet**

- Correction of the network of the server (gateway, check of the bridge and of the VLAN tag) and a clean `dcdiag /test:DNS`.
- Check of the DHCP and File Server roles, and exploration of the consoles.
- The OUs, the user and the group `Students` in ADUC.
- The second subnet (VLAN 191 on pfSense), the client VM and its join to the domain.
- The three GPOs and the answers to the questions.

## 3. Procedures

### 3.0 Prerequisites

| Item | Our value |
|---|---|
| Group number (GID) | 19 |
| VLAN ID (GID0) | 190 |
| Domain | grp19.lab |
| ISO of Windows Server 2025 | link given in the lab handout (footnote 2) |
| ISO of the VirtIO drivers | https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso |

We also read the Active Directory presentation document of Mr. Batugowski (Moodle).

### 3.1 Storage modification on the hypervisors ✅

Goal: free the local disks used by ZFS in lab 1, and get a place for large ISO files.

1. Move the disks of our two Linux VMs to the shared LVM storage: VM > Hardware > Hard Disk > Disk Action > Move Storage. Nothing must stay on the local ZFS pool.
2. Datacenter > Storage: select the ZFS storage and click Remove.
3. On each hypervisor: node > Disks > ZFS, select the pool, then More > Destroy. We do not touch `rpool`, which contains Proxmox.
4. On each hypervisor: node > Disks > Directory > Create: Directory. We select the freed disk, file system ext4, and the same name on both nodes. We untick "Add Storage".
5. Datacenter > Storage > Add > Directory: directory `/mnt/pve/<name>`, Content: **ISO image**, not shared.

Check: the new storage is active on both nodes and has an "ISO Images" tab.

Possible problems:

- If Destroy is greyed out, the ZFS storage entry still exists in Datacenter > Storage. We remove it first.
- If the freed disk is not listed when we create the directory, we wipe it first (Disks > select the disk > Wipe Disk).
- If the tab "ISO Images" is missing, the content type "ISO image" was not ticked. We edit the storage and add it.

### 3.2 Downloading the ISO files ✅

On hyps1901: select the directory storage > ISO Images > Download from URL. We enter the URL, click Query URL, then Download.

1. VirtIO drivers: the `virtio-win.iso` link of section 3.0 (about 600 MB).
2. Windows Server 2025: the link given by the school (several GB).

Check: the task ends with "TASK OK" and the ISO of Windows is several GB large.

Possible problem: if the ISO is much smaller than expected, the download failed and the VM cannot boot from it (see section 5, problem 1). We delete the file and download it again.

### 3.3 Creating the server VM ✅

Create VM, with these values:

| Tab | Value |
|---|---|
| General | Node hyps1901, name `G19-DC01` |
| OS | ISO of Windows Server 2025, type Microsoft Windows 11/2022/2025, additional drive with `virtio-win.iso` |
| System | Machine q35, BIOS OVMF (UEFI) with an EFI disk (Pre-Enroll keys unticked), SCSI controller VirtIO SCSI single, Qemu Agent ticked |
| Disks | Bus SCSI, shared LVM storage, 50 GiB (the lab asks for 50 GB at most) |
| CPU / Memory | 2 cores, type host / 4096 MiB |
| Network | Bridge `vmnets`, VLAN tag 190, Firewall disabled, model VirtIO |

Check: in Hardware we see the two CD/DVD drives (Windows and VirtIO), the 50 GiB disk and the EFI disk, and the CD/DVD of Windows is first in Options > Boot Order.

### 3.4 Installing Windows Server 2025 ✅

1. Start the VM, open the Console and press a key at "Press any key to boot from CD or DVD".
2. Choose the edition **Windows Server 2025 Standard (Desktop Experience)**, then "Custom: Install Windows only".
3. The disk list is empty because Windows does not know VirtIO: Load driver > Browse > the `virtio-win` CD > `vioscsi` > `2k25` > `amd64`.
4. Choose the disk, finish the installation and set the Administrator password.
5. After the first login, run `virtio-win-guest-tools.exe` from the VirtIO CD (default options in the "Custom Setup" screen). It installs the network driver (NetKVM) and the Qemu Guest Agent.

Check: the Ethernet adapter appears in `ncpa.cpl`.

Possible problems: see section 5 (problems 1 to 3).

### 3.5 Basic configuration of the server 🔄

Goal: a consistent name, the right time zone and a static IP before promoting the server (the course recommends this order).

In PowerShell as administrator (the same settings exist in Server Manager > Local Server):

```powershell
Rename-Computer -NewName "G19-DC01" -Restart
Set-TimeZone -Id "Romance Standard Time"
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.19.0.10 -PrefixLength 24 -DefaultGateway 10.19.0.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.19.0.10
```

- `Romance Standard Time` is the time zone of Brussels.
- The gateway is the pfSense interface OPT2 (10.19.0.254), as in lab 1. The IP 10.19.0.10 is outside the DHCP pool (10.19.0.50 to 10.19.0.100), so there is no conflict.
- The DNS server is the DC itself.

Check: `ipconfig /all` shows the right IP, gateway and DNS, and `ping 10.19.0.254` answers.

Possible problems: the gateway we typed at first was wrong (section 5, problem 5).

### 3.6 Roles and promotion to Domain Controller 🔄

Goal: install the roles of the lab (Active Directory Domain Services, DNS, DHCP, File Sharing) and promote the server.

1. Server Manager > Manage > Add Roles and Features > Role-based or feature-based installation, then tick Active Directory Domain Services, DNS Server, DHCP Server and File and Storage Services > File Server. We accept the management tools.
2. Click the yellow flag > Promote this server to a domain controller.
3. Add a new forest, root domain name `grp19.lab`. Default functional level. DNS server and Global Catalog are imposed. We set the DSRM (restore mode) password.
4. The DNS delegation warning is normal (course, page 5). The NetBIOS name `GRP19` and the paths are left by default.
5. Install. The server restarts by itself and we log in with `GRP19\Administrator`.

The equivalent PowerShell commands are `Install-WindowsFeature AD-Domain-Services, DNS, DHCP, FS-FileServer -IncludeManagementTools` and `Install-ADDSForest -DomainName "grp19.lab" -DomainNetbiosName "GRP19" -InstallDns`.

Check: `Get-Service DNS, NTDS, Netlogon` shows "Running" for the three services (this is the case for us). Still to check: that the DHCP and File Server roles are installed.

Note on DHCP: the Kea server of pfSense already gives IP addresses on 10.19.0.0/24. We do not activate a second DHCP scope on this subnet, because two DHCP servers on the same network disturb each other. We only configure the role, as asked.

### 3.7 Checking the installation with dcdiag 🔄

In a command prompt as administrator:

```
dcdiag
dcdiag /test:DNS
```

`dcdiag` tests the health of the Domain Controller. `/test:DNS` runs only the DNS tests (basic tests, record registration, delegation, forwarders and root hints).

Result for the moment: the test "Forwarders/RootHints" fails (section 5, problems 4 and 5). Normal failures in this lab are the delegation test and, without Internet access, the forwarders and external tests. The tests that must pass are Basic and Record Registration.

📷 *Screenshot to add: the summary table at the end of `dcdiag /test:DNS`.*

### 3.8 Exploring the DNS and DHCP consoles ⏳

In Server Manager > Tools, we open the DNS and the DHCP consoles. In DNS we look at the forward lookup zone `grp19.lab` (folders `_msdcs`, `_tcp`, `_udp`). In DHCP we look at the structure of the server without creating a scope (see the note of section 3.6).

### 3.9 Managing AD with ADUC ⏳

Goal: use Organizational Units (OUs) instead of the default containers, because OUs have a hierarchical structure.

In Server Manager > Tools > Active Directory Users and Computers:

1. Create three OUs at the root of the domain: `users`, `Groups` and `Computers`.
2. Create our user in the OU `users`.
3. Create the group `students` in the OU `Groups` (security group, global scope).
4. Add our user to the group `students`.

PowerShell equivalents:

```powershell
New-ADOrganizationalUnit -Name "users"     -Path "DC=grp19,DC=lab"
New-ADOrganizationalUnit -Name "Groups"    -Path "DC=grp19,DC=lab"
New-ADOrganizationalUnit -Name "Computers" -Path "DC=grp19,DC=lab"
New-ADUser -Name "<first name> <last name>" -SamAccountName <login> -UserPrincipalName <login>@grp19.lab -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true -Path "OU=users,DC=grp19,DC=lab"
New-ADGroup -Name "students" -GroupScope Global -GroupCategory Security -Path "OU=Groups,DC=grp19,DC=lab"
Add-ADGroupMember -Identity "students" -Members <login>
```

Check: the user is listed in the OU `users` and in the members of `students`.

### 3.10 Preparing the second subnet ⏳

Goal: put the client in another subnet than the server.

1. **pfSense**: Interfaces > Assignments > VLANs > Add, parent interface vtnet2, VLAN tag 191. Then add the VLAN in Assignments (new interface OPT3) and configure it: Enable, static IPv4 `10.19.1.254/24` (not the network address `10.19.1.0`, we had this error in lab 1). Save and Apply Changes.
2. **Firewall**: Firewall > Rules > OPT3, rule Pass, protocol Any, source Any, destination Any. With this rule on OPT2 and on OPT3, pfSense routes the traffic between the two subnets.
3. **DHCP**: not needed. The client gets a static IP, because the DHCP of pfSense serves only OPT2.

Check: Status > Interfaces shows OPT3 "up" with 10.19.1.254.

Possible problem: if the VLAN 191 does not work on stuVmNet, it may not be allowed for our group. We check with the teacher and the document "VLAN and subnetworks".

### 3.11 Creating and installing the client VM ⏳

Same procedure as sections 3.3 and 3.4 (same ISO files). Differences: name `G19-CLIENT01`, network bridge `vmnets` with VLAN tag **191**.

### 3.12 Joining the client to the domain ⏳

On the client (PowerShell as administrator):

```powershell
Rename-Computer -NewName "G19-CLIENT01" -Restart
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.19.1.10 -PrefixLength 24 -DefaultGateway 10.19.1.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.19.0.10
nslookup grp19.lab
Add-Computer -DomainName grp19.lab -Credential GRP19\Administrator -Restart
```

- The DNS server of the client must be the DC. Without this, the client cannot find the domain.
- `Add-Computer` joins the domain and creates the computer object in the container `Computers` of AD.

Then, on the server, in ADUC (or in PowerShell), we move the computer to the OU `Computers`:

```powershell
Move-ADObject -Identity "CN=G19-CLIENT01,CN=Computers,DC=grp19,DC=lab" -TargetPath "OU=Computers,DC=grp19,DC=lab"
```

Check: the machine is in the OU `Computers`, and we can log in on the client with `GRP19\<login>`.

Possible problems:

- If `nslookup grp19.lab` fails, we check the DNS of the client and the firewall rules of pfSense between the two subnets.
- Windows blocks ping by default. To test with ping, we enable the rule "File and Printer Sharing (Echo Request - ICMPv4-In)" in the Windows firewall.

### 3.13 Group Policies ⏳

In Server Manager > Tools > Group Policy Management: right click on the domain or on an OU > "Create a GPO in this domain, and Link it here".

| GPO | Link | Setting |
|---|---|---|
| NTP | domain root | Computer Configuration > Administrative Templates > System > Windows Time Service > Time Providers: "Configure Windows NTP Client" enabled with an NTP server (for example `be.pool.ntp.org,0x9`) and type NTP, and "Enable Windows NTP Client" enabled |
| Password complexity | **domain root** (a password policy linked to an OU does not apply to domain accounts) | Computer Configuration > Windows Settings > Security Settings > Account Policies > Password Policy: "Password must meet complexity requirements" enabled |
| RDP for `Students` | OU `Computers` | Group `Students` added to the local group "Remote Desktop Users" (Preferences > Local Users and Groups), "Allow users to connect remotely by using Remote Desktop Services" enabled, and the Remote Desktop rule allowed in the Windows firewall |

Check, on the client:

```
gpupdate /force
gpresult /r
w32tm /query /status
```

`gpupdate /force` applies the GPOs immediately, `gpresult /r` lists the GPOs applied and `w32tm /query /status` shows the NTP synchronisation. For the password policy, we try to create a user with a weak password: it must be refused. For RDP, we open `mstsc` from the server and connect to the client with our user.

### 3.14 Answers to the questions ⏳ (draft, to review)

1. **FSMO** means Flexible Single Master Operations. Active Directory works in multi-master mode, but five roles must be held by only one Domain Controller to avoid conflicts. Two are unique in the forest (Schema Master and Domain Naming Master) and three are unique in each domain (RID Master, PDC Emulator and Infrastructure Master). The command `netdom query fsmo` shows who holds them.
2. A **GPO** (Group Policy Object) is a set of settings (security, registry, scripts...) applied automatically to the users and computers of a domain, a site or an OU where it is linked. It is used to configure many machines in a central way.
3. A **security group** is used to give rights on resources. A **distribution group** is only used for mailing lists (it needs a mail server). The scopes of a security group are: *domain local* (members from any domain of the forest, rights only in its own domain), *global* (members only from its own domain, rights in the whole forest) and *universal* (members from any domain, rights everywhere, but replicated in the whole forest, so more expensive). The good practice is to put the users in global groups and to give the rights on the resources to domain local groups.

## 4. Final tests and validation

| Test | Expected result | Result |
|---|---|---|
| `Get-Service DNS, NTDS, Netlogon` on the DC | Running | OK |
| `ping 10.19.0.254` from the DC | answers | 🔄 failed for now (section 5, problem 5) |
| `ping 8.8.8.8` from the DC | answers | ⏳ |
| `dcdiag /test:DNS` | Basic and Record Registration pass | 🔄 |
| `nslookup grp19.lab` from the DC | 10.19.0.10 | ⏳ |
| `nslookup grp19.lab` from the client | 10.19.0.10 | ⏳ |
| The client joins the domain and is in the OU `Computers` | OK | ⏳ |
| Login on the client with our user | OK | ⏳ |
| GPO NTP (`w32tm /query /status`) | synchronised | ⏳ |
| GPO password complexity | weak password refused | ⏳ |
| GPO RDP (`mstsc` as a member of `students`) | connection OK | ⏳ |

## 5. Problems encountered

**Problem 1: Windows setup does not boot (✅ solved, solution to complete).**
Symptom: at the start of the VM, the UEFI log shows `failed to load ... UEFI QEMU DVD-ROM ... Not Found`, then PXE timeouts, and the menu "Please select boot device" comes back (📷 *screenshot to add*). The failure of `QEMU HARDDISK` is normal, because the disk is empty.
Cause: the DVD drives did not contain a bootable medium (ISO not attached, ISO incomplete) or we missed the message "Press any key to boot from CD or DVD".
What we checked: the ISO attached to the CD/DVD drive in Hardware, the size of the ISO in the storage, the boot order and the key pressed at the prompt.
Solution: *[to complete with what fixed it]*.

**Problem 2: Windows setup does not see the disk (✅ solved).**
Cause: Windows does not have the VirtIO drivers.
Solution: Load driver from the `virtio-win` CD (folder `vioscsi`, `2k25`, `amd64`), see section 3.4.

**Problem 3: no network card in Windows (✅ solved).**
Symptom: `ncpa.cpl` found nothing in the Start menu search, and the Ethernet adapter was missing.
Cause: the network driver (NetKVM) was not installed.
Solution: we installed `virtio-win-guest-tools.exe` from the VirtIO CD (default options). We open the network connections with Win+R and `ncpa.cpl`.

**Problem 4: `dcdiag /test:DNS` fails (🔄 in progress).**
Symptom: the test "Forwarders/RootHints" fails with "PTR record query for the 1.0.0.127.in-addr.arpa. failed" on a root server (`x.ROOT-SERVERS.NET`).
Cause: the test sends a query to the root servers of the Internet. It fails if the DC has no Internet access, which is linked to problem 5.
Solution: fix problem 5, then run the test again. We check the summary table: Basic and Record Registration must pass. The Delegation test failure is normal.

**Problem 5: "Reply from 10.19.0.10: Destination host unreachable" (🔄 in progress).**
Symptom: ping from the DC does not reach its gateway. The error is sent by the DC itself, which means that it cannot find the destination on its network.
Likely cause: the gateway configured at first was `10.19.0.1`, an address that does not exist in our plan. The gateway of our VMs is the pfSense interface OPT2, `10.19.0.254` (lab 1). We also have to check that the network card of the VM is on the bridge `vmnets` with VLAN tag 190, like the Debian VM of lab 1 (📷 *screenshot to add: `ip -br a` on hyps1901 and the Network Device of the VM*).
Solution: correct the gateway (`ncpa.cpl` > Ethernet > Properties > IPv4), check the bridge and the VLAN tag in Proxmox, then ping the gateway and `8.8.8.8` again.

## 6. Management procedures

*To complete at the end of the lab.*

- **Accessing the VMs**: Proxmox web interface from the jump server, VM > Console. Ctrl+Alt+Del is sent from the console menu.
- **Checking the health of the DC**: `dcdiag`, `dcdiag /test:DNS`, `Get-Service DNS, NTDS, Netlogon` and `netdom query fsmo`.
- **Adding a user, a group or a computer**: ADUC, in the right OU; a computer is created by joining it to the domain and then moved to the OU `Computers`. ⏳
- **Applying and checking a GPO**: Group Policy Management, then `gpupdate /force` and `gpresult /r` on the client. ⏳
- **Saving the work**: snapshot of the VMs before big changes (GPO, promotion). ⏳

## 7. Conclusion

*To write at the end of the lab (what we built, what we learned about Active Directory, DNS and GPO, and the main problems).*

## 8. Source

- Network administration, Lab 3: Active Directory (lab handout).
- Active Directory presentation document, Mr. Batugowski (Moodle).
- VirtIO drivers for Windows: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso
- Our wiki page of lab 1 (Group 19) for the addressing plan.
