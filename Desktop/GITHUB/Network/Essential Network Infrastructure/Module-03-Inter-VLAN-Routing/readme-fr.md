# Module 3 : Routage Inter-VLAN

## Sujets Couvertes

Le routage Inter-VLAN est le processus permettant de transférer le trafic réseau entre différentes VLAN (Réseaux Locaux Virtuels). Comme les VLAN segmentent logiquement un LAN en domaines de broadcast séparés, les appareils dans des VLAN différentes ne peuvent pas communiquer directement au niveau couche 2. Pour permettre cette communication, un routage au niveau couche 3 est nécessaire.

Dans ce module, nous avons exploré trois principaux types de routage Inter-VLAN :

- **Routage Inter-VLAN Legacy :** Utilisation de plusieurs interfaces physiques du routeur, chacune connectée à une VLAN.  
- **Router-on-a-Stick :** Une seule interface du routeur configurée avec des sous-interfaces, chacune marquée pour une VLAN via l’encapsulation 802.1Q.  
- **Switch de couche 3 avec Interfaces Virtuelles Commutées (SVIs) :** Utilisation d’un switch multilayer pour router en interne entre VLANs.

De plus, avons abordé les différences entre les switches de couche 2 et de couche 3, ainsi que des techniques de dépannage pour les problèmes de routage Inter-VLAN.



## Concepts Clés

### Qu’est-ce qu’une passerelle (Gateway) ?

Une passerelle est l’adresse IP d’un routeur ou d’un dispositif de couche 3 qui agit comme point d’accès ou sortie pour les appareils d’une VLAN afin de communiquer hors de leur segment réseau. Chaque PC dans une VLAN utilise l’adresse IP de la passerelle comme route par défaut pour atteindre d’autres VLANs ou réseaux externes.

### Pourquoi les PCs dans des VLANs différentes peuvent-ils se pinguer ?

Normalement, les appareils dans des VLAN différentes sont isolés au niveau couche 2 et ne peuvent pas communiquer directement. Cependant, lorsque le routage Inter-VLAN est configuré — que ce soit via un routeur ou un switch couche 3 — le routeur transmet le trafic entre les VLANs, permettant aux PCs de communiquer à travers les limites VLAN.



## Labs Réalisés

### Lab 1 : Routage Inter-VLAN Legacy

**Objectif :** Comprendre le routage entre VLANs en utilisant des interfaces physiques distinctes du routeur.

**Résultat :** Routage réussi entre VLAN 10 et VLAN 20 via des interfaces physiques séparées.  
*Remarque :* Les premiers pings ont échoué avant la mise à jour des tables ARP et des routes.



### Lab 2 : Router-on-a-Stick

**Objectif :** Configurer le routage Inter-VLAN avec une seule interface routeur et des sous-interfaces avec encapsulation 802.1Q.

**Résultat :** Routage réussi entre VLANs sur un lien trunk.  
*Remarque :* Packet Tracer ne supporte pas la commande `switchport trunk encapsulation dot1q`, mais le trunk a fonctionné comme prévu.



### Lab 3 : Switch couche 3 utilisant des SVIs

**Objectif :** Configurer un switch couche 3 avec des SVIs pour le routage Inter-VLAN sans routeur externe.

**Résultat :** Communication Inter-VLAN réalisée directement sur le switch avec SVIs et routage IP activé.


### Lab 4 : Switch couche 2 vs couche 3

**Objectif :** Comparer le comportement des switches couche 2 et 3 en termes de VLANs et capacités de routage.

**Résultat :**  
- Le switch couche 2 gérait les VLANs mais ne routait pas entre eux.  
- Le switch couche 3 a routé avec succès entre VLANs via des SVIs.


### Lab 5 : Dépannage du routage Inter-VLAN

**Objectif :** Pratiquer le diagnostic et la correction des problèmes courants dans les configurations de routage Inter-VLAN avec des commandes de diagnostic.

**Résultat :** Application de la méthodologie de dépannage pour vérifier VLANs, trunk, sous-interfaces du routeur et connectivité.


## Structure des fichiers

- `/pt-files` : Labs détaillés étape par étape avec observations.  
- `/img` : Captures d’écran et images des labs.  
- `/commands.txt` : Commandes CLI utilisées durant les labs.  
- `README-pt.md`, `README-fr.md` : Documentation localisée.


## Notes

Ce module fait partie d’un projet personnel de documentation visant à renforcer les connaissances, suivre l’apprentissage et servir de référence professionnelle. Les labs sont documentés de manière transparente, y compris les défis rencontrés et les solutions trouvées lors des exercices pratiques sous Packet Tracer. - *NullTrace*  
