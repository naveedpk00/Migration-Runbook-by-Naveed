# Windows Server 2019 to 2025 Migration Runbook – yourdomain.com

> **Engineer:** Naveed Hassan
> **Last updated:** 2026-11-28
> **Scope:** Domain controllers and member servers in `yourdomain.com`
> **Method:** Side-by-side ("swing") migration, with in-place upgrade as an alternative

> [!IMPORTANT]
> Server names and IP addresses below are examples. Replace them with your own before running any command.

## Table of contents

- [Overview](#overview)
- [Prerequisites and requirements](#prerequisites-and-requirements)
- [Phase 1 – Assessment and health checks](#phase-1--assessment-and-health-checks)
- [Phase 2 – Backups and rollback planning](#phase-2--backups-and-rollback-planning)
- [Phase 3 – Build the new Windows Server 2025 servers](#phase-3--build-the-new-windows-server-2025-servers)
- [Phase 4 – Promote the 2025 servers to domain controllers](#phase-4--promote-the-2025-servers-to-domain-controllers)
- [Phase 5 – Transfer FSMO roles, DHCP and the time source](#phase-5--transfer-fsmo-roles-dhcp-and-the-time-source)
- [Phase 6 – Migrate member server roles](#phase-6--migrate-member-server-roles)
- [Phase 7 – Demote and decommission the 2019 DCs](#phase-7--demote-and-decommission-the-2019-dcs)
- [Phase 8 – Raise functional levels and harden](#phase-8--raise-functional-levels-and-harden)
- [Alternative – In-place upgrade (2019 → 2025)](#alternative--in-place-upgrade-2019--2025)
- [Validation, troubleshooting and rollback](#validation-troubleshooting-and-rollback)

---

## Overview

Recommended approach: migrate `yourdomain.com` side-by-side ("swing") — build new Windows Server 2025 servers, move roles to them, then demote and retire the 2019 servers. In-place upgrade is covered as an alternative for member servers, but Microsoft and most practitioners favour fresh builds for domain controllers.

### Example environment

| Server | OS today | Roles | IP | Target |
| --- | --- | --- | --- | --- |
| `DC01.yourdomain.com` | Windows Server 2019 | DC, DNS, GC, all 5 FSMO roles, DHCP | 10.0.0.10 | Retire |
| `DC02.yourdomain.com` | Windows Server 2019 | DC, DNS, GC | 10.0.0.11 | Retire |
| `FS01.yourdomain.com` | Windows Server 2019 | File server, print server | 10.0.0.20 | Replace with FS02 |
| `DC03.yourdomain.com` | Windows Server 2025 (new) | DC, DNS, GC, FSMO, DHCP | 10.0.0.12 | Keep |
| `DC04.yourdomain.com` | Windows Server 2025 (new) | DC, DNS, GC | 10.0.0.13 | Keep |
| `FS02.yourdomain.com` | Windows Server 2025 (new) | File, print | 10.0.0.21 | Keep |

### Migration methods compared

| Method | Best for | Downtime | Rollback |
| --- | --- | --- | --- |
| Side-by-side (swing) | Domain controllers, any server you can rebuild | Near zero for AD | Easy — old servers stay until the end |
| In-place upgrade | Member servers with hard-to-move apps | One reboot window (1–3 hours) | Restore from backup or snapshot only |

### Migration flow

```mermaid
flowchart LR
    P1[1. Health checks] --> P2[2. Backups]
    P2 --> P3[3. Build 2025 servers]
    P3 --> P4[4. Promote DC03/DC04]
    P4 --> P5[5. FSMO, DHCP, time]
    P5 --> P6[6. File, print, CA]
    P6 --> P7[7. Demote DC01/DC02]
    P7 --> P8[8. Raise functional levels]
```

> [!NOTE]
> Run every PowerShell command in an elevated session as a member of **Domain Admins**. Schema and forest steps need **Enterprise Admins** and **Schema Admins**.

---

## Prerequisites and requirements

The forest and domain functional levels must be **Windows Server 2016 or higher** before you can promote a Windows Server 2025 DC, and SYSVOL must replicate with **DFSR**, not FRS.

### Minimum hardware for each Windows Server 2025 server

| Component | Minimum | Recommended for a DC |
| --- | --- | --- |
| CPU | 1.4 GHz 64-bit, with SSE4.2 and POPCNT support | 2+ vCPU |
| RAM | 512 MB (Server Core), 2 GB (Desktop Experience) | 8 GB+ |
| Disk | 32 GB | 80 GB+ for OS, AD database and logs |
| Firmware | UEFI, Secure Boot, TPM 2.0 (needed for some security features) | Gen 2 VM with vTPM |
| Network | 1 Gbps adapter | Static IP |

### Pre-migration checklist

- [ ] Windows Server 2025 media (ISO) and licence keys (Standard or Datacenter) plus enough CALs
- [ ] Forest and domain functional level at Windows Server 2016 or higher (checked in Phase 1)
- [ ] SYSVOL replicating with DFSR (checked in Phase 1)
- [ ] All existing DCs healthy and replicating with no errors
- [ ] Supported upgrade path confirmed — 2019 can upgrade in place directly to 2025
- [ ] Vendor sign-off that line-of-business apps, backup agents and antivirus support Server 2025
- [ ] Account in Enterprise Admins, Schema Admins and Domain Admins
- [ ] A change window agreed and users notified
- [ ] Documented Directory Services Restore Mode (DSRM) password for each new DC

> [!WARNING]
> **Security defaults to test first.** Server 2025 tightens several defaults — SMB signing is required, NTLMv1 is gone, and LDAP signing and channel binding are enforced more strictly on new DCs. Test old printers, scanners (scan-to-folder), NAS devices and apps that use simple LDAP binds before cutover.

---

## Phase 1 – Assessment and health checks

Do not start until every check below comes back clean; a migration copies existing AD problems onto the new servers.

1. **Inventory the domain controllers and FSMO roles.** Run on DC01:

   ```powershell
   Get-ADDomainController -Filter * | Select Name, IPv4Address, OperatingSystem, IsGlobalCatalog, Site
   netdom query fsmo
   ```

2. **Check functional levels.** Both must show `Windows2016Domain` / `Windows2016Forest` or higher:

   ```powershell
   (Get-ADForest).ForestMode
   (Get-ADDomain).DomainMode
   ```

   If either is lower, raise it now (after confirming no DCs older than 2016 remain):

   ```powershell
   Set-ADDomainMode -Identity yourdomain.com -DomainMode Windows2016Domain
   Set-ADForestMode -Identity yourdomain.com -ForestMode Windows2016Forest
   ```

3. **Confirm SYSVOL uses DFSR.** The state must be `Eliminated` (or the command reports DFSR in use):

   ```cmd
   dfsrmig /getglobalstate
   ```

   If it shows FRS, complete the FRS-to-DFSR migration (`dfsrmig /setglobalstate 1`, then `2`, then `3`, waiting for `dfsrmig /getmigrationstate` to report consistency between each step) before continuing.

4. **Run DC diagnostics on every DC.** Investigate any failed test:

   ```cmd
   dcdiag /v /c /e /f:C:\Temp\dcdiag.txt
   dcdiag /test:dns /e /v
   ```

5. **Check replication.** All partners should show 0 failures:

   ```cmd
   repadmin /replsummary
   repadmin /showrepl * /csv > C:\Temp\showrepl.csv
   repadmin /queue
   ```

6. **Check the schema version** (2019 = 88; Server 2025 raises it during promotion):

   ```powershell
   Get-ADObject (Get-ADRootDSE).schemaNamingContext -Property objectVersion
   ```

7. **Record DNS, DHCP and time settings** for later comparison:

   ```powershell
   Get-DnsServerForwarder
   Get-DnsServerZone
   Get-DhcpServerv4Scope
   w32tm /query /source
   w32tm /query /configuration
   ```

8. **Find what points at the old DCs by IP.** Note every device, server, VPN, firewall, printer and app configured with `10.0.0.10` or `10.0.0.11` as DNS, LDAP or NTP server — these need updating in Phase 7.

---

## Phase 2 – Backups and rollback planning

Take a System State backup of at least two DCs and verify it before touching anything.

1. **Install Windows Server Backup** on DC01 and DC02:

   ```powershell
   Install-WindowsFeature Windows-Server-Backup
   ```

2. **Back up System State** (includes AD database, SYSVOL, registry) to a separate volume or share:

   ```cmd
   wbadmin start systemstatebackup -backuptarget:E: -quiet
   wbadmin get versions
   ```

3. **Export key configuration:**

   ```powershell
   Get-GPO -All | ForEach-Object { Backup-GPO -Guid $_.Id -Path C:\Backup\GPO }
   Export-DhcpServer -ComputerName DC01 -File C:\Backup\dhcp.xml -Leases
   dnscmd /enumzones > C:\Backup\dns-zones.txt
   ```

4. **Back up member servers** fully (image-level backup or VM snapshot plus a real backup).

5. **Never revert a DC from a VM snapshot.**

   > [!CAUTION]
   > Reverting a DC snapshot causes USN rollback. Use a System State restore (authoritative or non-authoritative) instead.

6. **Write the rollback plan.** While the 2019 DCs are still online, rollback is simply moving FSMO roles back and demoting the 2025 DCs. Once 2019 DCs are demoted and functional levels raised, rollback means a forest recovery from backup.

---

## Phase 3 – Build the new Windows Server 2025 servers

Build DC03 and DC04 as clean, patched servers joined to `yourdomain.com` before promoting them.

1. **Install Windows Server 2025** from the ISO. Choose *Standard* or *Datacenter*, and *Server Core* (recommended for DCs) or *Desktop Experience*.

2. **Set the computer name** and reboot:

   ```powershell
   Rename-Computer -NewName DC03 -Restart
   ```

3. **Set a static IP**, pointing DNS at the existing DCs for now:

   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.0.12 -PrefixLength 24 -DefaultGateway 10.0.0.1
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.0.10,10.0.0.11
   ```

4. **Set the time zone and check time** matches the domain (within 5 minutes, or Kerberos fails):

   ```powershell
   Set-TimeZone -Id "New Zealand Standard Time"
   w32tm /stripchart /computer:DC01.yourdomain.com /samples:3
   ```

5. **Install all Windows updates** (`sconfig` option 6 on Server Core) and reboot.

6. **Join the domain:**

   ```powershell
   Add-Computer -DomainName yourdomain.com -Credential YOURDOMAIN\Administrator -Restart
   ```

7. **Repeat for DC04** (`10.0.0.13`) and **FS02** (`10.0.0.21`).

8. **Install antivirus and backup agents** that support Server 2025, and set AD exclusions (NTDS, SYSVOL, logs) in the antivirus.

---

## Phase 4 – Promote the 2025 servers to domain controllers

Promotion runs `adprep` automatically and extends the schema, so run the first promotion as an Enterprise Admin and Schema Admin.

1. **Install the AD DS and DNS roles** on DC03:

   ```powershell
   Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
   ```

2. **Test the promotion** (no changes made):

   ```powershell
   Test-ADDSDomainControllerInstallation -DomainName yourdomain.com -InstallDns -Credential (Get-Credential YOURDOMAIN\Administrator)
   ```

3. **Promote DC03** as an additional DC with DNS and Global Catalog:

   ```powershell
   Install-ADDSDomainController `
     -DomainName "yourdomain.com" `
     -InstallDns:$true `
     -NoGlobalCatalog:$false `
     -SiteName "Default-First-Site-Name" `
     -ReplicationSourceDC "DC01.yourdomain.com" `
     -DatabasePath "C:\Windows\NTDS" `
     -LogPath "C:\Windows\NTDS" `
     -SysvolPath "C:\Windows\SYSVOL" `
     -Credential (Get-Credential YOURDOMAIN\Administrator) `
     -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password") `
     -Force
   ```

   The server reboots automatically. The GUI route is **Server Manager → flag → Promote this server to a domain controller → Add a domain controller to an existing domain**.

4. **Verify the schema was extended:**

   ```powershell
   Get-ADObject (Get-ADRootDSE).schemaNamingContext -Property objectVersion
   ```

5. **Verify replication and SYSVOL** after the reboot (allow 15–30 minutes):

   ```cmd
   repadmin /replsummary
   dcdiag /s:DC03 /v
   net share
   ```

   `net share` must list both `SYSVOL` and `NETLOGON`.

6. **Update DC03's own DNS client settings** — point at a partner DC first and itself second:

   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.0.13,127.0.0.1
   ```

   Until DC04 is promoted, use `10.0.0.10` as the first entry.

7. **Repeat steps 1–6 for DC04**, pointing its DNS at `10.0.0.12` then `127.0.0.1`.

8. **Recreate DNS forwarders** on the new DCs if they did not replicate (forwarders are per-server):

   ```powershell
   Add-DnsServerForwarder -IPAddress 1.1.1.1, 8.8.8.8
   ```

---

## Phase 5 – Transfer FSMO roles, DHCP and the time source

Move all five FSMO roles to DC03 in one command, then make DC03 the authoritative time source because the PDC Emulator role moved with it.

1. **Transfer FSMO roles** (a graceful transfer — never seize while DC01 is online):

   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity DC03 `
     -OperationMasterRole SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster, InfrastructureMaster
   netdom query fsmo
   ```

2. **Configure time on DC03** (new PDC Emulator) to an external source:

   ```cmd
   w32tm /config /manualpeerlist:"nz.pool.ntp.org,0x8 time.windows.com,0x8" /syncfromflags:manual /reliable:yes /update
   net stop w32time && net start w32time
   w32tm /resync /rediscover
   w32tm /query /status
   ```

3. **Reset time on DC01** so it follows the domain hierarchy:

   ```cmd
   w32tm /config /syncfromflags:domhier /reliable:no /update
   net stop w32time && net start w32time
   ```

4. **Migrate DHCP to DC03:**

   ```powershell
   # On DC03
   Install-WindowsFeature DHCP -IncludeManagementTools
   Add-DhcpServerInDC -DnsName DC03.yourdomain.com -IPAddress 10.0.0.12
   Import-DhcpServer -File C:\Backup\dhcp.xml -BackupPath C:\Backup\DhcpBk -Leases -ScopeOverwrite

   # On DC01 — stop serving leases
   Stop-Service DHCPServer
   Set-Service DHCPServer -StartupType Disabled
   Remove-DhcpServerInDC -DnsName DC01.yourdomain.com -IPAddress 10.0.0.10
   ```

   Optionally set up DHCP failover between DC03 and DC04 with `Add-DhcpServerv4Failover`.

5. **Update DHCP scope option 006 (DNS servers)** to the new DCs:

   ```powershell
   Set-DhcpServerv4OptionValue -ComputerName DC03 -DnsServer 10.0.0.12,10.0.0.13
   ```

6. **Update the router, firewall and relay agents** (IP helper) to forward DHCP to `10.0.0.12`.

---

## Phase 6 – Migrate member server roles

Move file, print and certificate services to new 2025 servers with the purpose-built tools below; skip any role you do not run.

### File shares (FS01 → FS02) with Storage Migration Service

1. On a Windows Admin Center server (or FS02), install the orchestrator:

   ```powershell
   Install-WindowsFeature SMS, SMS-Proxy
   ```

2. In **Windows Admin Center → Storage Migration Service → New job**: **Inventory** FS01, **Transfer** data to FS02, then **Cut over** — this moves the name FS01 and its IP to FS02 so UNC paths like `\\FS01\Share` keep working.

3. Alternative without SMS — copy with permissions, then recreate shares:

   ```cmd
   robocopy \\FS01\D$\Shares D:\Shares /MIR /COPYALL /DCOPY:DAT /R:1 /W:1 /MT:32 /LOG:C:\Temp\robocopy.log
   ```

   Export share definitions from `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Shares` on FS01 and import on FS02.

### Print server

```cmd
C:\Windows\System32\spool\tools\PrintBrm.exe -B -S \\FS01 -F C:\Temp\printers.printerExport
C:\Windows\System32\spool\tools\PrintBrm.exe -R -S \\FS02 -F C:\Temp\printers.printerExport
```

Check each driver is a Type 4 or vendor-supported 64-bit driver for Server 2025, then update Group Policy printer deployments to `\\FS02`.

### Active Directory Certificate Services (if installed)

1. On the old CA, back up the database and key, and export the configuration:

   ```cmd
   certutil -backupDB C:\CABackup
   certutil -backupKey C:\CABackup
   reg export HKLM\SYSTEM\CurrentControlSet\Services\CertSvc\Configuration C:\CABackup\CAConfig.reg
   ```

2. Record the list of published templates, then uninstall the CA role from the old server.

3. On the new 2025 server (same computer name is simplest), install AD CS choosing **Use existing private key**, restore the database, and import the registry file:

   ```cmd
   certutil -restoreDB C:\CABackup
   reg import C:\CABackup\CAConfig.reg
   ```

4. Re-publish templates and test enrolment with `certreq` or the Certificates MMC.

### Other roles

Update DFS Namespace targets, WSUS, NPS (`netsh nps export`) and any apps installed on the old servers following each vendor's migration guide.

---

## Phase 7 – Demote and decommission the 2019 DCs

Run the new DCs alongside the old ones for at least a week, repoint every client, then demote DC02 and DC01 one at a time.

1. **Repoint DNS everywhere** to `10.0.0.12` and `10.0.0.13`: DHCP option 006 (done in Phase 5), static servers, VPN, firewalls, printers, Wi-Fi controllers, Linux `resolv.conf`, and LDAP/NTP settings in apps (from the list made in Phase 1 step 8).

2. **Watch for remaining traffic** on DC01 and DC02 for a few days — DNS server query statistics, Security log logons (event 4624) and the DNS debug log show who still uses them.

3. **Confirm the old DCs hold nothing critical:** no FSMO roles (`netdom query fsmo`), not the only GC, no DHCP, no CA.

4. **Demote DC02:**

   ```powershell
   Uninstall-ADDSDomainController -DemoteOperationMasterRole:$false -RemoveDnsDelegation:$false `
     -LocalAdministratorPassword (Read-Host -AsSecureString "New local admin password") -Force
   ```

   The server reboots as a member server.

5. **Check replication is still healthy** (`repadmin /replsummary`, `dcdiag /e`), then **demote DC01** the same way.

6. **Clean up DNS and AD:**
   - Remove the old DCs' A records, NS records on each zone, and `_msdcs` entries if any remain.
   - In **Active Directory Sites and Services**, delete the DC01 and DC02 server objects once they are empty.

7. **Remove the AD DS and DNS roles**, unjoin the servers from the domain, then power them off for 2–4 weeks before deleting them.

8. **Optional — reuse old IPs:** if many devices hard-code `10.0.0.10`, add it as a second IP on DC03 after DC01 is gone, rather than reconfiguring every device.

---

## Phase 8 – Raise functional levels and harden

Raise the domain and forest functional levels to **Windows Server 2025** only after every DC in the forest runs Server 2025.

> [!CAUTION]
> Raising functional levels cannot be undone.

1. **Confirm only 2025 DCs remain:**

   ```powershell
   Get-ADDomainController -Filter * | Select Name, OperatingSystem
   ```

2. **Raise the domain, then the forest, functional level:**

   ```powershell
   Set-ADDomainMode -Identity yourdomain.com -DomainMode Windows2025Domain
   Set-ADForestMode -Identity yourdomain.com -ForestMode Windows2025Forest
   ```

   The GUI route is **Active Directory Domains and Trusts → right-click the domain → Raise Domain Functional Level**.

3. **Optional — 32k database page size:** Server 2025 can switch the AD database to 32k pages for larger multi-valued attributes. It needs all DCs on 2025 and the 2025 forest level, and it is irreversible, so enable it only if you have a reason.

4. **Hardening steps:**
   - Enable the AD Recycle Bin if not already on:

     ```powershell
     Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target yourdomain.com
     ```

   - Deploy Windows LAPS for local admin passwords.
   - Review Kerberos encryption types and retire RC4 where possible.
   - Apply the Microsoft Security Baseline for Windows Server 2025 via Group Policy.
   - Confirm the `Default Domain Controllers Policy` applies to the new DCs (`gpresult /r`).

5. **Back up the new DCs** with a System State backup and confirm backups run on schedule.

---

## Alternative – In-place upgrade (2019 → 2025)

Windows Server 2019 upgrades directly to 2025 in place; use this for member servers whose apps are hard to move, and avoid it for domain controllers where possible.

1. **Check the edition path:** Standard → Standard or Datacenter; Datacenter → Datacenter. You cannot change between Server Core and Desktop Experience during an upgrade.

2. **Prepare the server:** install the latest 2019 updates, free at least 32 GB on `C:`, uninstall unsupported antivirus/agents, and remove any roles the vendor says are not supported.

3. **Back up or snapshot the server** (for a DC, System State backup — not a snapshot).

4. **If the server is a DC:** confirm the forest is at 2016 functional level and SYSVOL uses DFSR; the upgrade will run the schema update. Transfer FSMO roles off it first to reduce risk.

5. **Mount the Server 2025 ISO** and run setup:

   ```cmd
   D:\setup.exe
   ```

   Choose **Upgrade Windows Server → enter the product key → pick the matching edition → Keep files, settings and apps → accept the compatibility report → Install**.

6. **Unattended option:**

   ```cmd
   D:\setup.exe /auto upgrade /imageindex 4 /pkey XXXXX-XXXXX-XXXXX-XXXXX-XXXXX /dynamicupdate enable /eula accept /quiet
   ```

   Check the right `/imageindex` with:

   ```cmd
   dism /Get-WimInfo /WimFile:D:\sources\install.wim
   ```

7. **Allow 1–3 hours** and several reboots. Afterwards check `winver`, event logs, services set to Automatic, and run your app tests.

8. **For an upgraded DC,** run `dcdiag /v` and `repadmin /replsummary` before declaring success.

---

## Validation, troubleshooting and rollback

Sign off the migration only when every item below passes on the new servers.

### Validation checklist

- [ ] `dcdiag /e /v` passes on all DCs
- [ ] `repadmin /replsummary` shows 0 failures
- [ ] `netdom query fsmo` shows DC03 for all five roles
- [ ] SYSVOL and NETLOGON shared on DC03 and DC04 (`net share`)
- [ ] `nslookup yourdomain.com` and `nslookup -type=SRV _ldap._tcp.dc._msdcs.yourdomain.com` return only the new DCs
- [ ] Clients get new DNS servers from DHCP (`ipconfig /all`)
- [ ] `gpupdate /force` and `gpresult /r` succeed on a test PC
- [ ] Users can log on, map drives and print
- [ ] `w32tm /query /source` on DC03 shows the external NTP source; members show a DC
- [ ] Certificate enrolment works (if AD CS was migrated)
- [ ] Backups of the new DCs complete

### Common problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Promotion fails at schema step | Not in Schema/Enterprise Admins, or schema master offline | Log on with the right account; check `netdom query fsmo` |
| Promotion blocked by functional level | Forest/domain below 2016 | Raise levels ([Phase 1](#phase-1--assessment-and-health-checks) step 2) |
| SYSVOL/NETLOGON not shared on new DC | DFSR initial sync not finished, or FRS still in use | Wait, check DFSR event log; complete FRS → DFSR migration |
| Old NAS or printer can't scan to share | SMB signing now required | Update firmware or move device to a supported protocol |
| App LDAP binds fail | LDAP signing/channel binding enforcement | Switch the app to LDAPS or signed binds |
| Kerberos errors after cutover | Time skew > 5 minutes | Fix the PDC Emulator time source ([Phase 5](#phase-5--transfer-fsmo-roles-dhcp-and-the-time-source)) |

### Rollback

- **Before Phase 7:** move FSMO roles back to DC01, restore DHCP on DC01, and demote the 2025 DCs.

  ```powershell
  Move-ADDirectoryServerOperationMasterRole -Identity DC01 `
    -OperationMasterRole SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster, InfrastructureMaster
  ```

- **After the 2019 DCs are demoted:** rollback means restoring System State from the Phase 2 backups. Follow Microsoft's AD forest recovery guide.
