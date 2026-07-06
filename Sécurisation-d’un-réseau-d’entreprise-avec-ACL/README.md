# Cahier des charges  
# Projet 3 : Sécurisation d’un réseau d’entreprise avec ACL (Cisco Packet Tracer)

---

## 1. Présentation du projet

Ce projet consiste à concevoir et sécuriser une infrastructure réseau d’entreprise simulée avec **Cisco Packet Tracer**.

L’objectif principal est de contrôler les communications entre différents départements à l’aide des **Access Control Lists (ACL)** afin de garantir une politique de sécurité réseau cohérente.

---

## 2. Objectifs

- Mettre en place un réseau segmenté par VLAN
- Assurer le routage inter-VLAN via un routeur
- Implémenter des ACL pour contrôler les flux réseau
- Autoriser les communications nécessaires entre services
- Bloquer les accès non autorisés (Users → Admin)
- Garantir un accès sécurisé au serveur pour tous les utilisateurs autorisés

---

## 3. Architecture du réseau

L’infrastructure est composée de :

- 1 Routeur (Router-on-a-Stick)
- 1 Switch
- 1 VLAN ADMIN
- 1 VLAN USERS
- 1 VLAN SERVER
- Plusieurs PC clients
- 1 Serveur central

Schéma logique :
                ROUTEUR
                   |
                SWITCH
 ---------------------------------
 |               |              |
 ADMIN USERS SERVER
(VLAN 10) (VLAN 20) (VLAN 30)

---

## 4. Plan d’adressage IP

### VLAN 10 – ADMIN
- Réseau : 192.168.10.0/24
- Passerelle : 192.168.10.1

### VLAN 20 – USERS
- Réseau : 192.168.20.0/24
- Passerelle : 192.168.20.1

### VLAN 30 – SERVER
- Réseau : 192.168.30.0/24
- Passerelle : 192.168.30.1

---

## 5. Matériel utilisé

- Cisco Packet Tracer
- Routeur Cisco 2911
- Switch Cisco 2960
- PC clients
- Serveur

---

## 6. Technologies utilisées

- VLAN (Virtual LAN)
- Inter-VLAN Routing (Router-on-a-Stick)
- Cisco IOS
- ACL (Access Control Lists)
- IPv4 addressing

---

## 7. Configuration réseau

### 7.1 VLAN et segmentation
- Création de VLAN 10 (ADMIN)
- Création de VLAN 20 (USERS)
- Création de VLAN 30 (SERVER)
- Attribution des ports switch aux VLANs

---

### 7.2 Routage inter-VLAN
- Configuration des sous-interfaces sur le routeur
- Encapsulation IEEE 802.1Q
- Attribution des passerelles par VLAN

---

### 7.3 Configuration des ACL

#### Politique de sécurité :

- Les administrateurs ont un accès complet au réseau
- Les utilisateurs ne peuvent pas accéder au VLAN ADMIN
- Les utilisateurs peuvent accéder au serveur

#### Exemple de configuration :
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 100 permit ip any any

---

## 8. Tests et validation

### Tests de connectivité :
- Ping ADMIN → SERVER (OK)
- Ping ADMIN → USERS (OK)
- Ping USERS → SERVER (OK)
- Ping USERS → ADMIN (BLOQUÉ)

### Tests de sécurité :
- Vérification du blocage inter-VLAN
- Validation des ACL appliquées

---

## 9. Résultats attendus

À la fin du projet :

- Réseau segmenté et fonctionnel
- Sécurité inter-VLAN appliquée correctement
- Contrôle des flux réseau via ACL
- Communication sécurisée entre les services autorisés

---

## 10. Livrables

- Fichier Packet Tracer (.pkt)
- Topologie réseau complète
- Configuration CLI du routeur et switch
- Documentation technique (ce fichier)
- Captures de tests de connectivité

---

## 11. Compétences développées

- Configuration de réseaux VLAN
- Mise en place du routage inter-VLAN
- Gestion des ACL Cisco
- Sécurisation de réseau d’entreprise
- Diagnostic et résolution de problèmes réseau