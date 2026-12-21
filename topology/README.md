# Topologie — Module 6

## Vue physique

![Topologie Packet Tracer](../captures/cap-01.png)

*Capture `cap-01` : vue logique et physique des trois sites en chaîne.*

## Description des liens

| Liaison | Équipement A | IP / interface A | Équipement B | IP / interface B |
|---|---|---|---|---|
| WAN A-B | R1-SITE-A | `10.0.12.1` / `Gi0/1` | R2-SITE-B | `10.0.12.2` / `Gi0/1` |
| WAN B-C | R2-SITE-B | `10.0.23.1` / `Gi0/2` | R3-SITE-C | `10.0.23.2` / `Gi0/1` |

Chaque site possède un routeur, un switch de distribution et un switch d'accès reliés par un trunk 802.1Q. Le VLAN natif annoncé est `999`.

## Équipements

| Site | Routeur | Distribution | Accès |
|---|---|---|---|
| A | R1-SITE-A | SW-DIST-A | SW-ACC-A |
| B | R2-SITE-B | SW-DIST-B | SW-ACC-B |
| C | R3-SITE-C | SW-DIST-C | SW-ACC-C |

La maquette source reste dans [Module_6.pkt](../maquette/Module_6.pkt).
