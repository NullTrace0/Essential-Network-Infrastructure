# Module 05 – EtherChannel

## Sujets abordés

### Introduction à EtherChannel
EtherChannel est une technologie d’agrégation de liens qui permet de combiner plusieurs connexions Ethernet physiques en un seul lien logique. Cette technique augmente la bande passante et offre une redondance entre les commutateurs, améliorant ainsi la fiabilité et l’efficacité du réseau. Elle est couramment utilisée dans les environnements d’entreprise pour éviter les goulets d’étranglement et les points de défaillance uniques.

### EtherChannel statique vs dynamique
Il existe deux principales catégories d’EtherChannel :

- **EtherChannel statique :** Configuré manuellement avec `mode on`. Il ne repose pas sur un protocole de négociation et nécessite une configuration précise.
- **EtherChannel dynamique :** Utilise des protocoles de négociation pour établir automatiquement le lien :
  - **PAgP (Port Aggregation Protocol) :** Protocole propriétaire de Cisco.
  - **LACP (Link Aggregation Control Protocol) :** Norme industrielle définie par l’IEEE 802.3ad.

### Modes LACP et PAgP
Il est essentiel de comprendre la compatibilité entre les modes :

- **LACP :** Nécessite au moins un côté en mode `active`.
- **PAgP :** Nécessite au moins un côté en mode `desirable`.

Des combinaisons comme `auto + auto` (PAgP) ou `passive + passive` (LACP) ne formeront pas le canal.

### Trunking avec EtherChannel
EtherChannel peut transporter plusieurs VLANs via les liens agrégés en mode **trunk**. Dans ces cas, l’interface `port-channel` doit être configurée explicitement, y compris les VLANs autorisés et le VLAN natif. Le trunking assure une communication VLAN cohérente tout en maintenant les avantages de l’agrégation.

### Problèmes courants à surveiller
- Modes EtherChannel incompatibles (ex : un côté `on`, l’autre `active`)
- Incohérence de VLAN natif entre les ports trunk
- Oubli de configurer l’interface logique `port-channel`
- Ports d’accès mal configurés pour les hôtes finaux

## Laboratoires inclus

| Lab # | Titre | Concepts clés |
|-------|-------|----------------|
| **Lab 1** | EtherChannel statique | Configuration manuelle, sans négociation |
| **Lab 2** | EtherChannel avec PAgP | Protocole Cisco, compatibilité des modes |
| **Lab 3** | EtherChannel avec LACP | Protocole IEEE, négociation dynamique |
| **Lab 4** | EtherChannel + Trunking | Trunk VLAN, configuration de VLAN natif, port-channel |

Chaque laboratoire propose un environnement pratique dans Packet Tracer, des exemples de dépannage et des points de réflexion.

## Résultats d’apprentissage

À la fin de ce module, l’apprenant sera capable de :

- Comprendre et configurer les différents modes d’EtherChannel
- Diagnostiquer et corriger les erreurs de configuration fréquentes
- Mettre en place le trunking sur un EtherChannel
- Utiliser les outils de CLI tels que `show etherchannel summary`, `show interfaces trunk` et `show spanning-tree`

## Outils et environnement

- Cisco Packet Tracer (Simulation)
- Commandes Cisco IOS
- Configuration de switchs et VLAN via CLI
- Tests de connectivité entre postes (ex: `ping`)

## Remarques

Ce module fait partie d’un projet personnel de documentation visant à renforcer les connaissances, suivre l’évolution de l’apprentissage et servir de référence professionnelle. Tous les laboratoires sont documentés avec transparence — y compris les défis et limites rencontrés lors de leur exécution dans Packet Tracer. – NullTrace
