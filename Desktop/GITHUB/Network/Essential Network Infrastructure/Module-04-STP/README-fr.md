# Module 4 : Concepts STP – Spanning Tree Protocol

## Sujets abordés

### But du STP

Le Spanning Tree Protocol (STP) est essentiel dans les réseaux de couche 2 pour éviter les boucles, qui peuvent provoquer des tempêtes de broadcast. Lorsque des liens redondants existent entre les switches, STP désactive certains chemins pour garantir une topologie logique sans boucle.

### L'algorithme Spanning Tree

- **Élection du Root Bridge** : Le switch avec le Bridge ID (BID) le plus bas devient le Root Bridge.
- **Blocage des chemins redondants** : STP désactive les ports pouvant générer des boucles.
- **Recalcul en cas de panne** : STP reconstruit la topologie après toute modification.

### Fonctionnement du STP

1. Élection du Root Bridge  
2. Sélection des Root Ports  
3. Sélection des Designated Ports  
4. Définition des Alternate Ports (bloqués)

### Bridge ID (BID)

Le BID est composé de :
- Priorité du bridge (32768 par défaut)
- Adresse MAC
- Extended System ID – Ajoute l’ID VLAN à la priorité (ex: 32768 + VLAN 1 = 32769)

### Per-VLAN Spanning Tree (PVST+)

Chaque VLAN utilise une instance indépendante de STP. Cela permet à chaque VLAN d’avoir son propre Root Bridge et son propre chemin optimal.

### PortFast

Accélère la mise en service des ports d’accès en sautant les états d’écoute/apprentissage. À utiliser uniquement sur les ports connectés à des hôtes.

### BPDU Guard

Désactive automatiquement un port configuré en PortFast si un BPDU est détecté.

> **Remarque :** Dans Packet Tracer, les commandes BPDU Guard peuvent ne pas fonctionner comme prévu.



## Labs

1. **Lab 1** – STP de base  
2. **Lab 2** – Élection manuelle du Root Bridge  
3. **Lab 3** – États et rôles des ports  
4. **Lab 4** – Test de PortFast et BPDU Guard  
5. **Lab 5** – PVST+ avec des Root Bridges différents par VLAN



## Structure des fichiers

/pt-files : Labs détaillés avec observations
/img : Captures d’écran
/commands.txt : Commandes CLI utilisées dans les switches
README.md : Version principale (anglais)
README-pt.md : Version portugaise

## Notes

Ce module fait partie d’un projet personnel de documentation visant à renforcer les compétences, suivre l’évolution de l’apprentissage et servir de référence technique. – **NullTrace**