# Windows Server 2022 – Lab Active Directory

🇬🇧 [English version](README.md)

Un lab pratique qui construit un petit réseau d'entreprise autour d'un contrôleur de domaine Windows Server 2022 : Active Directory, DNS, DHCP, partages de fichiers avec permissions NTFS et stratégies de groupe. Tout fonctionne sous VMware Workstation, sur un réseau privé.

![Architecture](docs/architecture.png)

## Objectifs

- Déployer un domaine (`babs.local`) avec AD DS, DNS et DHCP
- Modéliser une entreprise de 3 services (Direction, RH, Comptabilité)
- Contrôler l'accès aux dossiers partagés avec des groupes de sécurité et des permissions NTFS
- Automatiser les lecteurs réseau et appliquer des restrictions avec les GPO
- Tester, dépanner et documenter chaque étape

## Technologies

Windows Server 2022 · Windows 10 · VMware Workstation · Active Directory Domain Services · DNS · DHCP · Stratégies de groupe (GPO) · NTFS / SMB · CMD

## Architecture

| Machine | Rôle | Système | IP |
|---|---|---|---|
| SRV-DC01 | Contrôleur de domaine, DNS, DHCP, serveur de fichiers | Windows Server 2022 | 192.168.10.10 (fixe) |
| DG (client) | Poste du domaine | Windows 10 | DHCP 192.168.10.100 – .200 |

- Réseau : **VMnet2**, Host-only, 192.168.10.0/24, DHCP de VMware désactivé (pour éviter un conflit avec le DHCP Windows)
- Domaine : `babs.local` (NetBIOS : `BABS`)
- Étendue DHCP `LAN-BABS` : 192.168.10.100 – 192.168.10.200, bail de 8 jours, DNS 192.168.10.10

## Structure Active Directory

| OU | Groupe de sécurité | Utilisateurs (login) |
|---|---|---|
| Direction | GG_Direction | Babacar Mbaye (`babso`), Mouhamed Mbaye (`Mmbaye`) |
| Ressources Humaines | GG_Ressources Humaines | Fama Sarr (`Fsarr`), Mansour Fall (`Mfall`) |
| Comptabilité | GG_Comptabilité | Awa Diop (`Adiop`), Ibrahima Diallo (`Idiallo`) |

## Étapes de réalisation

### 1. Réseau de labo isolé
Un réseau Host-only dédié (VMnet2) sans DHCP VMware, pour que seul le DHCP Windows réponde.

![VMnet2](screenshots/01-vmnet2-config.png)

Configuration IP fixe du serveur (le DNS pointe sur lui-même) :

![ipconfig serveur](screenshots/02-ipconfig-serveur.png)

### 2. Contrôleur de domaine et DNS
Rôle AD DS installé, nouvelle forêt `babs.local`, DNS intégré.

![Promotion](screenshots/03-promotion-domaine.png)

Contrôle de santé avec `dcdiag` :

![dcdiag](screenshots/04-dcdiag.png)

### 3. Unités d'organisation, groupes et utilisateurs
Une OU par service, avec un groupe de sécurité global et deux utilisateurs.

![Arborescence OU](screenshots/05-arborescence-OU.png)

### 4. DHCP
Étendue `LAN-BABS` activée et autorisée dans AD. Le client reçoit automatiquement son adresse, son DNS et le suffixe `babs.local`.

![Étendue DHCP](screenshots/06-etendue-dhcp.png)
![ipconfig client](screenshots/07-ipconfig-client.png)

### 5. Jonction au domaine
Le client Windows 10 a été joint à `babs.local` et les utilisateurs ouvrent une session avec leur compte de domaine.

![Jonction](screenshots/08-client-joint-domaine.png)

### 6. Partages et permissions NTFS
Partage masqué `Partages$` → `C:\Partages`, avec *Tout le monde : Contrôle total* au niveau du partage. La vraie sécurité repose sur NTFS : héritage désactivé, accès accordé uniquement aux groupes de service, plus Administrateurs et Système.

![NTFS](screenshots/09-securite-ntfs-direction.png)

**Matrice d'accès**

| Dossier | GG_Direction | GG_Ressources Humaines | GG_Comptabilité |
|---|---|---|---|
| Direction | ✅ Modification | ❌ | ❌ |
| RH | ❌ | ✅ Modification | ❌ |
| Compta | ❌ | ❌ | ✅ Modification |
| Commun | ✅ Modification | ✅ Modification | ✅ Modification |

Tests depuis le client : `babso` (Direction) lit et écrit dans Direction et Commun, et reçoit *Accès refusé* sur RH. `Adiop` (Comptabilité) accède à Compta et Commun mais est refusé sur Direction. `Mfall` (RH) accède à RH et Commun.

![Accès refusé](screenshots/10-acces-refuse-RH.png)

### 7. Stratégies de groupe
Chaque OU a deux GPO :

- `GPO_Lecteurs_*` : mappe un lecteur réseau pour le dossier du service et `S:` pour le dossier commun (Préférences de stratégie de groupe)
- `GPO_Restrictions_*` : bloque l'accès au Panneau de configuration et aux Paramètres

| OU | Lecteur du service | Lecteur commun |
|---|---|---|
| Direction | G: | S: |
| Ressources Humaines | R: | S: |
| Comptabilité | A: | S: |

![GPMC](screenshots/11-gpmc-3-OU.png)
![Mappage](screenshots/12-mappage-lecteurs.png)
![Lecteurs client](screenshots/13-lecteurs-client.png)
![Restriction](screenshots/14-restriction-panneau-configuration.png)

## Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| `dcdiag` signale des échecs DFSREvent et SystemLog | Avertissements enregistrés juste après la promotion et un arrêt non propre | Non bloquant ; les événements restent 24 h dans le journal. Redémarrages propres (`shutdown /r /t 0`) |
| `nslookup` affiche « UnKnown » et un timeout | Pas de zone de recherche inversée | Création de la zone `192.168.10.in-addr.arpa` et de l'enregistrement PTR |
| `The network name cannot be found` sur `\\SRV-DC01\Partages$` | Partage non créé sous ce nom | Vérification avec `net share`, recréation du partage |
| Impossible d'ajouter `SYSTEM` dans les permissions NTFS | Principal intégré, nommé « Système » et introuvable à l'emplacement du domaine | Emplacement local du serveur, ou `icacls` avec le SID `*S-1-5-18` |
| `dir` renvoie *File Not Found* sur un dossier interdit | NTFS masque le contenu aux utilisateurs sans droits | Confirmation avec l'Explorateur, qui affiche une erreur de permission claire |
| Lettre `D:` inutilisable pour Direction | Déjà prise par le lecteur DVD du client | Remplacée par `G:` |
| `findstr / B "DOMAIN"` échoue | Erreur de syntaxe | `findstr /B /C:"Domain"` |

## Compétences démontrées

Administration Active Directory · Configuration DNS et DHCP · Contrôle d'accès par groupes (principe AGDLP) · Permissions NTFS et SMB · GPO et Préférences · Isolation réseau avec VMware · Dépannage avec `dcdiag`, `nslookup`, `net share`, `icacls`, `gpupdate`, `gpresult`

## Améliorations possibles

- Politique de mot de passe du domaine (longueur, complexité, verrouillage)
- Redirection de dossiers et profils itinérants
- Second contrôleur de domaine et réplication
- Automatisation avec PowerShell (création d'utilisateurs en masse)

## Auteur

**Babacar Mbaye** – Technicien Réseaux et Systèmes (junior)
Dakar, Sénégal · [technicien221.com](https://technicien221.com) · [GitHub](https://github.com/Babacar-mbaye-221)
