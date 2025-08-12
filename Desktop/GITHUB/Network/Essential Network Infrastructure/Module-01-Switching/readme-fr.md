# Module 1 – Concepts de Commutation (Switching)

Ce module explore les concepts fondamentaux de la commutation dans les réseaux informatiques. Il inclut également des expériences de laboratoire réalisées et documentées avec des observations concrètes, en précisant ce qui a fonctionné, ce qui n’a pas fonctionné, et pourquoi.

---

## Sujets abordés

### Transmission de trames (Frame Forwarding)

Un switch transfère les trames en fonction de leur adresse MAC de destination. Il lit l’en-tête de trame et utilise sa table MAC pour décider du port de sortie.

### Table d’adresses MAC

Également appelée table CAM, cette table interne répertorie les adresses MAC accessibles par chaque port. C’est ainsi que le switch "apprend" la topologie du réseau au fil du temps.

### Méthodes de transmission

#### Store-and-Forward Switching

Cette méthode lit la trame entière avant de la transférer. Elle vérifie les erreurs CRC, ce qui la rend plus fiable, mais un peu plus lente.

#### Cut-Through Switching

Le cut-through commence à transférer la trame dès que l’adresse de destination est lue. C’est plus rapide, mais cela peut transmettre des trames corrompues car il n’y a pas de vérification d’erreurs.

### Domaines de commutation

#### Domaines de collision

Chaque port d’un switch représente un domaine de collision distinct, ce qui évite les collisions de trafic. À l’inverse, tous les appareils connectés à un hub partagent un seul domaine de collision.

#### Domaines de broadcast

Les messages broadcast (ex : requêtes ARP) sont envoyés à tous les appareils dans un même domaine de broadcast. Les switches les transmettent sauf si des VLANs sont utilisés pour segmenter le réseau.

#### Réduction de la congestion

Les switches réduisent la congestion en envoyant le trafic uniquement là où il est nécessaire, au lieu de l’inonder sur tous les ports comme le fait un hub.

---

## Expériences réalisées

### Lab 2 – Trafic Broadcast et Domaines

**Objectif :** Observer comment un switch traite le trafic broadcast, avec l’exemple du protocole ARP.

**Configuration :**  
- 2 PCs connectés à un seul switch  
- IPs définies manuellement  
- Mode Simulation utilisé dans Packet Tracer au lieu de Wireshark

**Fonctionnel :**  
- Requête ARP et réponse ARP bien visibles dans le mode Simulation  
- Le switch a bien effectué un flood initial de la requête ARP  
- La réponse ARP a été transmise en unicast après apprentissage MAC

**Limitations :**  
- Wireshark non disponible sur les PCs de Packet Tracer  
	- Le mode Simulation a été suffisant pour observer le comportement

---

### Lab 3 – Store-and-Forward vs Cut-Through Switching

**Objectif :** Comprendre les différences de comportement entre les méthodes store-and-forward et cut-through

**Configuration :**  
- PC1 → Switch1 → Switch2 → PC2  
- Mode Simulation et pings chronométrés

**Fonctionnel :**  
- Simulation du store-and-forward avec le comportement par défaut de Packet Tracer

**Limitations :**  
- Impossible d’utiliser des pings de grande taille (`-l 1000`) – commande non reconnue  
- Changement du mode du switch vers cut-through non supporté  
- Impossible de simuler des erreurs CRC – déconnexion du câble réinitialise les événements

**Résultat :**  
Le concept a été compris et partiellement démontré par simulation.  
L’expérience reste utile pour la comparaison, malgré les limites techniques.

---

### Lab 4 – Domaines de Collision : Hub vs Switch

**Objectif :** Comparer le comportement d’un hub et d’un switch avec une communication simultanée, et visualiser les domaines de collision

**Configuration :**  
- PC1 et PC2 connectés à un hub (version A)  
- Configuration identique avec un switch (version B)  
- Mode Simulation utilisé pour observer le trafic

**Fonctionnel :**  
- Le hub a bien diffusé le trafic vers tous les ports  
- Le switch a seulement diffusé le premier ping, puis utilisé la table MAC pour unicast  
- Bonne démonstration de la séparation des domaines de collision

**Limitations :**  
- Packet Tracer ne montre pas explicitement les collisions, mais le comportement du trafic est clair

**Remarque :**  
Même si le PC de réception n'était pas configuré dans un cas, le switch a quand même diffusé la trame (comportement attendu), donc le premier ping a suffi pour illustrer le concept.

**Statut :** Expérience concluante et représentative

---

## Structure des fichiers

- `/lab` : Résumé des expériences
- `/img` : Captures d’écran
- `/commands.txt` : Commandes CLI fréquentes pour les switches
- `README.md`, `README-pt.md` : Versions traduites

---

## Notes

Ce module fait partie d’un projet personnel de documentation destiné à renforcer l’apprentissage, garder une trace des connaissances acquises, et servir de référence professionnelle. Toutes les expériences sont documentées avec transparence — y compris les limites et les défis rencontrés lors de l’utilisation de Packet Tracer.  
\- NullTrace
