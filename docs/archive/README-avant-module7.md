> **Archive historique — ne décrit pas l'architecture Module 7 actuellement documentée.** Cette version reprend la topologie en chaîne et le plan IP/VLAN antérieurs. Aucun fichier de configuration ni capture permettant de valider ces affirmations n'est présent dans le dépôt.

# BXJ Technologies - Architecture & durcissement réseau multi-sites

Étude d'architecture réseau sur trois sites, destinée à Cisco Packet Tracer (routeurs Cisco 2911 et commutateurs Cisco 2960 selon la description d'origine).

> **État vérifié localement :** le dépôt ne contient actuellement que ce README, `LICENSE`, `.gitignore` et `SECURITY.md`. Aucun fichier `.pkt`, aucune configuration IOS, capture, schéma ou dossier technique supplémentaire n'est présent. Toutes les affirmations techniques ci-dessous sont donc des informations rapportées par le README source, non des configurations ou résultats validés dans ce dépôt.

## Sommaire

- [Objectif](#objectif)
- [Topologie rapportée](#topologie-rapportée)
- [Plan d'adressage](#plan-dadressage)
- [Sécurité](#sécurité)
- [Preuves](#preuves)
- [Limites](#limites)
- [Structure réelle](#structure-réelle)

## Objectif

Présenter une segmentation de niveau entreprise reliant trois sites en chaîne (`A-B-C`) avec VLAN, routage inter-VLAN, routage statique WAN, filtrage d'imprimantes et durcissement IOS.

## Topologie rapportée

```mermaid
flowchart LR
  R1[R1-SITE-A] ---|WAN 10.0.12.0/30| R2[R2-SITE-B]
  R2 ---|WAN 10.0.23.0/30| R3[R3-SITE-C]
  R1 --- SA[SW-DIST-A / SW-ACC-A]
  R2 --- SB[SW-DIST-B / SW-ACC-B]
  R3 --- SC[SW-DIST-C / SW-ACC-C]
```

La topologie doit être considérée comme un modèle annoncé jusqu'à l'ajout d'une maquette `.pkt` vérifiable.

## Plan d'adressage

### Liens WAN

| Liaison | Réseau | Extrémité A | Extrémité B |
|---|---|---|---|
| A-B | `10.0.12.0/30` | `R1-SITE-A Gi0/1`: `10.0.12.1` | `R2-SITE-B Gi0/1`: `10.0.12.2` |
| B-C | `10.0.23.0/30` | `R2-SITE-B Gi0/2`: `10.0.23.1` | `R3-SITE-C Gi0/1`: `10.0.23.2` |

### VLAN

| VLAN | Nom rapporté | Motif de sous-réseau | Passerelle | Attribution |
|---|---|---|---|---|
| 10 | `DATA_PC` | `P.10.0/24` | `P.10.1` | DHCP à partir de `.21`; poste admin statique `.2` rapporté |
| 20 | `SERVERS` | `P.20.0/24` | `P.20.1` | Adresses statiques |
| 30 | `WIFI_AP` | `P.30.0/24` | `P.30.1` | DHCP sans fil |
| 40 | `PRINTERS` | `P.40.0/24` | `P.40.1` | Imprimante statique `.10` rapportée |
| 60 | `CCTV_CAM` | `P.60.0/24` | `P.60.1` | Caméras `.11` et `.12` rapportées |
| 999 | `NATIVE_SEC` | Non routé | - | VLAN natif 802.1Q annoncé |

`P` vaut `192.168` pour le site A, `172.16` pour le site B et `10.10` pour le site C. Les adresses finales des équipements doivent être confirmées dans les configurations réelles.

## Sécurité

Mesures rapportées à confirmer avec IOS :

- VLAN natif dédié 999 et non routé;
- ports physiques inutilisés en `shutdown`;
- Port Security sur les ports d'accès, non sur les trunks;
- SSHv2 avec restriction d'administration;
- ACL imprimantes appliquée en sortie sur le VLAN 40 selon la description;
- aucune route par défaut dans le modèle annoncé;
- exclusions de secrets et chemins locaux dans les fichiers publics.

## Retours d'expérience rapportés

Les éléments ci-dessous sont décrits dans le README d'origine, mais aucune capture ni configuration IOS permettant de les reproduire n'est présente :

1. Une carte Wi-Fi limitée au 2,4 GHz ne s'associait pas à un point d'accès configuré en 5 GHz; le passage en 2,4 GHz aurait permis l'association et l'obtention d'un bail DHCP.
2. Port Security aurait été appliqué par erreur sur un trunk, provoquant `err-disable`; la mesure corrective rapportée est de le réserver aux ports d'accès filaires.
3. Le placement des règles `deny` avant le `permit` final est décrit comme nécessaire pour le filtrage des imprimantes.

## Preuves

La [matrice de preuves](../Matrice-preuves.md) indique les contrôles à exécuter et leur statut réel. Aucun succès n'est revendiqué sans capture ou sortie datée.

## Limites

- Aucun test Packet Tracer n'a été exécuté dans le cadre de cette mise à jour documentaire.
- Les retours Wi-Fi, `err-disable`, ACL et SSH sont des retours rapportés, pas des preuves indépendantes incluses ici.

## Structure réelle

```text
.
|-- README.md
|-- LICENSE
|-- .gitignore
|-- SECURITY.md
|-- docs/
|   `-- Matrice-preuves.md
`-- topology/
    `-- README.md
```

Fichiers à collecter avant toute nouvelle revendication: `topology/*.pkt`, `configs/site-a/`, `configs/site-b/`, `configs/site-c/`, captures authentifiées sous `assets/`.
