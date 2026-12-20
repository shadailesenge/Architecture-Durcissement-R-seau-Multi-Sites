# Guide de reproduction — Module 7

Ce guide est un ordre de travail pour une maquette de laboratoire; ce n'est pas une procédure appliquée ni un export de configuration.

## Avant de commencer

1. Confirmer avec le formateur si les deux parties doivent être reproduites.
2. Confirmer les versions logicielles et modèles de matériel disponibles.
3. Isoler les réseaux de laboratoire et vérifier les chevauchements d'adresses privés.
4. Utiliser uniquement des comptes et secrets de laboratoire uniques; ne pas les publier.
5. Conserver les preuves datées dans un dossier de travail, puis expurger celles qui seront publiées.

## Partie 1 — VMware Workstation / OPNsense

1. Créer/configurer VMnet8 en NAT et VMnet2/VMnet3 en Host-Only selon le plan.
2. Ajouter à OPNsense une interface WAN sur VMnet8 et deux interfaces LAN sur VMnet2 et VMnet3.
3. Configurer les passerelles rapportées `192.168.100.1/24` et `192.168.150.1/24`.
4. Configurer SRV-AD01 `192.168.100.10/24` et SRV-LINUX `192.168.100.11/24`; confirmer les services et le domaine.
5. Définir DHCP clients `.40–.200`; la plage `.50–.200` côté serveurs est donnée comme option à confirmer.
6. Établir uniquement les règles de flux approuvées, en documentant interface, sens, service, source, destination et journalisation.
7. Suivre la [recette Partie 1](PLAN-DE-RECETTE.md). Vérifier que les VMnet ne sont pas présentés comme des trunks 802.1Q.

## Partie 2 — Cisco Packet Tracer

1. Confirmer le modèle routeur (2901 indiqué, ou autre matériel réellement utilisé) et les interfaces/modules série disponibles. Les ports série exacts ne figurent pas dans le schéma.
2. Créer les trois sites et leurs routeurs, switches distribution et switches d'accès 2960 selon la page 3 du [diagramme Draw.io](../../topology/Architecture_Module7_BXJ.drawio).
3. Reproduire les trois liaisons série `/30` exactement comme dans le tableau du README. Ne pas supprimer le lien A–C.
4. Créer les VLANs 10/20/30/40 et VLAN 999 selon les rôles décrits. Confirmer les ports et les interfaces avec le plan réel.
5. Configurer les trunks et sous-interfaces `G0/0` `.10/.20/.30/.40`; relever les IP exactes dans la configuration réelle avant de les documenter.
6. Définir le routage statique, DHCP, les ACL imprimantes, l'administration SSH et TFTP selon le cahier des charges confirmé.
7. Contrôler chaque point dans le [plan de recette](PLAN-DE-RECETTE.md), puis joindre les sorties ou captures réelles.

Les commandes Cisco listées dans le plan de recette sont des contrôles en lecture seule. Aucune commande de configuration IOS n'est fournie ici, car aucun export réel ne permet de confirmer les interfaces ou les paramètres exacts.
