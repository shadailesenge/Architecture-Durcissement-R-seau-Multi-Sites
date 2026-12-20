# Audit des incohérences — Module 7

## Périmètre audité

L'archive publique initiale contenait `.gitignore`, `LICENSE`, `README.md` et `SECURITY.md`. Aucun fichier `.pkt`, configuration IOS, export OPNsense/VMware, capture, script ou rapport technique n'était présent. Le diagramme fourni par le propriétaire contient trois pages Draw.io et décrit deux maquettes indépendantes.

La documentation du [Module 5](https://github.com/shadailesenge/bxj-lab-infrastructure) a été examinée comme référence de présentation (sommaire, architecture, tableaux, machines, preuves et séparation des limites); ses éléments techniques n'ont pas été copiés.

## Contradictions identifiées

| Élément | README publié avant Module 7 | Diagramme fourni | Décision documentaire |
|---|---|---|---|
| Topologie Cisco | Chaîne A–B–C avec deux liens | Triangle A–B, B–C et A–C | Le diagramme Module 7 est documenté comme conception rapportée; l'ancien modèle est archivé et clairement exclu de la nouvelle topologie. Aucune configuration ne permet de conclure quel plan a été déployé. |
| WAN | `10.0.12.0/30`, `10.0.23.0/30` | `172.16.0.0/30`, `172.16.0.4/30`, `172.16.0.8/30` | Les deux plans ne sont pas fusionnés. Le tableau Module 7 reprend les sous-réseaux et extrémités du dessin. |
| LAN Cisco | Préfixes modèles `192.168`, `172.16`, `10.10` par site | Sites `10.1.0.0/16`, `10.2.0.0/16`, `10.3.0.0/16`, avec `/24` par VLAN | La source Module 7 est transcrite sans prétendre qu'elle est configurée. |
| Rôles VLAN | 10 DATA, 20 SERVERS, 30 Wi-Fi, 40 PRINTERS, 60 CCTV | 10 PC/Admin, 20 Caméra, 30 Imprimante, 40 Serveur/TFTP/gestion | Les rôles du schéma sont utilisés pour les pages Module 7; VLAN 60/Wi-Fi demeurent dans l'archive historique uniquement. |
| Routeur Cisco | Cisco 2911 | Cisco 2901 « ou modèle validé » | Modèle réel à confirmer. Le README ne choisit pas entre les deux. |
| Identifiants routeur | R1/R2/R3-SITE-* | R-SITEA / R-SITEB / R-SITEC | Les noms du diagramme sont employés dans la section Module 7. |
| VMware/OPNsense | Absent du README antérieur | Partie 1 distincte : VMnet8, VMnet2, VMnet3 et OPNsense | Documentée comme un laboratoire indépendant, sans lien L3 avec la partie Cisco. |
| DNS de CLIENTS | Non décrit | Le dessin indiquait `.100.10` | Explicité en `192.168.100.10`, qui correspond à l'adresse de SRV-AD01 indiquée ailleurs dans le même dessin. |
| Domaine `bxj.lab` | Absent du README antérieur | Note indiquant qu'il existe déjà | La note nominative a été retirée; l'existence du domaine est marquée à confirmer, non présentée comme vérifiée. |

## Éléments à faire confirmer

1. Le diagramme Module 7 remplace-t-il définitivement l'ancienne architecture réseau en chaîne?
2. Quel modèle de routeur Cisco est réellement disponible dans Packet Tracer?
3. Quelles interfaces série exactes relient chaque routeur? Les noms ne figurent pas dans le diagramme.
4. Les switchs de distribution sont-ils réellement L3 et utilisés en L2? Quels modèles?
5. Quelles plages DHCP, adresses de serveurs, ports de switch et routes sont réellement configurés?
6. Quelle interface et quel sens d'application l'ACL imprimantes utilise-t-elle? Quels protocoles/ports?
7. Le domaine `bxj.lab` existe-t-il encore dans l'environnement de laboratoire? Le nom a-t-il été expurgé du schéma publié?
8. La partie VMware utilise-t-elle les interfaces/VMnet et règles décrits, et la consigne autorise-t-elle des segments Host-Only au lieu de vrais VLAN?

## Fichiers préservés

L'ancien [README](../archive/README-avant-module7.md), l'ancienne [topologie en chaîne](../archive/topologie-chain-avant-module7.md) et sa [matrice de preuves](../Matrice-preuves.md) sont conservés comme historique. Ils ne décrivent pas la conception Module 7 et ne constituent pas des preuves de déploiement.
