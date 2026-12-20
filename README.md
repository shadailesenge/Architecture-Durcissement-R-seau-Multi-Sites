# BXJ Technologies — Architecture réseau du Module 7

**Deux maquettes de laboratoire indépendantes :** segmentation par pare-feu VMware/OPNsense et réseau Cisco Packet Tracer multi-sites.

![Module 7](https://img.shields.io/badge/Module-7-12365A?style=flat-square)
![État documentaire](https://img.shields.io/badge/État-conception_%C3%A0_valider-D69A25?style=flat-square)
![Preuves](https://img.shields.io/badge/Preuves-%C3%A0_collecter-C6534C?style=flat-square)

**Technologies de la conception :** VMware Workstation · OPNsense · Cisco Packet Tracer · Draw.io
**Contexte :** projet pédagogique BXJ Technologies — formation Réseaux & Cybersécurité, Kadea Academy.

> **Statut des preuves :** le diagramme Module 7 est fourni et documenté ci-dessous. Le dépôt ne contient ni `.pkt`, ni export de configuration VMware/OPNsense/IOS, ni captures de tests. Les adresses, équipements et contrôles sont donc une **conception rapportée**, pas un déploiement vérifié. Les résultats restent « à exécuter ».

## Sommaire

- [Présentation](#présentation)
- [Architecture générale](#architecture-générale)
- [Partie 1 — VMware et OPNsense](#partie-1--vmware-et-opnsense)
- [Partie 2 — Cisco multi-sites](#partie-2--cisco-multi-sites)
- [Fonctionnalités et statut](#fonctionnalités-et-statut)
- [Configuration, reproduction et validation](#configuration-reproduction-et-validation)
- [Structure du dépôt](#structure-du-dépôt)
- [Sécurité, limites et perspectives](#sécurité-limites-et-perspectives)

## Présentation

Le dossier décrit deux exercices distincts :

1. Une maquette VMware Workstation avec OPNsense, un segment serveurs et un segment clients. Les réseaux VMnet isolent les domaines de couche 2, mais **ne transportent pas de tags 802.1Q**.
2. Une maquette Cisco Packet Tracer sur trois sites reliés en **triangle série A–B–C**, avec VLAN, routage inter-VLAN, routes statiques et filtrage annoncé.

Il n'existe aucun lien de couche 3 entre ces deux laboratoires. Le dessin d'architecture est la source technique de cette nouvelle présentation. L'ancien README décrivait un autre plan réseau; les divergences et leur statut sont exposés dans [l'audit des incohérences](docs/module7/INCOHERENCES.md), sans fusionner les deux conceptions.

## Architecture générale

Le schéma détaillé et modifiable, avec trois pages (vue générale, VMware/OPNsense et Cisco), est disponible dans [Architecture_Module7_BXJ.drawio](topology/Architecture_Module7_BXJ.drawio). La représentation Mermaid ci-dessous est une synthèse lisible directement sur GitHub.

```mermaid
flowchart LR
  subgraph P1["PARTIE 1 — VMware Workstation / OPNsense"]
    NET((Internet)) --> NAT["VMware NAT<br/>VMnet8"]
    NAT --> FW["OPNsense<br/>pare-feu · routage · NAT"]
    FW --> S["SERVEURS<br/>VMnet2 · 192.168.100.0/24"]
    FW --> C["CLIENTS<br/>VMnet3 · 192.168.150.0/24"]
  end
  subgraph P2["PARTIE 2 — Cisco Packet Tracer"]
    A["SITE A<br/>10.1.0.0/16"] ---|"A–B · 172.16.0.0/30"| B["SITE B<br/>10.2.0.0/16"]
    B ---|"B–C · 172.16.0.4/30"| C2["SITE C<br/>10.3.0.0/16"]
    C2 ---|"A–C · 172.16.0.8/30"| A
  end
  NOTE["Deux maquettes indépendantes<br/>Aucun lien L3 entre les parties"]
  classDef firewall fill:#FCE6E4,stroke:#C6534C,color:#722D29,stroke-width:2px
  classDef segment fill:#DDF2EF,stroke:#3D9B91,color:#184A46
  classDef wan fill:#FFF0C7,stroke:#D69A25,color:#664400
  class FW firewall
  class S,C segment
  class A,B,C2 wan
```

Le diagramme source est un document Draw.io, pas une preuve d'exécution. Il a été copié dans le dépôt, avec le nom d'une personne retiré et une abréviation DNS explicitée; la topologie et les adresses de la source ont été conservées.

## Partie 1 — VMware et OPNsense

### Topologie logique

```mermaid
flowchart LR
  INTERNET((Internet)) -->|"accès via l'hôte"| VMNET8["VMnet8 · VMware NAT<br/>DHCP amont"]
  VMNET8 -->|"WAN · DHCP"| OPN["OPNsense FW-BXJ<br/>NAT sortant · règles stateful"]
  OPN -->|"192.168.100.1"| SERVERS["VMnet2 · Host-Only<br/>SERVEURS · 192.168.100.0/24"]
  OPN -->|"192.168.150.1"| CLIENTS["VMnet3 · Host-Only<br/>CLIENTS · 192.168.150.0/24"]
  SERVERS --> AD["SRV-AD01<br/>192.168.100.10<br/>AD DS · DNS"]
  SERVERS --> LINUX["SRV-LINUX<br/>192.168.100.11<br/>SSH · partition /Partsec"]
  CLIENTS --> PC["CLIENT-01<br/>DHCP · DNS AD"]
  classDef firewall fill:#FCE6E4,stroke:#C6534C,color:#722D29,stroke-width:2px
  classDef network fill:#DDF2EF,stroke:#3D9B91,color:#184A46
  class OPN firewall
  class SERVERS,CLIENTS network
```

### Équipements et adressage

| Zone / machine | Réseau ou interface | Adresse / attribution | Rôle rapporté |
|---|---|---|---|
| VMware NAT | VMnet8, côté WAN | Adresse fournie par VMware DHCP | Accès amont via l'hôte |
| OPNsense FW-BXJ | WAN | DHCP sur VMnet8 | Pare-feu, routage, NAT sortant, journalisation |
| OPNsense FW-BXJ | SERVEURS / VMnet2 | `192.168.100.1/24` | Passerelle du réseau serveurs |
| SRV-AD01 | VMnet2 | `192.168.100.10/24` | AD DS et DNS; domaine `bxj.lab` annoncé, existence à confirmer |
| SRV-LINUX | VMnet2 | `192.168.100.11/24` | SSH, partition persistante `/Partsec` |
| OPNsense FW-BXJ | CLIENTS / VMnet3 | `192.168.150.1/24` | Passerelle du réseau clients |
| CLIENT-01 | VMnet3 | DHCP, plage indiquée `.40–.200` | Client Windows; DNS `192.168.100.10` |
| DHCP serveur (si utilisé) | VMnet2 | Plage indiquée `.50–.200` | Adresse à confirmer; paramètres exacts non fournis |

VMnet2 et VMnet3 sont des réseaux Host-Only isolés. Ils ne constituent pas des VLAN 802.1Q. Si le cahier des charges exige du trunk VLAN, cette variante VMware doit être validée par l'enseignant plutôt que décrite comme un trunk.

### Flux prévus

- DNS, Kerberos, LDAP et SYSVOL vers le contrôleur de domaine.
- RDP vers le contrôleur de domaine; SSH vers SRV-LINUX.
- SMB TCP/445 depuis CLIENTS vers SRV-LINUX annoncé comme refusé.
- Le diagramme mentionne un accès Internet témoin avant filtrage Facebook/X; le mécanisme et les règles exactes restent à documenter.

Les interfaces OPNsense exactes, règles de filtrage, états DHCP et paramètres de domaine ne sont pas fournis dans des exports.

## Partie 2 — Cisco multi-sites

### Topologie et interconnexions

```mermaid
flowchart TB
  subgraph SA["SITE A · 10.1.0.0/16"]
    RA["R-SITEA<br/>G0/0 · .10/.20/.30/.40"] -->|"trunk 802.1Q"| DA["SW-DIST-A<br/>L3 utilisé en L2"]
    DA -->|"trunk"| AA["SW-ACCESS-A<br/>2960"]
  end
  subgraph SB["SITE B · 10.2.0.0/16"]
    RB["R-SITEB<br/>G0/0 · .10/.20/.30/.40"] -->|"trunk 802.1Q"| DB["SW-DIST-B<br/>L3 utilisé en L2"]
    DB -->|"trunk"| AB["SW-ACCESS-B<br/>2960"]
  end
  subgraph SC["SITE C · 10.3.0.0/16"]
    RC["R-SITEC<br/>G0/0 · .10/.20/.30/.40"] -->|"trunk 802.1Q"| DC["SW-DIST-C<br/>L3 utilisé en L2"]
    DC -->|"trunk"| AC["SW-ACCESS-C<br/>2960"]
  end
  RA ---|"A–B · 172.16.0.0/30"| RB
  RB ---|"B–C · 172.16.0.4/30"| RC
  RC ---|"A–C · 172.16.0.8/30"| RA
  classDef router fill:#DCEAF7,stroke:#4A7FA8,color:#173A5E,stroke-width:2px
  classDef switch fill:#DDF2EF,stroke:#3D9B91,color:#184A46
  classDef wan fill:#FFF0C7,stroke:#D69A25,color:#664400
  class RA,RB,RC router
  class DA,DB,DC,AA,AB,AC switch
```

Le triangle comporte les trois liens WAN représentés dans le fichier source. Le modèle de routeur est donné comme Cisco 2901 « ou modèle validé »; le précédent README mentionnait Cisco 2911. Le modèle réellement utilisé et les interfaces série restent à relever. Chaque site comprend un routeur, un switch de distribution utilisé en couche 2 et un switch d'accès 2960 selon la conception.

Le diagramme annonce huit routes statiques par routeur; ce nombre et les next-hops doivent être comparés aux configurations réelles avant validation.

### Plan WAN

Les extrémités IP sont extraites du diagramme; les noms de ports série n'y figurent pas.

| Liaison | Réseau / masque | Extrémité 1 | Extrémité 2 | Interface série |
|---|---|---|---|---|
| A–B | `172.16.0.0/30` · `255.255.255.252` | R-SITEA · `172.16.0.1` | R-SITEB · `172.16.0.2` | À relever |
| B–C | `172.16.0.4/30` · `255.255.255.252` | R-SITEB · `172.16.0.5` | R-SITEC · `172.16.0.6` | À relever |
| A–C | `172.16.0.8/30` · `255.255.255.252` | R-SITEA · `172.16.0.9` | R-SITEC · `172.16.0.10` | À relever |

### Segmentation VLAN

Les passerelles `.1` sont celles indiquées dans le diagramme. Les plages DHCP, adresses serveur et affectations de ports ne sont pas fournies.

| VLAN | Rôle indiqué | Site A | Site B | Site C | Passerelle |
|---|---|---|---|---|---|
| 10 | PC / administration | `10.1.10.0/24` | `10.2.10.0/24` | `10.3.10.0/24` | `.1` de chaque sous-réseau |
| 20 | Caméras | `10.1.20.0/24` | `10.2.20.0/24` | `10.3.20.0/24` | `.1` de chaque sous-réseau |
| 30 | Imprimantes | `10.1.30.0/24` | `10.2.30.0/24` | `10.3.30.0/24` | `.1` de chaque sous-réseau |
| 40 | Serveurs / TFTP / gestion | `10.1.40.0/24` | `10.2.40.0/24` | `10.3.40.0/24` | `.1` de chaque sous-réseau |
| 999 | VLAN natif / parking annoncé | À confirmer | À confirmer | À confirmer | Non routé selon l'intention |

Le routeur utilise `G0/0` et des sous-interfaces `.10/.20/.30/.40` selon le diagramme. Les numéros d'encapsulation, les commandes, les ports de trunk et les interfaces WAN doivent être collectés sur la maquette réelle avant d'être publiés.

## Fonctionnalités et statut

| Fonction | Ce que décrit la source | Statut dans ce dépôt |
|---|---|---|
| VMware / OPNsense | WAN DHCP, NAT sortant, segments serveurs et clients isolés | Conception rapportée; aucune configuration exportée |
| Cisco multi-sites | Trois sites en triangle, liens série `/30`, routes statiques | Conception rapportée; aucun `.pkt` ou export IOS |
| Router-on-a-stick | VLAN 10/20/30/40 sur `G0/0` | Décrit dans le diagramme; non testé |
| Trunks / VLAN 999 | 802.1Q et VLAN natif/parking | Décrit; états de ports à confirmer |
| ACL imprimantes | Impression locale autorisée, inter-sites refusés | Intention seulement; ACL, direction et compteurs absents |
| SSH / Telnet | SSH réservé aux admins, Telnet refusé | Intention seulement; config et test absents |
| DHCP / TFTP | DHCP par VLAN et sauvegarde TFTP mentionnés | Étendues, serveur et résultats à relever |

## Configuration, reproduction et validation

Les configurations VMware/OPNsense et IOS ne sont pas incluses; les commandes exactes à appliquer ne peuvent donc pas être confirmées. Lire [le guide de reproduction](docs/module7/REPRODUCTION.md), [le plan de recette](docs/module7/PLAN-DE-RECETTE.md) et [l'audit des incohérences](docs/module7/INCOHERENCES.md). Les commandes de contrôle y sont proposées comme exemples en lecture seule; aucun résultat n'est présenté comme réussi sans preuve.

## Structure du dépôt

```text
.
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── topology/
│   ├── Architecture_Module7_BXJ.drawio
│   └── README.md
└── docs/
    ├── Matrice-preuves.md                 # ancien modèle, non-M7
    ├── archive/                           # README/topologie antérieurs conservés
    └── module7/
        ├── INCOHERENCES.md
        ├── PLAN-DE-RECETTE.md
        └── REPRODUCTION.md
```

## Sécurité, limites et perspectives

- Les deux maquettes sont des laboratoires isolés; ne pas relier VMware et Cisco sans décision d'architecture documentée.
- Aucun secret, mot de passe, clé privée ou donnée d'accès n'est publié.
- Les IP décrites sont des plages privées de laboratoire; valider qu'elles ne chevauchent pas le réseau de l'environnement avant tout essai.
- Le dessin nommait une personne dans une note; ce nom a été retiré du fichier publié. L'existence du domaine `bxj.lab` est maintenant marquée à confirmer.
- Avant de prétendre à un déploiement, ajouter les fichiers de configuration expurgés, une maquette Packet Tracer réelle et des preuves datées et authentiques.

La référence de présentation est le dépôt [BXJ Lab Infrastructure — Module 5](https://github.com/shadailesenge/bxj-lab-infrastructure). Seule sa hiérarchie documentaire sert de modèle; ses équipements, scripts et résultats ne sont pas transposés à ce Module 7.
