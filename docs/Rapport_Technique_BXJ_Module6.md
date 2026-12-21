# Dossier Technique d’Ingénierie Réseau — BXJ Technologies

**Projet :** Technique d’Infrastructure Réseau Multi-Sites (Module 6)  
**Environnement :** Cisco Packet Tracer · Routeurs Cisco 2911 · Commutateurs Cisco 2960  
**Topologie WAN :** 3 sites en chaîne (`Site A ↔ Site B ↔ Site C`)  
**Auteur / Chef de projet :** LESENGE NGANI SHADAI  
**Date :** Décembre 2026  

---

> **Règle de lecture des preuves :** Les figures `cap-01` à `cap-31` proviennent directement des captures Packet Tracer fournies. Les écarts observés lors de l’audit (ordre d’ACL sur `R2`, options DNS sur `Laptop1/Laptop2`, `port-security` résiduel sur `Gi0/1` dans les captures d’accès, sous-interface `Gi0/0.999` sur `R1`, préfixe `10.0` vs `10.10` sur le Site C et nomenclature TFTP `*-config`) sont documentés de façon transparente avec leurs correctifs exacts dans [`../configs/`](../configs/).

---

## 1. Synthèse exécutive

La maquette Cisco Packet Tracer met en place l’architecture hiérarchique complète sur trois sites reliés en chaîne autour du routeur pivot `R2-SITE-B` : tous les liens de la topologie sont actifs (**zéro voyant ambre**), les trois bornes sans fil diffusent le SSID `BXJ` et attribuent des adresses DHCP aux trois laptops, les trunks `802.1Q` des switchs de distribution utilisent le VLAN natif `999`, le routage statique fonctionne sans aucune route par défaut (`Gateway of last resort is not set`), les sessions SSH aboutissent depuis les postes d’administration `PC ADMIN 1` et `PC ADMIN 2` tout en étant rejetées depuis le Site C (`PC ADMIN 3`), l’inactivité console déconnecte automatiquement (`SW-DIST-B`), et 9 fichiers de sauvegarde ont été exportés vers les trois serveurs TFTP.

| Domaine | État | Éléments établis | Actions résiduelles |
|---|---|---|---|
| **Topologie physique** | Partiel | 3 sites en bus, liens verts, Wi-Fi actif | Afficher les noms de ports et uniformiser les noms d’hôtes |
| **Commutation & Trunks** | Partiel | Trunks `802.1Q` natif `999` confirmés sur `SW-DIST-A/B/C` | Produire `show vlan brief` et captures `show interfaces trunk` propres sur `SW-ACC-A/B/C` |
| **Sécurité Couche 2** | À corriger | `Fa0/1–3, Fa0/5–7` sécurisés (`Max 2`, `Restrict`) sur `SW-ACC-A` | Retirer `port-security` de `Gi0/1` sur les captures `SW-ACC-A/B/C` |
| **Router-on-a-Stick** | Partiel | Sous-interfaces actives sur `R1` et `R2` | Retirer `Gi0/0.999` (`192.168.99.1`) sur `R1` |
| **DHCP & Wi-Fi** | À corriger | Baux `.30.21` sur `Laptop0/1/2` | Corriger DNS de `R2` (`172.16.20.10`) et `R3` (`.20.10`), ajouter preuve PC filaire DHCP + `show ip dhcp binding` |
| **WAN & Routage statique** | Partiel | Pings inter-sites réussis (`TTL=126`/`127`), aucune route `0.0.0.0/0` | Harmoniser Site C en `10.10.x.x`, ajouter ping direct `A ↔ C` (`TTL=125`) et `show ip route static` de `R3` |
| **ACLs (Imprimantes & VTY)** | À corriger | `ACL_PRINT_SITE_A` (`4 matches`), `ACL_SSH_ADMIN` (`4 matches`), rejet SSH Site C | Replacer `permit ip any any` **après** les `deny` sur `R2` (`ACL_IMPRIMANTE_B`) ; capturer pings distants bloqués |
| **Durcissement & TFTP** | Partiel | SSH OK (`R1`, `R2`), timeout observé (`SW-DIST-B`), 9 fichiers TFTP | Renommer `*-config` en `*-CFG` et capturer `show ip ssh` + clé RSA `2048` |

---

## 2. Contexte, besoins et architecture

BXJ Technologies doit segmenter les flux internes (utilisateurs, serveurs, Wi-Fi, imprimantes, caméras IP), neutraliser les attaques de couche 2 (usurpation MAC, *Double Tagging* sur le VLAN 1, ports libres actifs), centraliser l’adressage dynamique tout en protégeant les plages fixes (`.1–.20`), interconnecter les trois sites en bus sans route par défaut, cloisonner les impressions par site, durcir l’administration via `SSHv2` (`RSA 2048`) et centraliser les sauvegardes sur TFTP.

```text
SITE A (192.168.x.0/24)          SITE B PIVOT (172.16.x.0/24)          SITE C (10.10.x.0/24)
[R1-SITE-A] Gi0/1 ──10.0.12.0/30── Gi0/1 [R2-SITE-B] Gi0/2 ──10.0.23.0/30── Gi0/1 [R3-SITE-C]
   │ Gi0/0 (Trunk 999)                      │ Gi0/0 (Trunk 999)                      │ Gi0/0
[SW-DIST-A]                              [SW-DIST-B]                              [SW-DIST-C]
   │ Gi0/2 ↔ Gi0/1                          │ Gi0/2 ↔ Gi0/1                          │ Gi0/2 ↔ Gi0/1
[SW-ACC-A]                               [SW-ACC-B]                               [SW-ACC-C]
   └─ Fa0/1..7 (V10,20,30,40,60)            └─ Fa0/1..7 (V10,20,30,40,60)            └─ Fa0/1..7 (V10,20,30,40,60)
```

---

## 3. Plan d’adressage IP (VLSM)

### 3.1 Liaisons WAN (`/30`)

| Liaison | Réseau | Masque | Extrémité 1 | Extrémité 2 | Câble |
|---|---|---|---|---|---|
| Site A ↔ Site B | `10.0.12.0/30` | `255.255.255.252` | `R1 Gi0/1 = 10.0.12.1` | `R2 Gi0/1 = 10.0.12.2` | Croisé |
| Site B ↔ Site C | `10.0.23.0/30` | `255.255.255.252` | `R2 Gi0/2 = 10.0.23.1` | `R3 Gi0/1 = 10.0.23.2` | Croisé |

### 3.2 Réseaux locaux par site (`P = 192.168` / `172.16` / `10.10`)

| VLAN | Nom | Réseau | Masque | Passerelle | Exclusion DHCP | Attribution |
|---|---|---|---|---|---|---|
| `10` | `DATA_PC` | `P.10.0/24` | `255.255.255.0` | `P.10.1` | `.1–.20` | DHCP `≥ .21` ; `PC-ADMIN-A/B` fixe `.2` |
| `20` | `SERVERS` | `P.20.0/24` | `255.255.255.0` | `P.20.1` | Statique pur | `SW-DIST` `.2`, `SW-ACC` `.3`, `SRV-TFTP` `.10` |
| `30` | `WIFI_AP` | `P.30.0/24` | `255.255.255.0` | `P.30.1` | `.1–.20` | DHCP `≥ .21` (`Laptop0/1/2`) |
| `40` | `PRINTERS` | `P.40.0/24` | `255.255.255.0` | `P.40.1` | `.1–.20` | Imprimante fixe `.10` |
| `60` | `CCTV_CAM` | `P.60.0/24` | `255.255.255.0` | `P.60.1` | `.1–.20` | Caméras fixes `.11` et `.12` |
| `999` | `NATIVE_SEC` | Non routé | — | — | — | VLAN natif des Trunks |

---

## 4. Explications techniques exigées

1. **802.1Q & Double Tagging :** IEEE 802.1Q insère un en-tête de 4 octets (`TPID 0x8100`, priorité 3 bits, DEI 1 bit, VLAN ID 12 bits) après la MAC source pour multiplexer plusieurs VLANs sur un trunk. Les trames du VLAN natif circulent sans étiquette. Si le VLAN natif reste sur `1`, un attaquant branché sur un port du VLAN `1` peut envoyer une trame doublement étiquetée (externe `1`, interne `20`) : le premier switch retire l’étiquette externe (native) et le second livre la trame dans le VLAN `20`. La parade consiste à dédier un VLAN natif inutilisé (`999`) aux deux bouts de chaque trunk et à couper (`shutdown`) tous les ports inutilisés.
2. **Interdiction de `0.0.0.0/0` :** Dans un WAN fermé sans Internet, une route par défaut masque les oublis de routage et crée des boucles de rebond entre routeurs jusqu’à expiration du TTL pour toute IP inconnue. Le routage statique explicite garantit une réponse immédiate `Destination host unreachable` en cas d’anomalie.
3. **Cheminement ICMP `Site A → Site C` :** `PC-A1` (`192.168.10.21`) envoie la trame à sa passerelle `R1` (`192.168.10.1`, VLAN `10`). `R1` décrémente le TTL (`128→127`) et route `10.10.20.0/24` via `10.0.12.2` (`R2`). `R2` décrémente (`127→126`) et route via `10.0.23.2` (`R3`). `R3` décrémente (`126→125`) et livre dans le VLAN `20` vers `SRV-TFTP-C` (`10.10.20.10`). Le retour emprunte le chemin symétrique (`R3 → R2 → R1`), soit 3 sauts routeurs (`TTL ≈ 125`).
4. **Telnet, mots de passe et Timeout 30 s :** Telnet et TFTP circulent en clair ; `service password-encryption` (type 7) reste réversible. Le durcissement repose sur `enable secret` / `username ... secret` (hash non réversible) et `SSHv2` (`RSA 2048`). Le délai `exec-timeout 0 30` ferme toute session console ou VTY inactive afin d’empêcher une prise de contrôle par rebond physique ou une saturation des lignes VTY.

---

## 5. Annexe — Captures d’écran examinées (`cap-01` à `cap-31`)

| Capture | Équipement / Vue | Constatation objective |
|---|---|---|
| `cap-01` | Topologie `Module 6.pkt` | 3 sites en chaîne, liens verts, liaisons Wi-Fi actives sur les 3 laptops |
| `cap-02` | `PC ADMIN 2` | IP `172.16.10.2`, masque `/24`, GW `172.16.10.1`, DNS `172.16.20.10` |
| `cap-03` | `PC ADMIN 1` | IP `192.168.10.2`, masque `/24`, GW `192.168.10.1`, DNS `192.168.20.10` |
| `cap-04` | `PC ADMIN 3` | IP `10.0.10.2`, GW `10.0.10.1`, DNS `10.0.20.10` *(écart `10.0` vs `10.10`)* |
| `cap-05` | `Laptop1` (Site B) | Bail DHCP `172.16.30.21`, GW `.30.1`, ⚠️ DNS `192.168.20.10` |
| `cap-06` | `Laptop0` (Site A) | Bail DHCP `192.168.30.21`, GW `.30.1`, DNS `192.168.20.10` |
| `cap-07` | `Laptop2` (Site C) | Bail DHCP `10.0.30.21`, GW `.30.1`, ⚠️ DNS `10.0.60.10` |
| `cap-08..10` | `SW-ACC-A/C/B` | `Fa0/1–3, Fa0/5–7` sécurisés sur A, mais `Gig0/1` encore visible en `Secure-shutdown` |
| `cap-11..13` | `SW-DIST-B/A/C` | Trunks `Gi0/1` et `Gi0/2` en `802.1q`, `trunking`, `Native vlan 999` |
| `cap-14..16` | `R2-SITE-B`, `R1-SITE-A` | `Gateway of last resort is not set`, routes statiques explicites ; ⚠️ `Gi0/0.999` sur `R1` |
| `cap-17..20` | SSH & Console | SSH OK sur `R2` et `R1` ; timeout console sur `SW-DIST-B` ; SSH rejeté sur `PC ADMIN 3` |
| `cap-21..26` | ACL & Pings imprimantes | Pings locaux `.40.10` OK (`TTL=127`) ; `ACL_PRINT_SITE_A` (`4 matches`), `ACL_SSH_ADMIN` (`4 matches`) ; ⚠️ ordre `ACL_IMPRIMANTE_B` sur `R2` |
| `cap-27..31` | TFTP & Pings multi-sites | 9 fichiers TFTP présents (`*-config`), pings `Laptop1` vers `10.0.20.10` (`TTL=126`), `192.168.20.10` (`TTL=126`), `172.16.20.10` (`TTL=127`) |
