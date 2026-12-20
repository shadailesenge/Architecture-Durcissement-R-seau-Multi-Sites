# Sécurité et publication

## État des artefacts

Le dépôt décrit deux maquettes de laboratoire, VMware/OPNsense et Cisco Packet Tracer. Il ne contient pas de configuration de pare-feu, d'export IOS, de fichier `.pkt`, de VM, de sauvegarde ou de capture opérationnelle. Les mesures de sécurité du README et du dessin sont des intentions à vérifier, pas des contrôles audités sur un équipement en service.

## Règles de publication

- Ne publier aucun mot de passe, clé privée, PSK, jeton, fichier `.env`, sauvegarde, données personnelles ou configuration non expurgée.
- Inspecter les fichiers `.pkt` et exports avant publication : ils peuvent embarquer des identifiants, secrets ou chemins locaux.
- Régénérer les clés et utiliser des secrets uniques avant toute réutilisation d'une maquette hors du laboratoire.
- Publier uniquement des captures authentiques, datées et expurgées; ne pas les présenter comme preuves si elles ne sont pas incluses.
- Garder VMware et Cisco séparés : le diagramme ne prévoit aucun lien L3 entre les deux maquettes.
- Les adresses utilisées sont des plages privées de laboratoire; vérifier les chevauchements avant un test réel.

## Contrôles à confirmer

### VMware / OPNsense

Confirmer l'affectation WAN/LAN, les règles stateful, la journalisation, les services DNS/DHCP, le blocage de SMB depuis CLIENTS et la politique d'accès d'administration. Aucun export de règles ou résultat de test n'est disponible.

### Cisco

Confirmer les trunks 802.1Q, le VLAN natif/parking 999, l'arrêt des ports inutilisés, le routage statique, les ACL imprimantes et l'accès SSH. Les ports série, règles ACL complètes, mots de passe et configurations ne sont pas fournis.

Ne pas considérer une fonction comme opérationnelle avant vérification dans une maquette isolée et ajout d'une preuve expurgée.
