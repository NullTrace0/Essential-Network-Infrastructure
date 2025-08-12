# Module 2 – VLANs

## Sujets abordés

### VLAN (Réseau Local Virtuel)

Une VLAN est une segmentation logique du réseau, permettant aux dispositifs de communiquer comme s’ils étaient sur le même réseau local, même s’ils sont physiquement éloignés.

- **Sécurité :** Isole les dispositifs dans des domaines de broadcast distincts. La communication entre VLANs nécessite un appareil de couche 3.
- **Gestion du trafic :** Réduit le broadcast et améliore la performance globale du réseau.
- **Facilité d’administration :** Permet de regrouper les dispositifs selon des besoins organisationnels.

### Types de VLAN
- **VLAN de données :** Pour les dispositifs des utilisateurs finaux (PCs, imprimantes, etc.)
- **VLAN Voix :** Priorise le trafic VoIP avec support QoS (Qualité de Service)
- **VLAN de gestion :** Pour l’accès administratif aux switches et équipements réseau

### Trunking VLAN
Les trunks permettent à plusieurs VLANs de partager un seul lien physique entre switches. Concepts clés :

- **Balises 802.1Q :** Ajoute un ID VLAN aux trames Ethernet pour séparer le trafic
- **VLAN native :** Le trafic non tagué est attribué automatiquement à cette VLAN
- **Problèmes de correspondance :** Des VLANs natives différentes aux deux extrémités causent des erreurs

### Domaines de collision
- **Hub :** Tous les dispositifs partagent le même domaine de collision – plus de collisions et perte de paquets
- **Switch :** Chaque port est un domaine de collision distinct – moins de collisions, meilleure performance

---

## Labs effectués

### Lab 1 – Configuration des VLANs sur un switch  
**Objectif :**  
Créer et assigner des VLANs sur un seul switch pour isoler le trafic.

**Configuration :**  
- VLAN 10 (PC0) et VLAN 20 (PC1) configurées sur Switch 0  
- Les ports ont été assignés en mode accès aux VLANs respectifs  

**Ce qui a fonctionné :**  
- Création et assignation des VLANs réussie  
- Les dispositifs sur la même VLAN ont pu communiquer (ping OK)  

**Ce qui n’a pas fonctionné :**  
- Les dispositifs sur des VLANs différentes ne communiquent pas (comportement attendu sans routage inter-VLAN)

**Conclusions :**  
- Les VLANs isolent les domaines de broadcast  
- La communication inter-VLAN nécessite un routeur ou switch de couche 3  

---

### Lab 2 – Trunking et VLAN native  
**Objectif :**  
Permettre la communication VLAN entre deux switches via un lien trunk.

**Configuration :**  
- Switch 0 et Switch 1 connectés par un port trunk  
- VLANs 10 et 20 créées et assignées sur les deux switches  
- VLAN native définie comme 99  
- Les PC sont répartis entre les VLANs et switches  

**Ce qui a fonctionné :**  
- Les VLANs ont été transportées avec succès via le trunk  
- `show vlan brief` a confirmé les VLANs actives  
- La commande `switchport trunk native vlan 99` a bien été reconnue

**Ce qui n’a pas fonctionné :**  
- Les pings échouaient au début à cause d’un trunk mal configuré  
- Message **"Native VLAN mismatch"** affiché quand les VLANs natives étaient différentes de chaque côté  

**Conclusions :**  
- Les VLANs natives doivent être identiques de part et d’autre du trunk  
- La VLAN 99 (native) n’apparaît pas dans `show vlan brief`  
- Une configuration trunk correcte est essentielle pour la communication entre VLANs  

---

### Lab 3 – Hub vs Switch : Domaines de collision  
**Objectif :**  
Comparer le traitement des collisions entre hub et switch.

**Configuration :**  
- Hub : Trois PCs connectés, émission simultanée de trafic  
- Switch : Les mêmes PCs connectés sur des ports individuels  

**Ce qui a fonctionné :**  
- Collisions observées clairement avec le hub  
- Le switch a isolé les domaines de collision et évité les pertes de paquets  

**Ce qui n’a pas fonctionné :**  
- Les captures d’écran Packet Tracer ne montrent pas clairement les collisions  
- Les explications textuelles ont été plus efficaces que les images dans ce cas  

**Conclusions :**  
- Le hub fonctionne en couche 1 et partage le domaine de collision entre tous les dispositifs  
- Le switch fonctionne en couche 2 et attribue un domaine par port  
- Les switches offrent de meilleures performances et moins de collisions  

---

## Structure des fichiers

- `/pt-files` : Labs détaillés étape par étape avec observations  
- `/img` : Captures d’écran et schémas de réseau  
- `/commands.txt` : Commandes CLI pour VLAN et trunks  
- `README.md`, `README-pt.md` : Versions localisées  

---

## Remarques

Ce module fait partie d’un projet personnel de documentation visant à renforcer les connaissances, suivre l’apprentissage et servir de référence professionnelle.  
Tous les labs sont documentés avec transparence — y compris les défis et les limitations rencontrés lors de leur exécution dans Packet Tracer.  
— **NullTrace**
