# Politique de sécurité & assainissement du dépôt

Ce dépôt est conçu selon les bonnes pratiques d'hygiène en cybersécurité (**OPSEC / Secret Hygiene**) :

1. **Aucun secret en clair :** Tous les mots de passe d'administration (`enable secret`, comptes locaux privilégiés) et clés pré-partagées Wi-Fi (`WPA2-PSK`) présents dans les configurations Cisco IOS et la documentation ont été remplacés par des variables génériques (`<ENABLE_SECRET>`, `<ADMIN_SECRET>`, `<WPA2_PSK>`).
2. **Durcissement appliqué dans les modèles :**
   - Désactivation de Telnet au profit exclusif de **SSHv2** (module RSA **2048 bits**).
   - Hachage des secrets locaux (`secret` au lieu de `password`).
   - Restriction des lignes VTY par ACL (`access-list 10`) aux seuls postes d'administration autorisés.
   - Temporisation d'inactivité stricte (`exec-timeout 0 30`) sur Console et VTY.
   - Protection Couche 2 contre le *Double Tagging* (`VLAN 999` natif dédié et non routé) et `Port-Security` (`restrict`, `max 2`, `sticky`) sur ports filaires.
   - Désactivation (`shutdown`) de toutes les interfaces physiques inutilisées.
3. **Note sur le fichier de simulation `.pkt` :** Le fichier `topology/BXJ_3Sites_Architecture.pkt` est une maquette de laboratoire isolée destinée exclusivement à Cisco Packet Tracer. Avant toute réutilisation en environnement réel, régénérez systématiquement les clés RSA et définissez des secrets uniques via un gestionnaire de mots de passe.
