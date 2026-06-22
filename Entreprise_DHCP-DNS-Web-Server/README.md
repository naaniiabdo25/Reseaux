# Cahier des charges  
# Projet 2 : Déploiement d’un réseau avec services DHCP, DNS et Web Server (Cisco Packet Tracer)

---

## 1. Présentation du projet

Ce projet consiste à concevoir et configurer une infrastructure réseau locale simulée à l’aide de **Cisco Packet Tracer**.

L’objectif est de mettre en place un réseau d’entreprise permettant :
- l’attribution automatique des adresses IP via DHCP
- la résolution de noms via DNS
- l’hébergement d’un site web interne via un serveur HTTP

---

## 2. Objectifs

- Mettre en place un réseau local fonctionnel
- Configurer un serveur DHCP pour automatiser l’adressage IP
- Configurer un serveur DNS pour la résolution de noms internes
- Déployer un serveur Web accessible via un nom de domaine local
- Tester la connectivité et les services réseau

---

## 3. Architecture du réseau

Le réseau est constitué des éléments suivants :

- 1 Routeur (Gateway)
- 1 Switch
- 1 Serveur (DHCP + DNS + HTTP)
- 2 à 3 Machines clientes (PC)

Schéma logique :
            ROUTEUR
               |
            SWITCH
 ___________________________
|            |             |
PC1        SERVER          PC2 
             |
      DHCP / DNS / HTTP

---

## 4. Plan d’adressage IP

Réseau local :

- Réseau : `192.168.1.0/24`

Configuration :

- Routeur : `192.168.1.1`
- Serveur : `192.168.1.10`
- Plage DHCP : `192.168.1.20 - 192.168.1.100`

---

## 5. Matériel utilisé

- Cisco Packet Tracer
- Routeur Cisco (2911 ou équivalent)
- Switch Cisco (2960)
- Serveur multi-services
- PC clients

---

## 6. Services configurés

### 6.1 DHCP (Dynamic Host Configuration Protocol)

Le serveur DHCP doit :
- attribuer automatiquement les adresses IP aux clients
- fournir :
  - adresse IP
  - masque de sous-réseau
  - passerelle par défaut
  - serveur DNS

---

### 6.2 DNS (Domain Name System)

Le serveur DNS doit :
- résoudre les noms de domaine internes
- associer un nom à une adresse IP

Exemple :

- `www.entreprise.local` → `192.168.1.10`

---

### 6.3 Web Server (HTTP)

Le serveur Web doit :
- héberger une page HTML simple
- être accessible via navigateur depuis les PC clients

Exemple de contenu :
- page d’accueil d’entreprise
- message de bienvenue

---

## 7. Configuration réseau

- Le routeur agit comme passerelle par défaut
- Le serveur possède une IP statique
- Les clients reçoivent leur IP automatiquement via DHCP

---

## 8. Tests et validation

Les tests suivants doivent être effectués :

### Tests réseau
- Ping entre PC et serveur
- Ping vers la passerelle (routeur)

### Tests DHCP
- Vérification de l’attribution automatique des IP
- Vérification de la plage DHCP

### Tests DNS
- Résolution du nom `www.entreprise.local`

### Tests Web
- Accès au site via navigateur
- Chargement correct de la page HTML

---

## 9. Résultats attendus

À la fin du projet :

- Les PC obtiennent une adresse IP automatiquement
- Le réseau est pleinement fonctionnel
- Le DNS résout correctement les noms internes
- Le serveur Web est accessible depuis les clients

---

## 10. Livrables

- Fichier Cisco Packet Tracer (.pkt)
- Capture d’écran de la topologie
- Fichier de configuration (routeur / serveur)
- Ce cahier des charges (.md)
- Documentation des tests réalisés

---

## 11. Compétences développées

- Configuration de réseaux LAN
- Administration des services réseau (DHCP, DNS, HTTP)
- Utilisation de Cisco Packet Tracer
- Diagnostic et résolution de problèmes réseau
- Compréhension de l’architecture TCP/IP