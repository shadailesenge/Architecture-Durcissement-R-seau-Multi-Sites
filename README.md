# Infrastructure Réseau Multi-Sites — BXJ Technologies (Module 6)

Conception, déploiement, sécurisation et audit d’une infrastructure réseau multi-sites sous **Cisco Packet Tracer** pour **BXJ Technologies** (`Site A ↔ Site B ↔ Site C`).

![Module 6](https://img.shields.io/badge/Module-6-12365A?style=flat-square)
![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square)
![Topologie](https://img.shields.io/badge/Topologie-A%E2%86%94B%E2%86%94C-D69A25?style=flat-square)
![Preuves](https://img.shields.io/badge/Captures-31-24877E?style=flat-square)

- **Auteur :** LESENGE NGANI SHADAI
- **Équipements :** 3 routeurs Cisco `2911` · 6 commutateurs Cisco `2960` (Distribution & Accès) · Points d’accès Wi-Fi · Serveurs TFTP · Terminaux
- **Technologies :** VLANs `802.1Q`, VLAN natif `999`, `Port-Security`, *Router-on-a-Stick*, DHCP avec exclusions, Wi-Fi `WPA2-PSK AES`, routage statique strict (zéro `0.0.0.0/0`), ACLs étendues & standard, `SSHv2` (`RSA 2048`), sauvegarde TFTP.

---

## Arborescence du dépôt

```text
.
├── README.md
├── docs/
│   ├── Rapport_Technique_BXJ_Module6.pdf      # Dossier technique complet prêt à remettre
│   ├── Rapport_Technique_BXJ_Module6.html     # Source HTML imprimable (schémas SVG + captures)
│   └── Rapport_Technique_BXJ_Module6.md       # Version Markdown lisible sur GitHub
├── configs/
│   ├── site-a/
│   │   ├── R1-SITE-A.txt                      # Config complète Router-on-a-Stick, DHCP, WAN, ACL, SSH
│   │   ├── SW-DIST-A.txt                      # Config complète VLANs, Trunks 999, SVI, SSH
│   │   └── SW-ACC-A.txt                       # Config complète VLANs, Port-Security, Shutdown, SVI, SSH
│   ├── site-b/
│   │   ├── R2-SITE-B.txt                      # Routeur pivot + ACL_PRINT_SITE_B corrigée
│   │   ├── SW-DIST-B.txt
│   │   └── SW-ACC-B.txt
│   ├── site-c/
│   │   ├── R3-SITE-C.txt                      # Config conforme au plan officiel 10.10.x.x
│   │   ├── SW-DIST-C.txt
│   │   ├── SW-ACC-C.txt
│   │   └── variante-10.0-si-conservee.txt     # Correctifs de routage/ACL si Site C reste en 10.0.x.x
│   └── commandes-verification-et-tftp.txt     # Commandes show, tests SSH/ACL/ping et export TFTP
├── captures/
│   └── cap-01.png ... cap-31.png              # 31 captures issues de la maquette Packet Tracer
└── maquette/
    └── Module_6.pkt                           # Fichier Cisco Packet Tracer de travail
```

---

## Architecture & Plan d’adressage synthétique

```text
[R1-SITE-A] Gi0/1 ── 10.0.12.0/30 ── Gi0/1 [R2-SITE-B] Gi0/2 ── 10.0.23.0/30 ── Gi0/1 [R3-SITE-C]
     │ Gi0/0 (Trunk, natif 999)                 │ Gi0/0 (Trunk, natif 999)                 │ Gi0/0
[SW-DIST-A]                                [SW-DIST-B]                                [SW-DIST-C]
     │ Gi0/2 ↔ Gi0/1                            │ Gi0/2 ↔ Gi0/1                            │ Gi0/2 ↔ Gi0/1
[SW-ACC-A]                                 [SW-ACC-B]                                 [SW-ACC-C]
```

| Site | Préfixe officiel | VLAN 10 (`DATA_PC`) | VLAN 20 (`SERVERS`) | VLAN 30 (`WIFI_AP`) | VLAN 40 (`PRINTERS`) | VLAN 60 (`CCTV_CAM`) | VLAN 999 (`NATIVE_SEC`) |
|---|---|---|---|---|---|---|---|
| **Site A** | `192.168` | `.10.0/24` (Admin `.2`) | `.20.0/24` (TFTP `.10`) | `.30.0/24` (Wi-Fi `BXJ`) | `.40.0/24` (PRN `.10`) | `.60.0/24` (CAM `.11–12`) | Non routé |
| **Site B** | `172.16` | `.10.0/24` (Admin `.2`) | `.20.0/24` (TFTP `.10`) | `.30.0/24` (Wi-Fi `BXJ`) | `.40.0/24` (PRN `.10`) | `.60.0/24` (CAM `.11–12`) | Non routé |
| **Site C** | `10.10` | `.10.0/24` (DHCP `≥ .21`) | `.20.0/24` (TFTP `.10`) | `.30.0/24` (Wi-Fi `BXJ`) | `.40.0/24` (PRN `.10`) | `.60.0/24` (CAM `.11–12`) | Non routé |

---

## Architecture principale

![Vue Packet Tracer — chaîne A, B, C](captures/cap-01.png)

*Capture `cap-01` : topologie physique Module 6 avec trois sites reliés en chaîne, liens actifs, switches d'accès/distribution, routeurs 2911 et terminaux.*

### État des équipements

| Site | Routeur | Switch distribution | Switch accès | VLAN locaux |
|---|---|---|---|---|
| **A** | `R1-SITE-A` | `SW-DIST-A` | `SW-ACC-A` | 10, 20, 30, 40, 60, 999 |
| **B** | `R2-SITE-B` | `SW-DIST-B` | `SW-ACC-B` | 10, 20, 30, 40, 60, 999 |
| **C** | `R3-SITE-C` | `SW-DIST-C` | `SW-ACC-C` | 10, 20, 30, 40, 60, 999 |

## Contrôles techniques documentés

| Domaine | Niveau dans les preuves | Preuve principale |
|---|---|---|
| Topologie et liens | Trois liens verts; Wi-Fi actif | [`cap-01.png`](captures/cap-01.png) |
| Trunks 802.1Q | VLAN natif 999 observé sur les switchs de distribution | [`cap-11.png`](captures/cap-11.png), [`cap-12.png`](captures/cap-12.png), [`cap-13.png`](captures/cap-13.png) |
| Routage statique | Aucun route par défaut observé | [`cap-14.png`](captures/cap-14.png), [`cap-15.png`](captures/cap-15.png), [`cap-16.png`](captures/cap-16.png) |
| SSH | Sessions autorisées/refusées observées | [`cap-17.png`](captures/cap-17.png) à [`cap-20.png`](captures/cap-20.png) |
| ACL imprimantes | Résultats locaux/distants et points à corriger documentés | [`cap-21.png`](captures/cap-21.png) à [`cap-26.png`](captures/cap-26.png) |
| TFTP et connectivité | Sauvegardes et pings multi-sites observés | [`cap-27.png`](captures/cap-27.png) à [`cap-31.png`](captures/cap-31.png) |

**Statut réel :** plusieurs domaines sont prouvés par les 31 captures, tandis que le rapport signale des écarts à corriger (`port-security` résiduel, sous-interface 999 sur R1, DNS et variante de préfixe du Site C). Ces écarts ne sont pas masqués.

## Déploiement & Vérification rapide

1. Appliquer d’abord les configurations **Switchs** (`SW-DIST-*` puis `SW-ACC-*`) en veillant à ne jamais activer `port-security` sur `Gi0/1` (Trunk) ni sur `Fa0/4` (AP Wi-Fi).
2. Appliquer les configurations **Routeurs** (`R1`, `R2`, `R3`) — noter la saisie interactive `2048` après `crypto key generate rsa`.
3. Vérifier chaque couche avec `configs/commandes-verification-et-tftp.txt`.
4. Consulter [`docs/Rapport_Technique_BXJ_Module6.md`](docs/Rapport_Technique_BXJ_Module6.md) (ou le PDF) pour l’audit complet, les justifications théoriques et la liste des derniers écarts à corriger avant soumission finale.
