# Plan de recette — Module 7

**État initial :** aucun `.pkt`, export VMware/OPNsense, export IOS ou capture n'a été fourni. Chaque contrôle est donc « à exécuter ». Renseigner une preuve authentique, horodatée et expurgée avant de passer un statut à « réussi ».

## Partie 1 — VMware / OPNsense

| Contrôle | Prérequis | Action | Résultat attendu | Preuve à joindre | Statut |
|---|---|---|---|---|---|
| WAN | VMware NAT et OPNsense démarrés | Relever l'adresse WAN et la route | Bail DHCP et route amont attendus | Capture OPNsense expurgée | À exécuter |
| Réseau SERVEURS | VMnet2 et interface OPNsense définis | Vérifier `192.168.100.1/24`, SRV-AD01 `.10`, SRV-LINUX `.11` | Adresses cohérentes et connectivité prévue | Capture IP/config | À exécuter |
| Réseau CLIENTS | VMnet3 et DHCP prévus | Obtenir un bail et relever passerelle/DNS | Bail `.40–.200`, passerelle `.150.1`, DNS `192.168.100.10` | `ipconfig /all` expurgé | À exécuter |
| Isolation L2 | VMnet2/3 configurés Host-Only | Vérifier l'absence de pont involontaire | Segments séparés; aucun tag 802.1Q revendiqué | Paramètres réseau VMware | À exécuter |
| Domaine/DNS | Domaine confirmé par propriétaire | Résoudre le nom de domaine et tester la jonction d'un client de test | Résolution AD, jonction seulement si autorisée | Sortie expurgée | À exécuter |
| Accès serveur | Règles OPNsense et comptes de test | Tester DNS/Kerberos/LDAP/SYSVOL, RDP et SSH prévus | Seuls les flux autorisés fonctionnent | Captures règles + tests | À exécuter |
| Blocage SMB | Règle de refus définie | Depuis CLIENT-01, tester TCP/445 vers SRV-LINUX | Refus observé et journalisé | Capture règle et journal expurgés | À exécuter |
| NAT / filtrage web | Règle/témoin défini | Tester un accès Internet témoin avant/après règle | Résultat conforme à la règle documentée | Capture datée | À exécuter |

## Partie 2 — Cisco Packet Tracer

| Contrôle | Prérequis | Action / commande | Résultat attendu | Preuve à joindre | Statut |
|---|---|---|---|---|---|
| Matériel/interfaces | Modèle et interfaces relevés | Inventorier les routeurs, modules série et switches | Noms/modèles cohérents avec la maquette réelle | Capture d'inventaire | À exécuter |
| VLAN | Configuration IOS présente | `show vlan brief` | VLAN 10/20/30/40/999 et rôles documentés | Sortie datée | À exécuter |
| Trunks | Liens routeur/distribution/accès configurés | `show interfaces trunk` | VLANs attendus et VLAN natif 999 | Sortie datée | À exécuter |
| Inter-VLAN | Sous-interfaces configurées | `show ip interface brief`; tests depuis clients de test | Passerelles `.1` accessibles | Sortie et captures | À exécuter |
| WAN série | Les trois liens présents | `show ip interface brief`; tests IP par extrémité | Adresses `.1/.2`, `.5/.6`, `.9/.10` accessibles | Sortie datée | À exécuter |
| Routage statique | Configuration présente sur chaque routeur | `show ip route` | Routes vers les VLAN distants; vérifier le nombre de routes annoncé | Sortie par routeur | À exécuter |
| DHCP | Étendues réellement définies | Renouveler un bail sur chaque VLAN utilisateur | Adresse, passerelle et DNS du VLAN prévus | Sortie client expurgée | À exécuter |
| ACL imprimantes | ACL et intention documentées | `show access-lists`; tester impression locale et depuis un site distant | Local autorisé, inter-sites refusé selon la politique | Compteurs ACL et résultats | À exécuter |
| SSH/Telnet | ACL d'administration présente | Tester SSH depuis admin prévu et refusé; tenter Telnet | SSH selon moindre privilège, Telnet refusé | Capture authentique expurgée | À exécuter |
| Ports inutilisés | Liste de ports confirmée | `show interfaces status`; inspecter configuration | Ports arrêtés et affectation parking conforme | Sortie datée | À exécuter |
| TFTP | Serveur et transfert de test autorisés | Tester sauvegarde d'une configuration expurgée | Transfert réussi sans divulgation de secrets | Fichier de test expurgé/log | À exécuter |

Ne pas exécuter d'action destructive ou sur une infrastructure réelle sans autorisation explicite. Les validations de réseau ne sont pas exécutées pendant cette mise à jour documentaire.
