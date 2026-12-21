# Sécurité du dépôt — Module 6

## État des artefacts

Le dépôt contient une maquette Cisco Packet Tracer, 31 captures authentiques, des configurations IOS assainies, des commandes de vérification et un dossier technique Module 6. Les captures montrent une topologie en chaîne `A–B–C` et sont conservées comme preuves de laboratoire.

## Règles de publication

- Ne publier aucun mot de passe, secret `enable`, clé privée, PSK Wi-Fi, fichier `.env`, donnée personnelle ou export réel contenant des identifiants.
- Les configurations présentes utilisent les placeholders `<ENABLE_SECRET>` et `<ADMIN_SECRET>` à remplacer sur une maquette locale.
- Ne conserver aucun chemin système ou nom d'utilisateur de machine hôte dans les exports.
- La maquette `.pkt` doit rester isolée du réseau de production. Tout changement de mot de passe ou de clé doit être réalisé localement.
- Les captures doivent rester dans leur état expurgé; ne pas publier d'adresse publique ou d'identifiant non nécessaire.

## Écarts documentés

Le rapport technique conserve les écarts observés au lieu de les présenter comme corrigés:

- `port-security` résiduel sur `Gig0/1` dans certaines captures;
- sous-interface `Gi0/0.999` encore visible sur R1;
- DNS du Site C et variante `10.0` versus plan officiel `10.10`;
- correction de l'ordre des règles ACL sur R2;
- nomenclature des sauvegardes TFTP à harmoniser en `*-CFG`.

Ces points doivent être corrigés dans Packet Tracer puis revalidés avant toute revendication « réussi ». Les mesures SSH, VLAN, trunks, Port Security et routage sont à qualifier selon les sorties réelles, pas selon le seul fichier texte.

## Vérification de publication

- Aucun secret réel n'a été placé dans les fichiers `.txt` publiés.
- Les captures doivent être conservées telles que fournies et ne pas contenir de données sensibles complémentaires.
- Toute nouvelle capture doit être horodatée et expurgée avant dépôt.
