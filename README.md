# BXJ Technologies - Architecture réseau multi-sites

![Module 6](https://img.shields.io/badge/Module-6-12365A?style=flat-square)
![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square)
![Topologie](https://img.shields.io/badge/Topologie-A%E2%86%94B%E2%86%94C-D69A25?style=flat-square)
![Preuves](https://img.shields.io/badge/Captures-31-24877E?style=flat-square)
![Licence](https://img.shields.io/badge/Licence-MIT-6B7280?style=flat-square)

Projet de segmentation, durcissement et interconnexion de trois sites BXJ Technologies dans Cisco Packet Tracer.

**Auteur :** LESENGE NGANI SHADAI
**Équipement annoncé :** Cisco 2911, commutateurs Cisco 2960, AP Wi-Fi, serveurs TFTP
**Technologies :** 802.1Q, VLAN, DHCP, routage statique, ACL, SSHv2, Port Security, TFTP

> **Lecture des preuves :** les 31 captures sont issues de la maquette Packet Tracer fournie. Elles documentent à la fois les contrôles observés et les écarts encore visibles. Aucun résultat n'est présenté comme entièrement corrigé tant qu'il n'est pas étayé par une sortie ou capture actualisée.

## Sommaire

- [Présentation](#présentation)
- [Objectif et périmètre](#objectif-et-périmètre)
- [Architecture](#architecture)
- [Plan d'adressage](#plan-dadressage)
- [VLAN et flux](#vlan-et-flux)
- [Durcissement](#durcissement)
- [Preuves](#preuves)
- [Dossier technique](#dossier-technique)
- [Reproduction](#reproduction)
- [Structure du dépôt](#structure-du-dépôt)
- [Limites et écarts](#limites-et-écarts)
- [Sécurité](#sécurité)
- [Licence](#licence)

## Présentation

Ce dépôt contient une maquette Cisco Packet Tracer du Module 6 et ses artefacts de validation :

- trois sites reliés en chaîne `Site A ↔ Site B ↔ Site C`;
- segmentation VLAN sur les switches de distribution et d'accès;
- routage inter-VLAN sur chaque routeur;
- routage statique strict sans route par défaut;
- ACL pour le filtrage des imprimantes;
- administration SSHv2;
- Port Security sur les ports d'accès;
- sauvegarde des configurations vers des serveurs TFTP.

## Objectif et périmètre

### Objectif

Fournir une infrastructure pédagogique segmentée, traçable et reproductible pour un environnement de laboratoire.

### Dans le périmètre

- architecture physique et logique;
- adressage des réseaux locaux et WAN;
- configurations routeurs et switches;
- captures Packet Tracer;
- procédures de vérification et de sauvegarde.

### Hors périmètre

- déploiement sur équipement Cisco réel;
- validation de performance ou disponibilité en production;
- fonctionnement réel d'un fournisseur Internet;
- garantie qu'une configuration recommandée est déjà appliquée dans la maquette.

## Architecture

```mermaid
flowchart LR
  subgraph SA["SITE A — 192.168.0.0/16"]
    RA["R1-SITE-A"]
    SDA["SW-DIST-A"]
    SAA["SW-ACC-A"]
    RA ---|"Gi0/0 · trunk 802.1Q"| SDA
    SDA ---|"trunk"| SAA
  end
  subgraph SB["SITE B — 172.16.0.0/16"]
    RB["R2-SITE-B"]
    SDB["SW-DIST-B"]
    SAB["SW-ACC-B"]
    RB ---|"Gi0/0 · trunk 802.1Q"| SDB
    SDB ---|"trunk"| SAB
  end
  subgraph SC["SITE C — 10.10.0.0/16"]
    RC["R3-SITE-C"]
    SDC["SW-DIST-C"]
    SAC["SW-ACC-C"]
    RC ---|"Gi0/0 · trunk 802.1Q"| SDC
    SDC ---|"trunk"| SAC
  end
  RA ---|"A–B · 10.0.12.0/30"| RB
  RB ---|"B–C · 10.0.23.0/30"| RC
  classDef router fill:#DCEAF7,stroke:#4A7FA8,color:#173A5E,stroke-width:2px
  classDef switch fill:#DDF2EF,stroke:#3D9B91,color:#184A46
  classDef wan fill:#FFF0C7,stroke:#D69A25,color:#664400
  class RA,RB,RC router
  class SDA,SDB,SDC,SAA,SAB,SAC switch
```

La vue détaillée de la topologie est disponible dans [topology/README.md](topology/README.md). La capture principale est [captures/cap-01.png](captures/cap-01.png).

## Plan d'adressage

### Interconnexions WAN

| Liaison | Réseau | Masque | Extrémité A | Extrémité B |
|---|---|---|---|---|
| A ↔ B | `10.0.12.0/30` | `255.255.255.252` | `R1-SITE-A Gi0/1` = `10.0.12.1` | `R2-SITE-B Gi0/1` = `10.0.12.2` |
| B ↔ C | `10.0.23.0/30` | `255.255.255.252` | `R2-SITE-B Gi0/2` = `10.0.23.1` | `R3-SITE-C Gi0/1` = `10.0.23.2` |

### VLAN locaux

`P` représente le préfixe du site : `192.168` en A, `172.16` en B et `10.10` en C.

| VLAN | Nom | Sous-réseau | Passerelle | Utilisation |
|---|---|---|---|---|
| 10 | `DATA_PC` | `P.10.0/24` | `P.10.1` | postes PC et administration |
| 20 | `SERVERS` | `P.20.0/24` | `P.20.1` | switches et serveurs TFTP |
| 30 | `WIFI_AP` | `P.30.0/24` | `P.30.1` | clients Wi-Fi |
| 40 | `PRINTERS` | `P.40.0/24` | `P.40.1` | imprimantes |
| 60 | `CCTV_CAM` | `P.60.0/24` | `P.60.1` | caméras |
| 999 | `NATIVE_SEC` | Non routé | - | VLAN natif 802.1Q |

Les plages fixes sont exclues du DHCP sur les VLAN 10, 30, 40 et 60. Les adresses finales des équipements doivent être vérifiées dans les fichiers de configuration avant toute modification.

## VLAN et flux

### Flux autorisés

- accès intra-site aux imprimantes via les sous-réseaux locaux;
- SSH depuis `192.168.10.2` et `172.16.10.2` vers les routeurs administrables;
- routage inter-VLAN sur chaque routeur;
- sauvegarde TFTP vers les serveurs de chaque site;
- connectivité inter-sites prévue selon les routes statiques.

### Flux refusés ou à corriger

- imprimantes distantes depuis les autres sites;
- Telnet sur les lignes VTY;
- SSH depuis les postes non autorisés;
- accès aux VLAN natif ou ports inutilisés;
- route par défaut `0.0.0.0/0`, volontairement absente.

L'ACL imprimante doit être vérifiée en sortie sur la sous-interface correcte. L'ordre des règles du Site B est signalé comme à corriger dans le rapport.

## Durcissement

Mesures prévues ou observées :

- VLAN natif dédié `999`;
- ports inutilisés en `shutdown`;
- Port Security sur ports d'accès, avec contrôle `maximum 2` et `restrict`;
- SSHv2 avec clés RSA 2048;
- authentification locale et ACL VTY;
- délais `exec-timeout`;
- mots de passe remplacés par des placeholders dans les fichiers publiés;
- aucune route par défaut dans le routage annoncé.

Ces éléments ne sont pas tous intégralement validés : les écarts sont listés dans [SECURITY.md](SECURITY.md).

## Preuves

La [matrice de preuves](docs/MATRICE-PREUVES.md) sépare chaque contrôle de son statut réel.

| Domaine | Niveau dans les captures | Preuves |
|---|---|---|
| Topologie | 3 sites en chaîne, liens actifs, Wi-Fi actif | [cap-01.png](captures/cap-01.png) |
| Trunks 802.1Q | Trunks et VLAN natif observés | [cap-11.png](captures/cap-11.png), [cap-12.png](captures/cap-12.png), [cap-13.png](captures/cap-13.png) |
| Routage statique | Sorties observées sans route par défaut | [cap-14.png](captures/cap-14.png), [cap-15.png](captures/cap-15.png), [cap-16.png](captures/cap-16.png) |
| SSH | Autorisé/refusé selon les postes observés | [cap-17.png](captures/cap-17.png) à [cap-20.png](captures/cap-20.png) |
| ACL imprimantes | Résultats locaux/distants et correction ACL à effectuer | [cap-21.png](captures/cap-21.png) à [cap-26.png](captures/cap-26.png) |
| TFTP et connectivité | Sauvegardes et pings multi-sites | [cap-27.png](captures/cap-27.png) à [cap-31.png](captures/cap-31.png) |

## Dossier technique

- [Rapport Markdown](docs/Rapport_Technique_BXJ_Module6.md)
- [Rapport HTML](docs/Rapport_Technique_BXJ_Module6.html)
- [Rapport PDF](docs/Rapport_Technique_BXJ_Module6.pdf)
- [Matrice de preuves](docs/MATRICE-PREUVES.md)
- [Topologie](topology/README.md)

Le rapport décrit les écarts observés : Port Security résiduel sur `Gi0/1`, sous-interface `Gi0/0.999` sur R1, DNS du Site C, variantes `10.0`/`10.10`, ACL R2 et nomenclature TFTP.

## Reproduction

1. Ouvrir [maquette/Module_6.pkt](maquette/Module_6.pkt) dans Cisco Packet Tracer.
2. Restaurer les fichiers texte sous `configs/` après remplacement des placeholders par des secrets uniques locaux.
3. Appliquer les switchs avant les routeurs.
4. Vérifier les VLANs et trunks avec `show vlan brief` et `show interfaces trunk`.
5. Vérifier les routes avec `show ip route` et `show ip route static`.
6. Vérifier les ACL avec `show access-lists`.
7. Tester les SSH autorisés/refusés et les impressions locales/distantes.
8. Exécuter les contrôles de [configs/commandes-verification-et-tftp.txt](configs/commandes-verification-et-tftp.txt).
9. Sauvegarder vers TFTP uniquement après avoir contrôlé les noms et chemins de test.

Ne pas publier les mots de passe remplacés ni les captures contenant des identifiants réels.

## Structure du dépôt

```text
.
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── topology/
│   └── README.md
├── configs/
│   ├── site-a/
│   ├── site-b/
│   ├── site-c/
│   └── commandes-verification-et-tftp.txt
├── docs/
│   ├── MATRICE-PREUVES.md
│   ├── Rapport_Technique_BXJ_Module6.md
│   ├── Rapport_Technique_BXJ_Module6.html
│   └── Rapport_Technique_BXJ_Module6.pdf
├── captures/
│   └── cap-01.png ... cap-31.png
└── maquette/
    └── Module_6.pkt
```

## Limites et écarts

- aucune sortie ou capture datée ne valide une correction déjà effectuée hors des captures fournie;
- le Site C contient une variante `10.0.x.x` dans certaines observations, alors que le plan officiel utilise `10.10.x.x`;
- le Port Security résiduel sur un port physique doit être retiré/retesté;
- l'ordre des règles ACL du Site B doit être revalidé;
- les noms de sauvegarde TFTP restent à harmoniser;
- Packet Tracer doit être exécuté localement pour obtenir une nouvelle preuve datée.

## Sécurité

Consulter [SECURITY.md](SECURITY.md). Les configurations publiées ont été assainies avec des placeholders non fonctionnels. Toute réutilisation exige des secrets uniques et une validation locale.

## Licence

Distribué sous licence [MIT](LICENSE).
