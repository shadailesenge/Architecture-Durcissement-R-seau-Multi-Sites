> **Archive historique :** cette topologie en chaîne reprend la documentation antérieure. Le diagramme Module 7 fourni décrit une topologie Cisco triangulaire distincte; aucune configuration n'est disponible pour confirmer laquelle a été déployée.

# Topologie historique

Le fichier Packet Tracer annoncé `BXJ_3Sites_Architecture.pkt` n'est pas présent dans le dépôt.

```mermaid
flowchart LR
  A[Site A - R1-SITE-A] ---|10.0.12.0/30| B[Site B - R2-SITE-B]
  B ---|10.0.23.0/30| C[Site C - R3-SITE-C]
  A --- SA[SW-DIST-A / SW-ACC-A]
  B --- SB[SW-DIST-B / SW-ACC-B]
  C --- SC[SW-DIST-C / SW-ACC-C]
```
