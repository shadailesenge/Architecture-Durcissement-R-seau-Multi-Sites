# Matrice de preuves — architecture publiée avant Module 7

> Cette matrice concerne l'ancien modèle en chaîne `10.0.12.0/30` / `10.0.23.0/30`. Elle ne valide pas le nouveau schéma Module 7. Voir [le plan de recette Module 7](module7/PLAN-DE-RECETTE.md).

| Contrôle | Action / commande | Résultat attendu | Preuve attendue | Statut réel |
|---|---|---|---|---|
| Trunks 802.1Q | `show interfaces trunk` | VLAN autorisés et VLAN natif 999 | Capture datée | À exécuter |
| VLAN | `show vlan brief` | VLAN 10, 20, 30, 40, 60, 999 sur les équipements concernés | Capture datée | À exécuter |
| Routage | `show ip route` | Routes WAN `/30` uniquement, aucune route par défaut si la maquette correspond au modèle | Capture datée | À exécuter |
| ACL | `show access-lists` | Impression locale autorisée; trafic distant vers imprimantes refusé | Capture datée | À exécuter |
| Port Security | `show port-security` | Maximum sticky/restrict uniquement sur ports d'accès | Capture datée | À exécuter |
| SSH | Tentative depuis PC autorisé puis PC du site C | Autorisé depuis les PC d'administration prévus, refusé depuis le site non autorisé | Capture datée | À exécuter |
| Connectivité VLAN | `ping` inter-VLAN, WAN et Wi-Fi | Résultats cohérents avec le plan | Capture datée | À exécuter |
