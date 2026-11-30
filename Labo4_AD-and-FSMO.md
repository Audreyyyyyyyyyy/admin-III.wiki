# Lab 4: Active Directory and FSMO Roles

**Author(s):** *Brian Marchal, Audrey Ravalison*  
**Course:** Network Administration, practical work  
**Date written:** 30/11/2026

## 1. Introduction

**Active Directory (AD)** is Microsoft's directory service. It manages users, computers and permissions in one place. A server that hosts this directory is called a **domain controller (DC)**.

Most changes can be made on any DC. But some sensitive tasks are given to only one DC at a time. These are the 5 **FSMO** (*Flexible Single Master Operations*) roles.

- **Schema Master**: Changes the schema (object types and attributes) (one per forest)
- **Domain Naming Master**: Adds or removes domains (one per forest)
- **RID Master**: Gives out blocks of IDs (RIDs) (one per domain)
- **PDC Emulator**: Handles password changes first, account lockouts and time (one per domain)
- **Infrastructure Master**: Updates references to objects in other domains (one per domain)

**Our method:** for each role, we shut down the DC that holds it, we try an action, we explain the result, and then we restore the lab.

## 2. Lab architecture

We use three servers:

- **DC1** (192.168.10.10): domain `lab.local`, holds all 5 roles at the start
- **DC2** (192.168.10.20): second DC of `lab.local`
- **DC3** (192.168.10.30): DC of the child domain `child.lab.local`

Names and IP addresses are examples. Change them to match your setup.

## 3. Setup

### 3.1 Requirements

- A working DC1 with the domain `lab.local` and the DNS role.
- DC2 and DC3 running **Windows Server** (Windows 10 or 11 cannot become a DC).
- All three machines on the same virtual network.
- The `LAB\Administrator` account, member of *Domain Admins*, *Enterprise Admins* and *Schema Admins*.
- A cloned VM must run `C:\Windows\System32\Sysprep\sysprep.exe` (**Generalize** option) **before** it becomes a DC.

### 3.2 Configure DC2 and DC3

1. Open `ncpa.cpl` (Windows + R).
2. Network adapter > **Properties** > **IPv4**: enter the IP address, the mask `255.255.255.0` and the preferred DNS `192.168.10.10`.
3. **Server Manager** > **Local Server** > computer name > **Change**: name it `DC2` or `DC3`, then restart.
4. Test with `ping lab.local`. This checks that the domain name is found and the network works.

### 3.3 Promote DC2

1. **Manage** > **Add Roles and Features** > check **Active Directory Domain Services** > **Install**.
2. Yellow flag > **Promote this server to a domain controller**.
3. Choose **Add a domain controller to an existing domain**: `lab.local`.
4. Use the `LAB\Administrator` account.
5. Keep **DNS server** and **Global Catalog (GC)** checked. Set the DSRM password (used to repair the directory).
6. Click **Install**. The server restarts.
7. On DC1 and DC2: preferred DNS `192.168.10.10`, alternate DNS `192.168.10.20`.

### 3.4 Check the setup

```powershell
netdom query fsmo
repadmin /replsummary
Get-ADDomainController -Filter * | Select-Object Name, IsGlobalCatalog
```

- **`netdom query fsmo`**: Shows which DC holds each role
- **`repadmin /replsummary`**: Shows replication status; there must be 0 failures
- **`Get-ADDomainController`**: Lists the DCs of the domain and shows if they are GC

### 3.5 Possible errors

- **Domain cannot be found**: cause: Wrong DNS. Fix: Set DC1's IP as preferred DNS, then run `ipconfig /flushdns`
- **Security identifier (SID) error**: cause: VM cloned without Sysprep. Fix: Run Sysprep before the promotion
- **Authentication error related to time**: cause: Clocks differ by more than 5 minutes. Fix: Fix the VM time
- **DNS delegation warning**: cause: No parent zone. Fix: Normal in this lab

Shut down all VMs before taking snapshots, and always restore them together. Restoring only one DC can break replication.

## 4. Role failure tests

After each test: start the servers again, wait 5 to 10 minutes, then run `repadmin /replsummary`.

### 4.1 Domain Naming Master

**Goal:** check that we cannot add a domain without this role.

The lab instructions mention *Active Directory Domains and Trusts*. This tool shows the role, but a domain is created by promoting a server.

**Steps**

1. On DC3: preferred DNS `192.168.10.20`, alternate DNS `192.168.10.10`.
2. Install the AD DS role on DC3, but do not promote it yet.
3. **Shut down DC1.**
4. On DC2: **Tools** > **Active Directory Domains and Trusts** > right-click the top node > **Operations Master**.
5. On DC3: **Promote this server** > **Add a new domain to an existing forest** > **Child Domain**, parent `lab.local`, name `child`.
6. Run the prerequisites check.

**Expected result:** the domain creation is refused because the Domain Naming Master cannot be reached.

**Observed result:** *[To fill in with the exact message]*

**Explanation:** this role makes sure that two domains in the forest never get the same name.

**Restore:** start DC1, run the DC3 promotion again until the end, then log in with `CHILD\Administrator`.

**Troubleshooting:** if it still fails with DC1 on, check DC3's DNS, replication and the account (*Enterprise Admins*).

### 4.2 Schema Master

**Goal:** try to add an attribute to the schema.

A schema change is permanent. Only do this test in a lab.

**Steps**

1. **Shut down DC1.**
2. On DC2: **Tools** > **ADSI Edit** (an advanced directory editor).
3. **Connect to** > context **Schema** > server `DC2.lab.local`.
4. Right-click `CN=Schema,CN=Configuration,DC=lab,DC=local` > **New** > **Object** > **attributeSchema**.
5. Enter these values, then click **Finish**.

- **`cn`**: `labTestAttribute` (Attribute name)
- **`attributeID`**: `1.3.6.1.4.1.99999.1.1` (Unique ID (fake, for the lab))
- **`attributeSyntax`**: `2.5.5.12` (Unicode text)
- **`oMSyntax`**: `64` (Goes with the text syntax)
- **`isSingleValued`**: `TRUE` (Only one value allowed)

**Expected result:** the change is refused, for example with *A referral was returned from the server*.

**Observed result:** *[To fill in with the exact message]*

**Explanation:** only the Schema Master can write to the schema. DC2 only has a read copy.

**Troubleshooting:** an *Insufficient access rights* error means another problem: the account is not in *Schema Admins*.

### 4.3 RID Master

**Goal:** create users without the RID Master.

Each security object gets a unique identifier (SID). It ends with a number called the **RID**. The RID Master gives blocks of these numbers to the DCs.

**Steps**

1. **Shut down DC1.**
2. On DC2: **Active Directory Users and Computers** > right-click the domain > **Change Domain Controller** > DC2.
3. In **Users** > **New** > **User**, create `rid1` to `rid10`.
4. To use up all the RIDs of DC2, run:

```powershell
1..1500 | ForEach-Object {
  $n = $_
  try { New-ADUser -Name "ridbulk$n" -Server DC2 -ErrorAction Stop }
  catch { Write-Host "Failed at number $n : $($_.Exception.Message)"; break }
}
dcdiag /test:ridmanager /v
```

- **`1..1500 | ForEach-Object`**: Repeats the action up to 1500 times
- **`New-ADUser`**: Creates an account (disabled, because it has no password)
- **`try` / `catch`**: Stops at the first error and shows it
- **`dcdiag /test:ridmanager /v`**: Shows details about the RID pool

**Expected result:** the first 10 accounts are created because DC2 still has RIDs. Later, creation fails when the pool is empty.

**Observed result:** *[To fill in: number of accounts created and message]*

**Explanation:** DC2 cannot get a new block while the RID Master is off.

**Restore:** start DC1, wait, then delete only the `ridbulk` accounts:

```powershell
Get-ADUser -Filter 'Name -like "ridbulk*"' | Remove-ADUser -Confirm:$false
```

**Troubleshooting:** if a password is refused in step 3, it is not complex enough (length, capital letters, numbers, symbols).

### 4.4 PDC Emulator

**Goal:** change a password and check how the change spreads.

**Steps**

1. With DC1 on: create the user `testpdc` and wait for replication.
2. **Shut down DC1.**
3. On DC2: right-click `testpdc` > **Reset Password**, and uncheck "User must change password at next logon".
4. Test the password:

```powershell
net use \\DC2\SYSVOL /user:LAB\testpdc *
Get-ADUser testpdc -Server DC2 -Properties PasswordLastSet
```

5. Open **Group Policy Management**, try to edit a GPO and write down the message.
6. Start DC1, wait, then compare:

```powershell
Get-ADUser testpdc -Server DC1 -Properties PasswordLastSet
repadmin /showrepl
net use * /delete
```

- **`net use ... *`**: Tests a network connection and asks for the password
- **`PasswordLastSet`**: Date of the last password change
- **`repadmin /showrepl`**: Shows details of the last replication
- **`net use * /delete`**: Closes the test network connections

**Expected result:** the change works on DC2. When DC1 starts again, it receives the change: the date is the same on both DCs.

**Observed result:** *[To fill in]*

**Explanation:** a password change is normally sent to the PDC Emulator first. A DC that rejects a password also checks with the PDC Emulator. Without this role, a DC that is not up to date may refuse the new password.

**Troubleshooting:** for *System error 1219*, run `net use * /delete` and try again.

### 4.5 Infrastructure Master

**Goal:** see a reference between two domains that is not updated.

This role only has a visible effect if the DCs are not **Global Catalog** servers and the AD Recycle Bin is disabled. To check the Recycle Bin:

```powershell
Get-ADOptionalFeature -Filter 'Name -like "Recycle*"' | Select-Object Name, EnabledScopes
```

If `EnabledScopes` is not empty, the Recycle Bin is enabled and the test will show no difference.

**Preparation (all DCs on)**

1. Move the role to DC2. The RID Master stays on DC1, because a move between domains starts from it.

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DC2 -OperationMasterRole InfrastructureMaster
```

2. **Active Directory Sites and Services** > **Sites** > **Default-First-Site-Name** > **Servers** > DC1 > **NTDS Settings** > **Properties**: uncheck **Global Catalog**. Do the same on DC2, then restart both. DC3 stays a GC.
3. On DC1: create the user `bob` and the group `GroupeFSMO` (scope **Domain local**), then add `bob` to the group.

**Test**

4. **Shut down DC2.**
5. On DC1: move `bob` to the child domain, then rename him.

```powershell
$cred = Get-Credential LAB\Administrator
Move-ADObject -Identity (Get-ADUser bob).DistinguishedName -TargetPath "CN=Users,DC=child,DC=lab,DC=local" -Server DC1.lab.local -TargetServer DC3.child.lab.local -Credential $cred
Rename-ADObject -Identity "CN=bob,CN=Users,DC=child,DC=lab,DC=local" -NewName "bob-renamed" -Server DC3.child.lab.local -Credential $cred
```

- **`Get-Credential`**: Asks for the account and password
- **`Move-ADObject`**: Moves the object; `-TargetServer` is the destination DC
- **`Rename-ADObject`**: Renames the object in the child domain

6. In **ADSI Edit**, connect to DC1 (**Default naming context**), then look at the `member` attribute of `CN=GroupeFSMO`.

**Expected result:** the reference still shows the old name `bob`.

**Observed result:** *[To fill in]*

**Explanation:** the Infrastructure Master compares references to other domains with a Global Catalog and fixes old names.

**Restore:** start DC2 and check again. The fix may not be immediate (by default, the check runs every 2 days). Then check **Global Catalog** again on DC1 and DC2, and give the role back to DC1:

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DC1 -OperationMasterRole InfrastructureMaster
```

**Troubleshooting**

- **Move refused because of a group**: Remove `bob` from all **global** groups, except *Domain Users*
- **Password does not meet the rules**: Reset the password to match the child domain policy
- **`child.lab.local` not found**: Check the DNS delegation and run `ping child.lab.local`

## 5. Procedure: transfer FSMO roles

We transfer the **PDC Emulator** and the **RID Master** from DC1 to DC2.

### 5.1 Requirements

- Both DCs are on.
- `repadmin /replsummary` shows no failures.
- A recent *System State* backup exists.
- Permissions: *Domain Admins* (PDC, RID, Infrastructure), *Enterprise Admins* (Domain Naming), *Schema Admins* and *Enterprise Admins* (Schema).

### 5.2 Graphical method

1. Check the starting state with `netdom query fsmo`.
2. Open **Active Directory Users and Computers**.
3. Right-click the domain > **Change Domain Controller** > **DC2** (the DC that **receives** the roles).
4. Right-click the domain > **Operations Masters**.
5. **RID** tab > **Change** > **Yes**.
6. **PDC** tab > **Change** > **Yes** > **Close**.
7. Check with `netdom query fsmo`.

For the other roles:

- **Infrastructure**: use Users and Computers. **Infrastructure** tab > **Change**
- **Domain Naming**: use Domains and Trusts. Connect to the target DC > **Operations Master** > **Change**
- **Schema**: use MMC console. Run `regsvr32 schmmgmt.dll`, then `mmc`, add **Active Directory Schema**, connect to the target DC > **Operations Master** > **Change**

### 5.3 PowerShell method

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DC2 -OperationMasterRole PDCEmulator,RIDMaster
netdom query fsmo
repadmin /replsummary
```

`-Identity` is the DC that receives the roles. `-OperationMasterRole` lists the roles to move: `SchemaMaster`, `DomainNamingMaster`, `PDCEmulator`, `RIDMaster`, `InfrastructureMaster`.

**Rollback:** run the same command with `-Identity DC1`.

### 5.4 Seizing a role (forced transfer)

Use this **only** if the old role holder is lost forever.

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DC2 -OperationMasterRole PDCEmulator,RIDMaster -Force
```

After seizing the Schema, Domain Naming or RID role, never reconnect the old DC. Reinstall it and clean up its metadata.

### 5.5 Possible errors

- **Current role holder cannot be reached**: cause: DC off, or network/DNS problem. Fix: Start the DC; seize only if it is lost
- **Access denied**: cause: Not enough permissions. Fix: Use an account in the right group, then log in again
- **The Change button does not offer DC2**: cause: Console connected to DC1. Fix: Use **Change Domain Controller**
- **Active Directory Schema is missing**: cause: Library not registered. Fix: Run `regsvr32 schmmgmt.dll` as administrator
- **Unknown PowerShell command**: cause: AD module missing. Fix: Run it on a DC or install the RSAT tools

## 6. Questions

### 6.1 What is the impact of each role failure?

- **PDC Emulator**: Problems with passwords, lockouts, time and GPO editing. Urgency: High
- **RID Master**: No new users, groups or computers once the RID pool is empty. Urgency: Medium
- **Infrastructure Master**: Old cross-domain references on DCs that are not GC. Urgency: Low
- **Schema Master**: The schema cannot be changed. Urgency: Low, unless needed
- **Domain Naming Master**: Domains cannot be added or removed. Urgency: Low, unless needed

### 6.2 What strategies can reduce these impacts?

- Install at least two DCs per domain, with DNS and Global Catalog.
- Monitor the DCs and replication (`dcdiag`, `repadmin`).
- Back up the *System State* and test the restores.
- Write down who holds each role and how to recover.
- Transfer the roles before any planned maintenance.
- Seize a role only if the failure cannot be repaired.

## 7. Conclusion

*[To fill in after the tests: compare the observed results with the expected results, and describe the problems you had and how you solved them.]*