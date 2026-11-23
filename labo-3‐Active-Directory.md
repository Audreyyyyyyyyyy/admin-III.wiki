# Lab 3: Active Directory (Group 19)

Students who participated in this lab:

- Audrey Ravalison
- Brian Marchal

Group: 19 | Date: 23/11/2026 | Use of generative AI: guidance on the procedures and commands, help with troubleshooting, drafting help, spelling correction and rewording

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

In this third lab we explored the Active Directory service. On the Proxmox cluster built in labs 1 and 2, we deployed two Windows Server 2025 VMs: the first one is the Domain Controller (DC) of the domain `grp19.lab`, the second one is a client workstation placed in a different subnet. Then we managed the directory with the ADUC console and we applied three Group Policies (GPO): NTP, password complexity and Remote Desktop.

Our group number is 19, so we used these values from the previous labs:

| Item | Value |
|---|---|
| VLAN ID of the server (GID0) | 190 |
| Subnet of the server (10.GID.0.0/24) | 10.19.0.0/24 |
| Gateway of the server subnet (pfSense OPT2) | 10.19.0.254 |
| VLAN ID of the client | 191 |
| Subnet of the client | 10.19.1.0/24 |
| Gateway of the client subnet (pfSense OPT3) | 10.19.1.254 |
| Domain name (TLD .lab) | grp19.lab (NetBIOS name: GRP19) |
| IP of the Domain Controller | 10.19.0.10/24 (outside the DHCP pool 10.19.0.50 to 10.19.0.100) |
| IP of the client | 10.19.1.10/24 |
| Hypervisors (cluster-19, lab 2) | hyps1901 and hyps1902 |
| Jump server (groups 16 to 20) | 193.190.65.82:33894 |

## 2. Current state of the infrastructure

### 2.1 Network zones

- stuWan: connection to the Internet.
- stuMgm: management network, used to reach the firewall and the hypervisors.
- stuVmNet: network of the VMs, shared between all groups. We use our own VLANs: 190 for the server and 191 for the client, so that the two Windows VMs are in separate subnets, as required by the lab.

### 2.2 Addressing plan

**pfSense (fwns1901)**

- WAN (vtnet0): 172.31.90.19/24, gateway 172.31.90.254.
- LAN (vtnet1): 172.31.80.219/24, management network.
- OPT2 (vtnet2.190): 10.19.0.254/24, gateway of the server subnet. The Kea DHCP server gives 10.19.0.50 to 10.19.0.100.
- OPT3 (vtnet2.191): 10.19.1.254/24, gateway of the client subnet. No DHCP.

**Proxmox cluster (cluster-19)**

- hyps1901 and hyps1902: management on vmbr0 (172.31.80.19 and 172.31.80.119). The bridge `vmnets` has no IP and is VLAN aware.
- Disks of the VMs: the shared LVM storage `san-lvm` (iSCSI SAN, lab 2).
- ISO files: a directory storage with the content type "ISO image" (created in step 3.1). It is local to the hypervisors.

**Windows VMs**

| VM | Role | Node | Network | IP |
|---|---|---|---|---|
| G19-DC01 | Domain Controller, DNS, DHCP, File Server | hyps1901 | vmnets, VLAN tag 190 | 10.19.0.10/24, gateway 10.19.0.254, DNS 10.19.0.10 |
| G19-CLIENT01 | Client workstation, member of the domain | hyps1901 | vmnets, VLAN tag 191 | 10.19.1.10/24, gateway 10.19.1.254, DNS 10.19.0.10 |

### 2.3 What is in place

- Storage: the ZFS pool of lab 1 is removed on both hypervisors, and a directory storage for the ISO files exists.
- Domain: `grp19.lab`, with one Domain Controller (G19-DC01) that holds the roles AD DS, DNS, DHCP and File Server.
- Directory: three OUs (`users`, `Groups`, `Computers`), our user in `users`, the group `students` in `Groups`.
- Client: G19-CLIENT01 is a member of the domain and is in the OU `Computers`.
- Group Policies: `GPO-NTP` and `GPO-Password-Policy` (linked to the domain), and `GPO-RDP-Students` (linked to the OU `Computers`).

## 3. Procedures

### 3.0 Prerequisites

| Item | Our value |
|---|---|
| Group number (GID) | 19 |
| VLAN IDs | 190 (server), 191 (client) |
| Domain | grp19.lab |
| ISO of Windows Server 2025 | link given in the lab handout (footnote 2) |
| ISO of the VirtIO drivers | https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso |

We also read the Active Directory presentation document of Mr. Batugowski (Moodle).

### 3.1 Storage modification on the hypervisors

Goal: free the local disks used by ZFS in lab 1, and get a place for large ISO files.

1. Move the disks of the two Linux VMs to the shared storage `san-lvm`: VM > Hardware > Hard Disk > Disk Action > Move Storage. Nothing must stay on the local ZFS pool.
2. Datacenter > Storage: select the ZFS storage and click Remove.
3. On each hypervisor: node > Disks > ZFS, select the pool, then More > Destroy. We do not touch `rpool`, which contains Proxmox.
4. On each hypervisor: node > Disks > Directory > Create: Directory. We select the freed disk, file system ext4 and the same name on both nodes. We untick "Add Storage".
5. Datacenter > Storage > Add > Directory: directory `/mnt/pve/<name>`, Content: **ISO image**, not shared.

*Figure 1: Datacenter > Storage after the change. What to look at: the directory storage with the content "ISO image", and the ZFS storage that is gone. [screenshot to insert]*

Check: the new storage is active on both nodes and has an "ISO Images" tab.

Possible problems:

- If Destroy is greyed out, the ZFS storage entry still exists in Datacenter > Storage. We remove it first.
- If the freed disk is not listed when we create the directory, we wipe it first (Disks > select the disk > Wipe Disk).
- If the tab "ISO Images" is missing, the content type "ISO image" was not ticked. We edit the storage and add it.

### 3.2 Downloading the ISO files

On hyps1901: select the directory storage > ISO Images > Download from URL. We enter the URL, click Query URL, then Download.

1. The VirtIO drivers: the `virtio-win.iso` link of section 3.0 (about 600 MB).
2. Windows Server 2025: the link given by the school (several GB).

*Figure 2: ISO Images tab of the directory storage. What to look at: the two ISO files and their size (the ISO of Windows is several GB). [screenshot to insert]*

Check: each task ends with "TASK OK".

Possible problem: if an ISO is much smaller than expected, the download failed and the VM cannot boot from it. We delete the file and download it again.

### 3.3 Creating the server VM

Create VM, with these values:

| Tab | Value |
|---|---|
| General | Node hyps1901, name `G19-DC01` |
| OS | ISO of Windows Server 2025, type Microsoft Windows 11/2022/2025, additional drive with `virtio-win.iso` |
| System | Machine q35, BIOS OVMF (UEFI) with an EFI disk (Pre-Enroll keys unticked), SCSI controller VirtIO SCSI single, Qemu Agent ticked |
| Disks | Bus SCSI, storage `san-lvm`, 50 GiB (the lab asks for 50 GB at most) |
| CPU / Memory | 2 cores, type host / 4096 MiB |
| Network | Bridge `vmnets`, VLAN tag 190, Firewall disabled, model VirtIO |

*Figure 3: Hardware tab of G19-DC01. What to look at: the two CD/DVD drives (Windows and VirtIO), the 50 GiB disk on san-lvm, the EFI disk, and the network card on vmnets with the tag 190. [screenshot to insert]*

Check: in Options > Boot Order, the CD/DVD that contains the ISO of Windows is first.

### 3.4 Installing Windows Server 2025

1. Start the VM, open the Console and press a key at "Press any key to boot from CD or DVD".
2. Choose the edition **Windows Server 2025 Standard (Desktop Experience)**, then "Custom: Install Windows only".
3. The disk list is empty because Windows does not know VirtIO: Load driver > Browse > the `virtio-win` CD > `vioscsi` > `2k25` > `amd64`.
4. Choose the disk, finish the installation and set the Administrator password.
5. After the first login, run `virtio-win-guest-tools.exe` from the VirtIO CD (default options in the "Custom Setup" screen). It installs the network driver (NetKVM) and the Qemu Guest Agent.

*Figure 4: "Load driver" window of the Windows setup. What to look at: the path `virtio-win` > `vioscsi` > `2k25` > `amd64`. [screenshot to insert]*

Check: the Ethernet adapter appears in `ncpa.cpl` (Win+R).

Possible problems: see section 5 (problems 1 to 3).

### 3.5 Basic configuration of the server

Goal: a consistent name, the right time zone and a static IP before promoting the server (the course recommends this order). In PowerShell as administrator (the same settings exist in Server Manager > Local Server):

```powershell
Rename-Computer -NewName "G19-DC01" -Restart
Set-TimeZone -Id "Romance Standard Time"
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.19.0.10 -PrefixLength 24 -DefaultGateway 10.19.0.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.19.0.10
```

- `Romance Standard Time` is the time zone of Brussels.
- The gateway is the pfSense interface OPT2 (10.19.0.254), as in lab 1. The IP 10.19.0.10 is outside the DHCP pool, so there is no conflict.
- The DNS server is the DC itself.

*Figure 5: Output of `Get-NetIPConfiguration` on the DC. What to look at: the IPv4 address 10.19.0.10, the default gateway 10.19.0.254 and the DNS server 10.19.0.10. [screenshot to insert]*

Check: `ping 10.19.0.254` and `ping 8.8.8.8` answer.

Possible problem: if the ping does not answer, we check the gateway first. See section 5, problem 5.

### 3.6 Roles and promotion to Domain Controller

Goal: install the roles required by the lab (Active Directory Domain Services, DNS, DHCP, File Sharing) and promote the server.

1. Server Manager > Manage > Add Roles and Features > Role-based or feature-based installation. We tick Active Directory Domain Services, DNS Server, DHCP Server and File and Storage Services > File Server, and we accept the management tools.
2. Click the yellow flag > Promote this server to a domain controller.
3. Add a new forest, root domain name `grp19.lab`. Default functional level. DNS server and Global Catalog are imposed. We set the DSRM (restore mode) password.
4. The DNS delegation warning is normal (course, page 5). The NetBIOS name `GRP19` and the paths are left by default.
5. Install. The server restarts by itself and we log in with `GRP19\Administrator`.

The equivalent PowerShell commands are `Install-WindowsFeature AD-Domain-Services, DNS, DHCP, FS-FileServer -IncludeManagementTools` and `Install-ADDSForest -DomainName "grp19.lab" -DomainNetbiosName "GRP19" -InstallDns`.

*Figure 6: Server Manager after the promotion. What to look at: the left menu with AD DS, DNS, DHCP and File and Storage Services. [screenshot to insert]*

Check: `Get-Service DNS, NTDS, Netlogon` shows "Running" for the three services, and `Get-WindowsFeature AD-Domain-Services, DNS, DHCP, FS-FileServer` shows "Installed" for the four roles.

Note on DHCP: the Kea server of pfSense already gives IP addresses on 10.19.0.0/24. We did not activate a second DHCP scope on this subnet, because two DHCP servers on the same network disturb each other. We only configured the role, as asked.

### 3.7 Checking the installation with dcdiag

In a command prompt as administrator:

```
dcdiag
dcdiag /test:DNS
```

`dcdiag` tests the health of the Domain Controller. `/test:DNS` runs only the DNS tests (basic tests, record registration, delegation, forwarders and root hints). In the summary table at the end, the tests Basic and Record Registration must pass. A failure of the Delegation test is normal in this lab (see the course).

*Figure 7: Summary table of `dcdiag /test:DNS`. What to look at: the tests Basic and Record Registration, which pass. [screenshot to insert]*

Possible problem: see section 5, problem 4.

### 3.8 Exploring the DNS and DHCP consoles

In Server Manager > Tools, we opened the DNS console and the DHCP console.

- DNS: the forward lookup zone `grp19.lab` contains the folders `_msdcs`, `_sites`, `_tcp` and `_udp`, and the records of the DC. These are the records that `dcdiag` tests.
- DHCP: we looked at the structure of the server (IPv4, scope options, policies). We did not create a scope (see the note of section 3.6).

*Figure 8: DNS console. What to look at: the zone grp19.lab and its folders. [screenshot to insert]*

### 3.9 Managing AD with ADUC

Goal: use Organizational Units (OUs) instead of the default containers, because OUs have a hierarchical structure.

In Server Manager > Tools > Active Directory Users and Computers:

1. We created three OUs at the root of the domain: `users`, `Groups` and `Computers`.
2. We created our user in the OU `users`.
3. We created the group `students` in the OU `Groups` (type Security, scope Global).
4. We added our user to the group `students`.

The PowerShell equivalents:

```powershell
New-ADOrganizationalUnit -Name "users"     -Path "DC=grp19,DC=lab"
New-ADOrganizationalUnit -Name "Groups"    -Path "DC=grp19,DC=lab"
New-ADOrganizationalUnit -Name "Computers" -Path "DC=grp19,DC=lab"
New-ADUser -Name "<first name> <last name>" -SamAccountName <login> -UserPrincipalName <login>@grp19.lab -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true -Path "OU=users,DC=grp19,DC=lab"
New-ADGroup -Name "students" -GroupScope Global -GroupCategory Security -Path "OU=Groups,DC=grp19,DC=lab"
Add-ADGroupMember -Identity "students" -Members <login>
```

*Figure 9: ADUC console. What to look at: the three OUs, our user in `users`, and the group `students` in `Groups`. [screenshot to insert]*

Check: the user is a member of `students` (Properties > Member Of).

### 3.10 Preparing the second subnet on pfSense

Goal: put the client in another subnet than the server. From the jump server, we opened https://172.31.80.219.

1. Interfaces > Assignments > VLANs > Add: parent interface vtnet2, VLAN tag 191, description `vlangroupe19-clients`. Save.
2. Interfaces > Assignments: we added the new VLAN, which gave the interface OPT3. We configured it: Enable interface, Static IPv4, address `10.19.1.254/24` (the network address 10.19.1.0 is refused, as in lab 1), upstream gateway None. Save, then Apply Changes.
3. Firewall > Rules > OPT3: rule Pass, protocol Any, source Any, destination Any. Save, then Apply Changes.

With the rule "pass any" on OPT2 and on OPT3, pfSense routes the traffic between the two subnets. We did not enable DHCP on OPT3: the client has a static IP.

*Figure 10: Creation of the VLAN 191 and configuration of OPT3. What to look at: the parent interface vtnet2, the tag 191 and the address 10.19.1.254/24. [screenshot to insert]*

*Figure 11: Firewall rule on OPT3. What to look at: the rule Pass any/any under the tab OPT3. [screenshot to insert]*

Check: Status > Interfaces shows OPT3 "up" with 10.19.1.254.

### 3.11 Creating the client VM

Same procedure as sections 3.3 and 3.4 (same ISO files). Differences: name `G19-CLIENT01`, and the network card on the bridge `vmnets` with the VLAN tag **191**.

Then the network configuration of the client (PowerShell as administrator):

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.19.1.10 -PrefixLength 24 -DefaultGateway 10.19.1.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.19.0.10
```

The DNS server of the client is the DC. Without this, the client cannot find the domain.

*Figure 12: Network configuration of the client and result of `nslookup grp19.lab`. What to look at: the IP 10.19.1.10, the gateway 10.19.1.254, and the answer 10.19.0.10 of nslookup. [screenshot to insert]*

Check: `ping 10.19.1.254` answers and `nslookup grp19.lab` returns 10.19.0.10.

### 3.12 Joining the client to the domain

On the client: Server Manager > Local Server > Computer name > Change. Computer name `G19-CLIENT01`, member of the domain `grp19.lab`. We authenticate with `GRP19\Administrator`, then restart. The PowerShell equivalent is:

```powershell
Add-Computer -DomainName grp19.lab -NewName "G19-CLIENT01" -Credential GRP19\Administrator -Restart
```

`Add-Computer` joins the domain and creates the computer object in the container `Computers` of AD. Then, on the server, in ADUC (or in PowerShell), we moved the computer to our OU `Computers`:

```powershell
Move-ADObject -Identity "CN=G19-CLIENT01,CN=Computers,DC=grp19,DC=lab" -TargetPath "OU=Computers,DC=grp19,DC=lab"
```

*Figure 13: The window "Welcome to the grp19.lab domain" and the computer in the OU `Computers` in ADUC. What to look at: the message of the join and the object G19-CLIENT01 in the OU. [screenshot to insert]*

Check: we log in on the client with `GRP19\<login>`, and `whoami` returns `grp19\<login>`.

Possible problems:

- If the join fails with "domain could not be contacted", the DNS of the client is wrong, or the firewall rules of pfSense between the two subnets are missing.
- Windows blocks ping by default. To test with ping between the VMs, we enable the rule "File and Printer Sharing (Echo Request - ICMPv4-In)" in the Windows firewall.

### 3.13 Group Policies

In Server Manager > Tools > Group Policy Management, for each GPO: right click on the domain or on the OU > "Create a GPO in this domain, and Link it here", then right click on the GPO > Edit.

| GPO | Link | Setting |
|---|---|---|
| `GPO-NTP` | domain root | Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers: "Configure Windows NTP Client" enabled with `NtpServer` = `be.pool.ntp.org,0x9` and `Type` = `NTP`, and "Enable Windows NTP Client" enabled |
| `GPO-Password-Policy` | domain root, link order 1 | Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy: "Password must meet complexity requirements" enabled |
| `GPO-RDP-Students` | OU `Computers` | see below |

`GPO-RDP-Students` has three settings:

1. Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections: "Allow users to connect remotely by using Remote Desktop Services" enabled.
2. Computer Configuration > Policies > Administrative Templates > Network > Network Connections > Windows Defender Firewall > Domain Profile: "Windows Defender Firewall: Allow inbound Remote Desktop exceptions" enabled (all addresses allowed).
3. Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups: a local group, action Update, group "Remote Desktop Users (built-in)", with the member `GRP19\students` added.

Why the password policy is linked to the domain root: a password policy linked to an OU does not apply to the accounts of the domain. The Default Domain Policy already defines these settings, so we moved our GPO to the link order 1 to be sure that ours wins. We did not use "Restricted Groups" for RDP, because it replaces the whole content of the local group.

*Figure 14: Group Policy Management. What to look at: the three GPOs and where they are linked (domain root and OU Computers), and the link order of the domain. [screenshot to insert]*

*Figure 15: Settings of the three GPOs in the editor. What to look at: the NTP client, the complexity policy and the Remote Desktop settings. [screenshot to insert]*

To apply and check the policies, on the client:

```
gpupdate /force
gpresult /r /scope computer
w32tm /query /source
net localgroup "Remote Desktop Users"
```

- `gpupdate /force` applies the GPOs immediately.
- `gpresult /r` lists the GPOs applied to the computer.
- `w32tm /query /source` shows the time source (the NTP server of the GPO).
- `net localgroup` shows that `GRP19\students` is in the group "Remote Desktop Users".

*Figure 16: Output of `gpresult /r`, `w32tm /query /source` and `net localgroup "Remote Desktop Users"` on the client. What to look at: the three GPOs, the time source be.pool.ntp.org and the group GRP19\students. [screenshot to insert]*

Tests of the other two policies:

- Password: on the DC, after `gpupdate /force`, we tried to create a user with a weak password in ADUC. Windows refused it because it does not meet the password policy requirements.
- RDP: from the DC, we opened `mstsc` and connected to `G19-CLIENT01.grp19.lab` with our user, a member of `students`. The connection worked.

*Figure 17: The refusal of a weak password and the Remote Desktop connection to the client. What to look at: the error message of the password policy, and the RDP window of the client. [screenshot to insert]*

Possible problems:

- If a setting does not appear on the client, we run `gpupdate /force` and restart the client.
- If RDP does not work, we check with `Get-NetConnectionProfile` that the network profile of the client is DomainAuthenticated, because the firewall exception is set in the Domain Profile.

### 3.14 Answers to the questions

1. **What does the acronym FSMO stand for?** FSMO means Flexible Single Master Operations. Active Directory works in multi-master mode (every DC can be modified and the changes are replicated), but five roles must be held by only one Domain Controller to avoid conflicts. Two are unique in the forest: Schema Master (changes of the schema) and Domain Naming Master (adding or removing domains). Three are unique in each domain: RID Master (gives pools of RIDs to build unique SIDs), PDC Emulator (password changes, GPO editing, time source of the domain) and Infrastructure Master (references to objects of other domains). The command `netdom query fsmo` shows who holds them.
2. **What is a GPO and what is it for?** A GPO (Group Policy Object) is a set of settings (security, registry, scripts, firewall...) applied automatically to the users and computers of the domain, of a site or of an OU where it is linked. It is used to configure many machines in a central way, as we did for NTP, the password policy and Remote Desktop.
3. **Security group or distribution group, and the scopes?** A security group is used to give rights on resources. A distribution group is only used for mailing lists and needs a mail server. A security group can have three scopes. *Domain local*: members from any domain of the forest, but rights only on the resources of its own domain. *Global*: members only from its own domain, but rights on the resources of the whole forest. *Universal*: members from any domain and rights everywhere, but it is replicated in the whole forest, so it costs more network traffic. The good practice is to put the users in global groups, and to give the rights on the resources to domain local groups.

## 4. Final tests and validation

| Test | Expected result | Result |
|---|---|---|
| `Get-Service DNS, NTDS, Netlogon` on the DC | Running | OK |
| `ping 10.19.0.254` and `ping 8.8.8.8` from the DC | answers | OK |
| `dcdiag /test:DNS` | Basic and Record Registration pass | OK |
| `nslookup grp19.lab` from the DC | 10.19.0.10 | OK |
| `ping 10.19.1.254` from the client | answers | OK |
| `nslookup grp19.lab` from the client | 10.19.0.10 | OK |
| The client joins the domain and is in the OU `Computers` | OK | OK |
| Login on the client with our user (`whoami`) | grp19\login | OK |
| GPO NTP (`w32tm /query /source`) | be.pool.ntp.org | OK |
| GPO password complexity | weak password refused | OK |
| GPO RDP (`mstsc` as a member of `students`) | connection OK | OK |

## 5. Problems encountered

**Problem 1: Windows setup does not boot.**
Symptom: at the start of the VM, the UEFI log shows `failed to load ... UEFI QEMU DVD-ROM ... Not Found`, then PXE timeouts, and the menu "Please select boot device" comes back. The failure of `QEMU HARDDISK` is normal, because the disk is empty.
Cause: the DVD drives did not contain a bootable medium (ISO not attached or incomplete), or we missed the message "Press any key to boot from CD or DVD".
What we checked: the ISO attached to the CD/DVD drive in Hardware, the size of the ISO in the storage, the boot order and the key pressed at the prompt.
Solution: *[to complete with what fixed it]*.

*Figure 18: UEFI log of the VM that does not boot. What to look at: the lines `QEMU DVD-ROM ... Not Found`. [screenshot to insert]*

**Problem 2: Windows setup does not see the disk.**
Cause: Windows does not have the VirtIO drivers.
Solution: Load driver from the `virtio-win` CD (folder `vioscsi`, `2k25`, `amd64`), see section 3.4.

**Problem 3: no network card in Windows.**
Symptom: `ncpa.cpl` found nothing in the Start menu search, and the Ethernet adapter was missing.
Cause: the network driver (NetKVM) was not installed.
Solution: we installed `virtio-win-guest-tools.exe` from the VirtIO CD (default options). We open the network connections with Win+R and `ncpa.cpl`.

**Problem 4: `dcdiag /test:DNS` fails.**
Symptom: the test "Forwarders/RootHints" fails with "PTR record query for the 1.0.0.127.in-addr.arpa. failed" on a root server (`x.ROOT-SERVERS.NET`).
Cause: the test sends a query to the root servers of the Internet. It fails if the DC has no Internet access. This was the consequence of problem 5.
Solution: we fixed problem 5, then ran the test again. We read the summary table: Basic and Record Registration pass, and the Delegation failure is normal.

**Problem 5: "Reply from 10.19.0.10: Destination host unreachable".**
Symptom: the ping from the DC did not reach its gateway. The error is sent by the DC itself, which means that it cannot find the destination on its network.
Cause: the default gateway configured on the DC was 10.19.0.1, an address that does not exist in our plan. The gateway of our VMs is the pfSense interface OPT2, 10.19.0.254 (lab 1). The bridge `vmnets` and the VLAN tag 190 were correct: we checked the bridge and the VLAN of the VM from the shell of hyps1901 (`ip link show tap<id>i0 | grep master` and `bridge vlan show dev tap<id>i0`).
Solution: we replaced the default route:

```powershell
Remove-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -Confirm:$false
New-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -NextHop 10.19.0.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.19.0.10
```

*Figure 19: Network tab of hyps1901 and `ip -br a`. What to look at: the bridge vmnets without IP and the interface of the VM on it. [screenshot to insert]*

## 6. Management procedures

### 6.1 Checking the health of the domain

- On the DC: `dcdiag` and `dcdiag /test:DNS` (the tests Basic and Record Registration must pass).
- `Get-Service DNS, NTDS, Netlogon` must show "Running".
- `netdom query fsmo` shows which DC holds the five FSMO roles.
- `nslookup grp19.lab` from any machine must return the IP of the DC.

### 6.2 Adding a user, a group or a computer

1. User or group: in ADUC, right click on the right OU > New. The users go in `users` and the groups in `Groups`.
2. Computer: we do not create it in ADUC. On the computer, we set its DNS to the DC (10.19.0.10) and we join the domain, then we move the object from the container `Computers` to the OU `Computers`.
3. To give access to a resource, we add the user to a global group (for example `students`) and we give the rights on the resource to a domain local group, never to individual users.

### 6.3 Creating and checking a GPO

1. Group Policy Management > right click on the domain or on the OU > "Create a GPO in this domain, and Link it here".
2. Edit the GPO. A password policy must be linked to the domain root. Other settings are linked to the OU of the computers or users concerned.
3. On a client: `gpupdate /force`, then `gpresult /r` to see the GPOs that are applied.

### 6.4 Starting the infrastructure

Start the firewall (pfSense) first, then the two hypervisors, then the VMs. The DC must be started before the client, because the client needs its DNS to find the domain. Before a migration of a VM, we remove the ISO from its CD/DVD drive (the ISO files are local to a hypervisor).

### 6.5 Things to remember

- The DNS server of every machine of the domain must be the DC.
- The server subnet (VLAN 190) and the client subnet (VLAN 191) are routed by pfSense, which needs a "pass" rule on each interface.
- The disks of the VMs are on `san-lvm`. The ISO files are on a local directory.
- A VM can only keep its network if the bridge `vmnets` has the same name on every node and the VLAN tag is right.

## 7. Conclusion

We now have a working Active Directory domain, `grp19.lab`, with a Domain Controller that also provides DNS, DHCP and file sharing, and a client workstation in another subnet that is a member of the domain. We learned how a domain is built (DC, DNS, OUs, users and groups), why Active Directory depends on DNS, and how GPOs apply the same settings to many machines. The main difficulties were the boot of the Windows installer, the VirtIO drivers, and a wrong gateway that also broke the DNS test of `dcdiag`.

## 8. Source

- EPHEC, Network administration: Lab 3, Active Directory (lab handout).
- Active Directory presentation document, Mr. Batugowski (Moodle).
- VirtIO drivers for Windows: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso
- Our wiki pages of lab 1 and lab 2 (Group 19), for the addressing plan and the storage.
