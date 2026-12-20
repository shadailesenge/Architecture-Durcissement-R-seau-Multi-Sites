# Politique de sécurité

Le dépôt décrit une architecture réseau pédagogique. À ce jour, il ne contient ni fichier Packet Tracer `.pkt`, ni configuration IOS, ni capture d'exécution. Les contrôles techniques détaillés dans le README sont donc des mesures rapportées, non des réglages vérifiés dans des artefacts présents.

## Publication sûre

- Ne publier aucun mot de passe, clé privée, PSK Wi-Fi, jeton, fichier `.env`, sauvegarde ou donnée personnelle.
- Avant de publier des configurations IOS, remplacer toute valeur sensible par un placeholder non fonctionnel et vérifier l'historique de fichier.
- Toute maquette Packet Tracer publiée doit être isolée et expurgée des identifiants réels; régénérer les clés et utiliser des secrets uniques avant toute réutilisation.
- Toute capture doit être authentique, datée et expurgée des données sensibles.

## Mesures à vérifier dans les futurs artefacts

SSH au lieu de Telnet, mots de passe `secret`, ACL d'administration, temporisation d'inactivité, VLAN natif dédié, Port Security limité aux ports d'accès et désactivation des ports inutilisés ne sont pas prouvés tant qu'aucune configuration exportée n'est présente.
