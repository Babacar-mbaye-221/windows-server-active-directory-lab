# Windows Server 2022 – Active Directory Lab

🇫🇷 [Version française](README.fr.md)

A hands-on lab that builds a small company network around a Windows Server 2022 domain controller: Active Directory, DNS, DHCP, file shares with NTFS permissions, and Group Policy. Everything runs in VMware Workstation on a private network.

![Architecture](docs/architecture.png)

## Objectives

- Deploy a domain (`babs.local`) with AD DS, DNS and DHCP
- Model a company with 3 departments (Direction, HR, Accounting)
- Control access to shared folders with security groups and NTFS permissions
- Automate drive mappings and apply restrictions with Group Policy
- Test, troubleshoot and document each step

## Technologies

Windows Server 2022 · Windows 10 · VMware Workstation · Active Directory Domain Services · DNS · DHCP · Group Policy (GPO) · NTFS / SMB · CMD

## Architecture

| Machine | Role | OS | IP |
|---|---|---|---|
| SRV-DC01 | Domain controller, DNS, DHCP, file server | Windows Server 2022 | 192.168.10.10 (static) |
| DG (client) | Domain workstation | Windows 10 | DHCP 192.168.10.100 – .200 |

- Network: **VMnet2**, Host-only, 192.168.10.0/24, VMware's own DHCP disabled (to avoid conflicts with the Windows DHCP server)
- Domain: `babs.local` (NetBIOS: `BABS`)
- DHCP scope `LAN-BABS`: 192.168.10.100 – 192.168.10.200, 8-day lease, DNS 192.168.10.10

## Active Directory structure

| OU | Security group | Users (login) |
|---|---|---|
| Direction | GG_Direction | Babacar Mbaye (`babso`), Mouhamed Mbaye (`Mmbaye`) |
| Ressources Humaines | GG_Ressources Humaines | Fama Sarr (`Fsarr`), Mansour Fall (`Mfall`) |
| Comptabilité | GG_Comptabilité | Awa Diop (`Adiop`), Ibrahima Diallo (`Idiallo`) |

## Implementation steps

### 1. Isolated lab network
A dedicated Host-only network (VMnet2) with DHCP disabled, so the Windows DHCP server is the only one answering.

![VMnet2](screenshots/01-vmnet2-config.png)

Static IP configuration on the server (DNS points to itself):

![ipconfig server](screenshots/02-ipconfig-serveur.png)

### 2. Domain controller and DNS
AD DS role installed, new forest `babs.local`, DNS integrated.

![Promotion](screenshots/03-promotion-domaine.png)

Health check with `dcdiag`:

![dcdiag](screenshots/04-dcdiag.png)

### 3. Organizational Units, groups and users
One OU per department, with a global security group and two users each.

![OU tree](screenshots/05-arborescence-OU.png)

### 4. DHCP
Scope `LAN-BABS` activated and authorized in AD. The client receives its address, DNS server and `babs.local` suffix automatically.

![DHCP scope](screenshots/06-etendue-dhcp.png)
![ipconfig client](screenshots/07-ipconfig-client.png)

### 5. Domain join
The Windows 10 client was joined to `babs.local` and users sign in with domain accounts.

![Domain join](screenshots/08-client-joint-domaine.png)

### 6. File shares and NTFS permissions
Hidden share `Partages$` → `C:\Partages`, with *Everyone: Full Control* at share level. Real security is enforced with NTFS: inheritance disabled, access granted to department groups only, plus Administrators and SYSTEM.

![NTFS](screenshots/09-securite-ntfs-direction.png)

**Access matrix**

| Folder | GG_Direction | GG_Ressources Humaines | GG_Comptabilité |
|---|---|---|---|
| Direction | ✅ Modify | ❌ | ❌ |
| RH | ❌ | ✅ Modify | ❌ |
| Compta | ❌ | ❌ | ✅ Modify |
| Commun | ✅ Modify | ✅ Modify | ✅ Modify |

Tested from the client: `babso` (Direction) can read and write in Direction and Commun and gets *Access denied* on RH. `Adiop` (Accounting) reaches Compta and Commun but is denied on Direction. `Mfall` (HR) reaches RH and Commun.

![Access denied](screenshots/10-acces-refuse-RH.png)

### 7. Group Policy
Each OU has two GPOs:

- `GPO_Lecteurs_*`: maps a network drive for the department folder and `S:` for the shared folder (Group Policy Preferences)
- `GPO_Restrictions_*`: blocks access to Control Panel and PC Settings

| OU | Department drive | Common drive |
|---|---|---|
| Direction | G: | S: |
| Ressources Humaines | R: | S: |
| Comptabilité | A: | S: |

![GPMC](screenshots/11-gpmc-3-OU.png)
![Drive mapping](screenshots/12-mappage-lecteurs.png)
![Client drives](screenshots/13-lecteurs-client.png)
![Restriction](screenshots/14-restriction-panneau-configuration.png)

## Problems encountered and solutions

| Problem | Cause | Solution |
|---|---|---|
| `dcdiag` reports DFSREvent and SystemLog failures | Warnings logged right after the DC promotion and an unclean shutdown | Not blocking; events stay in the 24 h window. Used clean restarts (`shutdown /r /t 0`) |
| `nslookup` shows "UnKnown" server and a timeout | No reverse lookup zone | Created the reverse zone `192.168.10.in-addr.arpa` and the PTR record |
| `The network name cannot be found` on `\\SRV-DC01\Partages$` | Share not created under that name | Checked with `net share`, recreated the share |
| Cannot add `SYSTEM` in the NTFS permissions window | Built-in principal, localized as "Système" and not found at domain location | Selected the local server location or used `icacls` with SID `*S-1-5-18` |
| `dir` returned *File Not Found* on a forbidden folder | NTFS hides content from users with no rights | Confirmed with Explorer, which shows a clear permission error |
| Drive letter `D:` not usable for Direction | Already taken by the client's DVD drive | Changed to `G:` |
| `findstr / B "DOMAIN"` failed | Syntax error | Used `findstr /B /C:"Domain"` |

## Skills demonstrated

Active Directory administration · DNS and DHCP configuration · Group-based access control (AGDLP principle) · NTFS and SMB permissions · Group Policy and Preferences · Network isolation with VMware · Troubleshooting with `dcdiag`, `nslookup`, `net share`, `icacls`, `gpupdate`, `gpresult`

## Possible improvements

- Domain password policy (length, complexity, lockout)
- Folder redirection and roaming profiles
- Second domain controller and replication
- Automation with PowerShell (bulk user creation)

## Author

**Babacar Mbaye** – Network and Systems Technician (junior)
Dakar, Senegal · [technicien221.com](https://technicien221.com) · [GitHub](https://github.com/Babacar-mbaye-221)
