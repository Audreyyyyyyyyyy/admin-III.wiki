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

In this lab we worked with Active Directory. On our Proxmox cluster (labs 1 and 2) we installed two Windows Server 2025 VMs:

- the first one is the Domain Controller (DC) of the domain `grp19.lab`
- the second one is a client computer, in another subnet

Then we managed the directory with the ADUC console and we made three Group Policies (GPO): NTP, password complexity and Remote Desktop.

Our group number is 19, so we used these values from the previous labs:

| Item | Value |
|---|---|
| VLAN ID of the server | 190 |
| Subnet of the server | 10.19.0.0/24 |
| Gateway of the server subnet (pfSense OPT2) | 10.19.0.254 |
| VLAN ID of the client | 191 |
| Subnet of the client | 10.19.1.0/24 |
| Gateway of the client subnet (pfSense OPT3) | 10.19.1.254 |
| Domain name | grp19.lab (NetBIOS name: GRP19) |
| IP of the Domain Controller | 10.19.0.10/24 (outside the DHCP pool 10.19.0.50 to 10.19.0.100) |
| IP of the client | 10.19.1.10/24 |
| Hypervisors (cluster-19) | hyps1901 and hyps1902 |
| Jump server (groups 16 to 20) | 193.190.65.82:33894 |

## 2. Current state of the infrastructure

### 2.1 Network zones

- stuWan: connection to the Internet.
- stuMgm: management network, to reach the firewall and the hypervisors.
- stuVmNet: network of the VMs, shared between all groups. We use our own VLANs: 190 for the server and 191 for the client. So the two Windows VMs are in two different subnets, like the lab asks.

### 2.2 Addressing plan

**pfSense (fwns1901)**

- WAN (vtnet0): 172.31.90.19/24, gateway 172.31.90.254.
- LAN (vtnet1): 172.31.80.219/24, management network.
- OPT2 (vtnet2.190): 10.19.0.254/24, gateway of the server subnet. The Kea DHCP server gives 10.19.0.50 to 10.19.0.100.
- OPT3 (vtnet2.191): 10.19.1.254/24, gateway of the client subnet. No DHCP.

**Proxmox cluster (cluster-19)**

- hyps1901 and hyps1902: management on vmbr0 (172.31.80.19 and 172.31.80.119). The bridge `vmnets` has no IP and is VLAN aware.
- Disks of the VMs: shared LVM storage `san-lvm` (iSCSI SAN, lab 2).
- ISO files: a directory storage with the content type "ISO image" (made in step 3.1). It is local to each hypervisor.

**Windows VMs**

| VM | Role | Node | Network | IP |
|---|---|---|---|---|
| DC19-01 (VM 102) | Domain Controller, DNS, DHCP, File Server | hyps1901 | vmnets, VLAN tag 190 | 10.19.0.10/24, gateway 10.19.0.254, DNS 10.19.0.10 |
| CLI19-01 (VM 103) | Client computer, member of the domain | hyps1901 | vmnets, VLAN tag 191 | 10.19.1.10/24, gateway 10.19.1.254, DNS 10.19.0.10 |

### 2.3 What is in place

- Storage: the ZFS pool of lab 1 is removed on both hypervisors, and there is a directory storage for the ISO files.
- Domain: `grp19.lab`, with one Domain Controller (DC19-01) that has the roles AD DS, DNS, DHCP and File Server.
- Directory: three OUs (`users`, `Groups`, `Computers`), our user in `users`, the group `students` in `Groups`.
- Client: CLI19-01 is a member of the domain and is in the OU `Computers`.
- Group Policies: `GPO-NTP` and `GPO-Password-Policy` (linked to the domain), and `GPO-RDP-Students` (linked to the OU `Computers`).

## 3. Procedures

### 3.0 Prerequisites

| Item | Our value |
|---|---|
| Group number | 19 |
| VLAN IDs | 190 (server), 191 (client) |
| Domain | grp19.lab |
| ISO of Windows Server 2025 | link given in the lab handout |
| ISO of the VirtIO drivers | https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso |

We also read the Active Directory presentation of Mr. Batugowski (Moodle).

### 3.1 Storage modification on the hypervisors

Goal: free the local disks used by ZFS in lab 1 and get a place for the big ISO files.

1. Move the disks of the two Linux VMs to the shared storage `san-lvm`: VM > Hardware > Hard Disk > Disk Action > Move Storage. Nothing must stay on the local ZFS pool.
2. Datacenter > Storage: select the ZFS storage and click Remove.
3. On each hypervisor: node > Disks > ZFS, select the pool, then More > Destroy. We do not touch `rpool`, because Proxmox is on it.
4. On each hypervisor: node > Disks > Directory > Create: Directory. We select the freed disk, file system ext4 and the same name on both nodes. We untick "Add Storage".
5. Datacenter > Storage > Add > Directory: directory `/mnt/pve/<name>`, Content: **ISO image**, not shared.

Check: the new storage is active on both nodes and has an "ISO Images" tab.

Possible problems:

- If Destroy is greyed out, the ZFS storage still exists in Datacenter > Storage. We remove it first.
- If the freed disk is not in the list, we wipe it first (Disks > select the disk > Wipe Disk).
- If the tab "ISO Images" is missing, we forgot to tick the content type "ISO image". We edit the storage and add it.

### 3.2 Downloading the ISO files

On hyps1901: select the directory storage > ISO Images > Download from URL. We enter the URL, click Query URL, then Download.

1. The VirtIO drivers: the `virtio-win.iso` link of section 3.0 (about 600 MB).
2. Windows Server 2025: the link given by the school (several GB).

Check: each task ends with "TASK OK".

Possible problem: if an ISO is much smaller than expected, the download failed and the VM cannot boot from it. We delete the file and download it again.

### 3.3 Creating the server VM

Create VM, with these values:

| Tab | Value |
|---|---|
| General | Node hyps1901, name `DC19-01` |
| OS | ISO of Windows Server 2025, type Microsoft Windows 11/2022/2025, additional drive with `virtio-win.iso` |
| System | Machine q35, BIOS OVMF (UEFI) with an EFI disk (Pre-Enroll keys unticked), SCSI controller VirtIO SCSI single, Qemu Agent ticked |
| Disks | Bus SCSI, storage `san-lvm`, 50 GiB (the lab asks 50 GB at most) |
| CPU / Memory | 2 cores, type host / 4096 MiB |
| Network | Bridge `vmnets`, VLAN tag 190, Firewall disabled, model VirtIO |

Check: in Options > Boot Order, the CD/DVD with the Windows ISO is first.

### 3.4 Installing Windows Server 2025

1. Start the VM, open the Console and press a key at "Press any key to boot from CD or DVD".
2. Choose the edition **Windows Server 2025 Standard (Desktop Experience)**, then "Custom: Install Windows only".
3. The list of disks is empty because Windows does not know VirtIO. We click Load driver > Browse > the `virtio-win` CD > `vioscsi` > `2k25` > `amd64`.
4. Choose the disk, finish the installation and set the Administrator password.
5. After the first login, we run `virtio-win-guest-tools.exe` from the VirtIO CD (default options). It installs the network driver (NetKVM) and the Qemu Guest Agent.

Check: the Ethernet adapter is in `ncpa.cpl` (Win+R).

Possible problems: see section 5 (problems 1 to 3).

### 3.5 Basic configuration of the server

Goal: a good name, the right time zone and a fixed IP before we promote the server. In PowerShell as administrator:

```powershell
Rename-Computer -NewName "DC19-01" -Restart
Set-TimeZone -Id "Romance Standard Time"
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.19.0.10 -PrefixLength 24 -DefaultGateway 10.19.0.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.19.0.10
```

- `Romance Standard Time` is the time zone of Brussels.
- The gateway is the pfSense interface OPT2 (10.19.0.254), like in lab 1. The IP 10.19.0.10 is outside the DHCP pool, so there is no conflict.
- The DNS server is the DC itself.

Check: `ping 10.19.0.254` and `ping 8.8.8.8` answer. Both pings work on our DC:

*Figure 1: Ping from DC19-01 to the gateway 10.19.0.254 and to 8.8.8.8. Both answer with 0% loss.*

<img width="1523" height="616" alt="image" src="https://github.com/user-attachments/assets/1db6c20d-4e9d-4f8e-bd79-66148d357474" />

Possible problem: if the ping does not answer, we check the gateway first. See section 5, problem 5.

### 3.6 Roles and promotion to Domain Controller

Goal: install the roles asked by the lab (Active Directory Domain Services, DNS, DHCP, File Sharing) and promote the server.

1. Server Manager > Manage > Add Roles and Features > Role-based or feature-based installation. We tick Active Directory Domain Services, DNS Server, DHCP Server and File and Storage Services > File Server, and we accept the management tools.
2. Click the yellow flag > Promote this server to a domain controller.
3. Add a new forest, root domain name `grp19.lab`. We keep the default functional level. We set the DSRM (restore mode) password.
4. The DNS delegation warning is normal (course, page 5). We keep the NetBIOS name `GRP19` and the default paths.
5. Install. The server restarts by itself and we log in with `GRP19\Administrator`.

The same with PowerShell: `Install-WindowsFeature AD-Domain-Services, DNS, DHCP, FS-FileServer -IncludeManagementTools` and `Install-ADDSForest -DomainName "grp19.lab" -DomainNetbiosName "GRP19" -InstallDns`.

Check: `Get-Service DNS, NTDS, Netlogon` shows "Running" for the three services, and `Get-WindowsFeature AD-Domain-Services, DNS, DHCP, FS-FileServer` shows "Installed" for the four roles.

*Figure 2: Result of `Get-WindowsFeature` on the DC. The four roles are "Installed".*

<img width="873" height="540" alt="image" src="https://github.com/user-attachments/assets/4550a098-f0f3-4b03-8469-70266d620f37" />

Note on DHCP: the Kea server of pfSense already gives IP addresses on 10.19.0.0/24. We did not activate a second DHCP scope on this subnet, because two DHCP servers on the same network disturb each other. We only installed the role, as asked.

### 3.7 Checking the installation with dcdiag

In a command prompt as administrator:

```
dcdiag
dcdiag /test:DNS
```

`dcdiag` tests the health of the Domain Controller. `/test:DNS` runs only the DNS tests. In the summary table at the end, the tests Basic and Record Registration must pass. A failure of the Delegation test is normal in this lab (see the course).

Possible problem: see section 5, problem 4.

### 3.8 Exploring the DNS and DHCP consoles

In Server Manager > Tools, we opened the DNS console and the DHCP console.

- DNS: the zone `grp19.lab` contains the folders `_msdcs`, `_sites`, `_tcp` and `_udp`, and the records of the DC. These are the records that `dcdiag` tests.
- DHCP: we looked at the structure of the server (IPv4, scope options, policies). We did not create a scope (see the note in section 3.6).

### 3.9 Managing AD with ADUC

Goal: use Organizational Units (OUs) instead of the default containers. OUs have a hierarchy and we can link GPOs to them.

In Server Manager > Tools > Active Directory Users and Computers:

1. We created three OUs at the root of the domain: `users`, `Groups` and `Computers`.
2. We created our user in the OU `users` (right click on the OU > New > User).
3. We created the group `students` in the OU `Groups` (type Security, scope Global).
4. We added our user to the group `students`.

The same with PowerShell:

```powershell
New-ADOrganizationalUnit -Name "users"     -Path "DC=grp19,DC=lab"
New-ADOrganizationalUnit -Name "Groups"    -Path "DC=grp19,DC=lab"
New-ADOrganizationalUnit -Name "Computers" -Path "DC=grp19,DC=lab"
New-ADUser -Name "<first name> <last name>" -SamAccountName <login> -UserPrincipalName <login>@grp19.lab -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true -Path "OU=users,DC=grp19,DC=lab"
New-ADGroup -Name "students" -GroupScope Global -GroupCategory Security -Path "OU=Groups,DC=grp19,DC=lab"
Add-ADGroupMember -Identity "students" -Members <login>
```

Check: the user is a member of `students` (Properties > Member Of).

### 3.10 Preparing the second subnet on pfSense

Goal: put the client in another subnet than the server. From the jump server, we opened https://172.31.80.219.

1. Interfaces > Assignments > VLANs > Add: parent interface vtnet2, VLAN tag 191, description `vlangroupe19-clients`. Save.
2. Interfaces > Assignments: we added the new VLAN, which gave the interface OPT3. We configured it: Enable interface, Static IPv4, address `10.19.1.254/24` (the network address 10.19.1.0 is refused, like in lab 1), upstream gateway None. Save, then Apply Changes.
3. Firewall > Rules > OPT3: rule Pass, protocol Any, source Any, destination Any. Save, then Apply Changes.

With the rule "pass any" on OPT2 and on OPT3, pfSense routes the traffic between the two subnets. We did not enable DHCP on OPT3 because the client has a fixed IP.

Check: Status > Interfaces shows OPT3 "up" with 10.19.1.254.

### 3.11 Creating the client VM

Same procedure as sections 3.3 and 3.4 (same ISO files). The differences: the name is `CLI19-01`, and the network card is on the bridge `vmnets` with the VLAN tag **191**.

Then the network configuration of the client (PowerShell as administrator):

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.19.1.10 -PrefixLength 24 -DefaultGateway 10.19.1.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.19.0.10
```

The DNS server of the client is the DC. Without this, the client cannot find the domain.

Check: `ping 10.19.1.254` answers and `nslookup grp19.lab` returns 10.19.0.10. Both work on our client:

*Figure 3: On the client, the ping to the gateway 10.19.1.254 works and `nslookup grp19.lab` gives 10.19.0.10.*

<img width="1505" height="583" alt="image" src="https://github.com/user-attachments/assets/22c1252f-b2bf-408b-b18a-2f9b1a932dfd" />

### 3.12 Joining the client to the domain

On the client: Server Manager > Local Server > Computer name > Change. Computer name `CLI19-01`, member of the domain `grp19.lab`. We log in with `GRP19\Administrator`, then we restart. With PowerShell:

```powershell
Add-Computer -DomainName grp19.lab -NewName "CLI19-01" -Credential GRP19\Administrator -Restart
```

*Figure 4: The message "Welcome to the grp19.lab domain" on the client.*

<img width="1265" height="570" alt="image" src="https://github.com/user-attachments/assets/1d5c878b-e431-408a-baf2-d614a2662a3a" />

`Add-Computer` joins the domain and puts the computer in the default container `Computers` of AD. We can see it in ADUC just after the join:

*Figure 5: ADUC on the DC. The computer CLI19-01 is in the default container `Computers`.*

<img width="510" height="357" alt="image" src="https://github.com/user-attachments/assets/ffcb6631-d76d-4ec6-a3e7-98a2b14dfe4d" />

Then, on the server, we moved the computer to our OU `Computers` (ADUC, right click > Move, or PowerShell):

```powershell
Move-ADObject -Identity "CN=CLI19-01,CN=Computers,DC=grp19,DC=lab" -TargetPath "OU=Computers,DC=grp19,DC=lab"
```

Check: we log in on the client with `GRP19\<login>`, and `whoami` returns `grp19\<login>`.

Possible problems:

- If the join fails with "domain could not be contacted", the DNS of the client is wrong, or the pfSense rules between the two subnets are missing.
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

Why the password policy is linked to the domain root: a password policy linked to an OU does not apply to the accounts of the domain. The Default Domain Policy already has these settings, so we moved our GPO to link order 1 to be sure that ours wins. We did not use "Restricted Groups" for RDP, because it replaces the whole content of the local group.

Here is the password GPO in the editor:

*Figure 6: Editor of `GPO-Password-Policy`. "Password must meet complexity requirements" is Enabled.*

<img width="1252" height="578" alt="image" src="https://github.com/user-attachments/assets/13d066bf-e4ec-4da3-a822-7272f45ad19b" />

To apply and check the policies, on the client:

```
gpupdate /force
gpresult /r /scope computer
w32tm /query /source
net localgroup "Remote Desktop Users"
```

- `gpupdate /force` applies the GPOs right now.
- `gpresult /r` lists the GPOs applied to the computer.
- `w32tm /query /source` shows the time source (the NTP server of the GPO).
- `net localgroup` shows that `GRP19\students` is in the group "Remote Desktop Users".

Tests of the two other policies:

- Password: on the DC, after `gpupdate /force`, we tried to create a user with a weak password in ADUC. Windows refused it because it does not meet the password policy requirements.
- RDP: from the DC, we opened `mstsc` and connected to `CLI19-01.grp19.lab` with our user, who is a member of `students`. The connection worked.

Possible problems:

- If a setting does not appear on the client, we run `gpupdate /force` and restart the client.
- If RDP does not work, we check with `Get-NetConnectionProfile` that the network profile of the client is DomainAuthenticated, because the firewall exception is in the Domain Profile.

### 3.14 Answers to the questions

1. **What does the acronym FSMO stand for?** FSMO means Flexible Single Master Operations. Active Directory works in multi-master mode (every DC can be changed and the changes are replicated), but five roles must be held by only one Domain Controller to avoid conflicts. Two are unique in the forest: Schema Master (changes of the schema) and Domain Naming Master (adding or removing domains). Three are unique in each domain: RID Master (gives pools of RIDs to build unique SIDs), PDC Emulator (password changes, GPO editing, time source of the domain) and Infrastructure Master (references to objects of other domains). The command `netdom query fsmo` shows who holds them.
2. **What is a GPO and what is it for?** A GPO (Group Policy Object) is a set of settings (security, registry, scripts, firewall...) applied automatically to the users and computers of a domain, a site or an OU where it is linked. We use it to configure many machines from one place, like we did for NTP, the password policy and Remote Desktop.
3. **Security group or distribution group, and the scopes?** A security group is used to give rights on resources. A distribution group is only for mailing lists and needs a mail server. A security group can have three scopes. *Domain local*: members from any domain of the forest, but rights only on the resources of its own domain. *Global*: members only from its own domain, but rights on the resources of the whole forest. *Universal*: members from any domain and rights everywhere, but it is replicated in the whole forest, so it costs more network traffic. The good practice is to put the users in global groups and to give the rights on the resources to domain local groups.

## 4. Final tests and validation

| Test | Expected result | Result |
|---|---|---|
| `Get-Service DNS, NTDS, Netlogon` on the DC | Running | OK |
| `Get-WindowsFeature` on the DC (4 roles) | Installed | OK |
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
Symptom: when the VM starts, the UEFI log shows `failed to load ... UEFI QEMU DVD-ROM ... Not Found`, then PXE timeouts, and the menu "Please select boot device" comes back. The failure of `QEMU HARDDISK` is normal because the disk is empty.
Cause: the DVD drives did not contain a bootable medium (ISO not attached or not complete), or we missed the message "Press any key to boot from CD or DVD".
What we checked: the ISO attached to the CD/DVD drive in Hardware, the size of the ISO in the storage, the boot order and the key pressed at the prompt.
Solution: *[to complete with what fixed it]*.

**Problem 2: Windows setup does not see the disk.**
Cause: Windows does not have the VirtIO drivers.
Solution: Load driver from the `virtio-win` CD (folder `vioscsi`, `2k25`, `amd64`), see section 3.4.

**Problem 3: no network card in Windows.**
Symptom: `ncpa.cpl` found nothing in the Start menu search, and the Ethernet adapter was missing.
Cause: the network driver (NetKVM) was not installed.
Solution: we installed `virtio-win-guest-tools.exe` from the VirtIO CD (default options). We open the network connections with Win+R and `ncpa.cpl`.

**Problem 4: `dcdiag /test:DNS` fails.**
Symptom: the test "Forwarders/RootHints" fails with "PTR record query for the 1.0.0.127.in-addr.arpa. failed" on a root server (`x.ROOT-SERVERS.NET`).
Cause: the test sends a query to the root servers of the Internet. It fails if the DC has no Internet access. This was a consequence of problem 5.
Solution: we fixed problem 5, then ran the test again. We read the summary table: Basic and Record Registration pass, and the Delegation failure is normal.

**Problem 5: "Reply from 10.19.0.10: Destination host unreachable".**
Symptom: the ping from the DC did not reach its gateway. The error comes from the DC itself, which means that it cannot find the destination on its network.
Cause: the default gateway on the DC was 10.19.0.1, an address that does not exist in our plan. The gateway of our VMs is the pfSense interface OPT2, 10.19.0.254 (lab 1).
What we checked: first the network part, to be sure it was not a problem of bridge or VLAN. From the shell of hyps1901, the VLAN of the pfSense port is 190:

```
bridge vlan show dev fwpr101p0
```

*Figure 7: `bridge vlan show` gives VLAN 190 for the pfSense port.*

<img width="1222" height="232" alt="image" src="https://github.com/user-attachments/assets/f670b78f-2091-4455-a8d6-22618cae0c40" />

So the bridge and the VLAN were correct and the problem was only the gateway.

Solution: we replaced the default route:

```powershell
Remove-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -Confirm:$false
New-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -NextHop 10.19.0.254
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.19.0.10
```

After this, the ping to 10.19.0.254 and to 8.8.8.8 worked (see Figure 1).

## 6. Management procedures

### 6.1 Checking the health of the domain

- On the DC: `dcdiag` and `dcdiag /test:DNS` (Basic and Record Registration must pass).
- `Get-Service DNS, NTDS, Netlogon` must show "Running".
- `netdom query fsmo` shows which DC holds the five FSMO roles.
- `nslookup grp19.lab` from any machine must return the IP of the DC.

### 6.2 Adding a user, a group or a computer

1. User or group: in ADUC, right click on the right OU > New. The users go in `users` and the groups in `Groups`.
2. Computer: we do not create it in ADUC. On the computer, we set its DNS to the DC (10.19.0.10) and we join the domain, then we move the object from the container `Computers` to the OU `Computers`.
3. To give access to a resource, we add the user to a global group (for example `students`) and we give the rights on the resource to a domain local group, never to single users.

### 6.3 Creating and checking a GPO

1. Group Policy Management > right click on the domain or on the OU > "Create a GPO in this domain, and Link it here".
2. Edit the GPO. A password policy must be linked to the domain root. The other settings are linked to the OU of the computers or users concerned.
3. On a client: `gpupdate /force`, then `gpresult /r` to see the GPOs that are applied.

### 6.4 Starting the infrastructure

Start the firewall (pfSense) first, then the two hypervisors, then the VMs. The DC must start before the client, because the client needs its DNS to find the domain. Before a migration of a VM, we remove the ISO from its CD/DVD drive (the ISO files are local to a hypervisor).

### 6.5 Things to remember

- The DNS server of every machine of the domain must be the DC.
- The server subnet (VLAN 190) and the client subnet (VLAN 191) are routed by pfSense, which needs a "pass" rule on each interface.
- The disks of the VMs are on `san-lvm`. The ISO files are on a local directory.
- A VM keeps its network only if the bridge `vmnets` has the same name on every node and the VLAN tag is right.

## 7. Conclusion

We now have a working Active Directory domain, `grp19.lab`, with a Domain Controller that also does DNS, DHCP and file sharing, and a client computer in another subnet that is a member of the domain. We learned how a domain is built (DC, DNS, OUs, users and groups), why Active Directory needs DNS, and how GPOs apply the same settings to many machines. The main difficulties were the boot of the Windows installer, the VirtIO drivers, and a wrong gateway that also broke the DNS test of `dcdiag`.

## 8. Source

- EPHEC, Network administration: Lab 3, Active Directory (lab handout).
- Active Directory presentation, Mr. Batugowski (Moodle).
- VirtIO drivers for Windows: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso
- Our wiki pages of lab 1 and lab 2 (Group 19), for the addressing plan and the storage.