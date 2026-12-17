# BXJ Technologies — Architecture & Durcissement Réseau Multi-Sites

![Topologie Multi-Sites BXJ Technologies](assets/01-topologie-multisite.png)

Conception, déploiement et sécurisation d'une infrastructure réseau d'entreprise reliant **3 sites en chaîne (`Site A ↔ Site B ↔ Site C`)** sous Cisco Packet Tracer (**Routeurs Cisco 2911**, **Commutateurs Cisco 2960**).

> **Hygiène Cybersécurité :** Toutes les configurations et documentations de ce dépôt ont été assainies avant publication (aucun secret, mot de passe ou chemin système local exposé). Voir [SECURITY.md](SECURITY.md).

---

## Objectifs d'architecture & mesures de sécurité (Defense in Depth)

- **Segmentation stricte (Couche 2 / 3) :** 5 VLANs métiers (`DATA_PC`, `SERVERS`, `WIFI_AP`, `PRINTERS`, `CCTV_CAM`) routés en *Router-on-a-Stick* (`IEEE 802.1Q`).
- **Protection contre le VLAN Hopping (Double Tagging) :** VLAN natif dédié et non routé (`VLAN 999 - NATIVE_SEC`) sur l'ensemble des trunks + mise en `shutdown` de tous les ports inutilisés.
- **Contrôle d'accès physique (Couche 2) :** `Port-Security` (`maximum 2`, `sticky`, `violation restrict`) sur les ports terminaux filaires, tout en l'excluant volontairement du port de l'AP Wi-Fi (`Fa0/4`) afin d'éviter le blocage des clients sans fil.
- **Routage WAN déterministe sans fuite de trafic :** Liens WAN `/30` (`10.0.12.0/30` et `10.0.23.0/30`) avec routage statique explicite par sous-réseau et **zéro route par défaut (`0.0.0.0/0`)**.
- **Moindre privilège & filtrage :**
  - ACL étendues appliquées en sortie sur le VLAN Imprimantes : impression autorisée en intra-site uniquement, bloquée depuis les sites distants.
  - Administration durcie en **SSHv2 (clé RSA 2048 bits)**, `enable secret`, `exec-timeout 0 30` sur Console/VTY, et accès SSH restreint par ACL aux seuls postes d'administration autorisés (Sites A et B).
- **Wi-Fi sécurisé & Résilience :** SSID `BXJ` en `WPA2-PSK AES` (`2.4 GHz`) et sauvegarde centralisée des configurations sur 3 serveurs TFTP dédiés.

---

## Plan d'adressage IP (VLSM)

### Interconnexions WAN (`/30`)

| Liaison | Sous-réseau | Extrémité A | IP A | Extrémité B | IP B |
|---|---|---|---|---|---|
| **WAN A ↔ B** | `10.0.12.0/30` | `R1-SITE-A` (`Gi0/1`) | `10.0.12.1` | `R2-SITE-B` (`Gi0/1`) | `10.0.12.2` |
| **WAN B ↔ C** | `10.0.23.0/30` | `R2-SITE-B` (`Gi0/2`) | `10.0.23.1` | `R3-SITE-C` (`Gi0/1`) | `10.0.23.2` |

### Plan VLAN par site (`P` = `192.168` pour A, `172.16` pour B, `10.10` pour C)

| VLAN | Nom | Sous-réseau | Passerelle | Attribution / Politique |
|---|---|---|---|---|
| **10** | `DATA_PC` | `P.10.0/24` | `P.10.1` | DHCP (`≥ .21`) ; `PC-ADMIN-A/B` en statique `.2` |
| **20** | `SERVERS` | `P.20.0/24` | `P.20.1` | Statique pur : `SW-DIST` `.2`, `SW-ACC` `.3`, `SRV-TFTP` `.10` |
| **30** | `WIFI_AP` | `P.30.0/24` | `P.30.1` | DHCP (`≥ .21`) pour postes sans fil (`WPA2-PSK AES`) |
| **40** | `PRINTERS` | `P.40.0/24` | `P.40.1` | Statique `.10` (filtré par ACL : local uniquement) |
| **60** | `CCTV_CAM` | `P.60.0/24` | `P.60.1` | Caméras statiques `.11` et `.12` |
| **999** | `NATIVE_SEC` | Non routé | — | VLAN natif dédié des trunks 802.1Q |

---

## Preuves de validation (extraits)

| Vérification | Preuve visuelle |
|---|---|
| Trunks 802.1Q & VLAN natif `999` (`SW-DIST-B`) | ![Trunks 802.1Q](assets/02-trunks-8021q-vlan999.png) |
| Routage statique sans route par défaut (`R2-SITE-B`) | ![Routage statique](assets/03-routage-statique-r2.png) |
| ACL Imprimantes (`ACL_PRINT_SITE_A` sur `R1-SITE-A`) | ![ACL Imprimante](assets/04-acl-filtrage-imprimante-r1.png) |
| Accès SSH autorisé (`PC-ADMIN-A` → `R1`) vs refusé (`Site C`) | ![SSH Autorisé](assets/05-ssh-admin-autorise.png) ![SSH Refusé](assets/06-ssh-acces-refuse-site-c.png) |

---

## Retours d'expérience (Troubleshooting réel)

1. **Incompatibilité radio Wi-Fi (`5 GHz` vs `2.4 GHz`) :** Un laptop client restait bloqué en APIPA (`169.254.x.x`) malgré une passphrase correcte. L'Access Point émettait sur `5 GHz` face à une carte `Linksys WPC300N` limitée au `2.4 GHz`. Basculement sur `2.4 GHz` → association et bail DHCP immédiats.
2. **`Port-Security` appliqué sur un lien Trunk (`err-disable`) :** L'activation par erreur de `port-security` sur `Gi0/1` d'un switch d'accès provoquait des violations MAC et coupait le routage inter-VLAN. Retrait complet sur les uplinks trunks et application stricte aux seuls ports d'accès filaires (`Fa0/1–3`, `Fa0/5–7`).
3. **Ordre d'évaluation des ACL Cisco IOS :** Validation du placement impératif des règles `deny` inter-sites **avant** la règle finale `permit ip any any` pour éviter tout contournement implicite du filtrage imprimantes.

---

## Structure du dépôt

```text
bxj-multisite-network-hardening/
├── README.md                              # Présentation et documentation principale
├── SECURITY.md                            # Politique d'assainissement des secrets
├── topology/
│   └── BXJ_3Sites_Architecture.pkt        # Maquette Cisco Packet Tracer
├── configs/
│   ├── README.md                          # Guide d'utilisation des templates IOS
│   ├── site-a/                            # R1-SITE-A, SW-DIST-A, SW-ACC-A
│   ├── site-b/                            # R2-SITE-B, SW-DIST-B, SW-ACC-B
│   └── site-c/                            # R3-SITE-C, SW-DIST-C, SW-ACC-C
├── docs/
│   └── Dossier_Technique_BXJ.md           # Dossier d'ingénierie & audit détaillé
└── assets/                                # Captures assainies et schémas
```

---

## Auteur

**LESENGE NGANI SHADAI** — Ingénierie Réseaux & Cybersécurité  
*Projet réalisé dans le cadre de la conception d'architectures d'entreprise sécurisées.*
