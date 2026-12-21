# Matrice de preuves — Module 6

Une ligne « réussi » exige une sortie ou capture présente dans le dépôt. Les écarts sont conservés avec leur statut réel.

| Contrôle | Action ou commande | Résultat attendu | Preuve | Statut |
|---|---|---|---|---|
| Topologie | Ouvrir la maquette, vérifier les liens | Trois sites en chaîne, liens actifs | [cap-01.png](../captures/cap-01.png) | Observé |
| VLAN | `show vlan brief` | VLAN 10/20/30/40/60/999 | [Rapport, annexe](Rapport_Technique_BXJ_Module6.md) | À exécuter proprement |
| Trunks | `show interfaces trunk` | 802.1Q, natif 999 | [cap-11](../captures/cap-11.png), [cap-12](../captures/cap-12.png), [cap-13](../captures/cap-13.png) | Observé partiel |
| Routage | `show ip route`, `show ip route static` | Routes statiques, aucune route 0/0 | [cap-14](../captures/cap-14.png), [cap-15](../captures/cap-15.png), [cap-16](../captures/cap-16.png) | Observé |
| DHCP Wi-Fi | `ipconfig /all`, `show ip dhcp binding` | Bail et passerelle cohérents | cap-05 à cap-07 | Écart DNS à corriger |
| Port Security | `show port-security` | Ports d'accès sécurisés, aucun trunk | cap-08 à cap-10 | À corriger sur Gi0/1 |
| ACL imprimantes | `show access-lists`, pings locaux/distants | Local autorisé, distant refusé | cap-21 à cap-26 | À corriger/retester |
| SSH | Test autorisé/refusé depuis PC admin | Admin A/B autorisé, C refusé selon la politique | cap-17 à cap-20 | Observé |
| Timeout console | `show running-config`, attendre timeout | Session inactive fermée | cap-20 | Observé |
| TFTP | Sauvegarder les 9 équipements | 9 fichiers nommés correctement | cap-27 à cap-31 | Partiel, renommage CFG à faire |
| Connectivité A-C | Ping inter-sites | Réponse avec TTL cohérent | Rapport et captures | Observé dans les captures disponibles |

## Ecarts ouverts

1. Retirer `Port-Security` résiduel de `Gi0/1` sur les accès.
2. Retirer `Gi0/0.999` sur R1 si il n'est pas demandé.
3. Corriger les DNS du Site C et rendre le plan `10.10.x.x` cohérent.
4. Mettre les règles `deny` avant `permit ip any any` sur R2.
5. Renommer les sauvegardes TFTP en `*-CFG`.
6. Ajouter les sorties `show vlan brief` et `show interfaces trunk` proprement nommées pour chaque switch.
