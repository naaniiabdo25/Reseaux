📄 01-Entreprise-VLAN_Cahier_Des_Charges.md
# Cahier des charges
# Projet 1 : Conception d'un réseau d'entreprise avec VLAN

## 1. Présentation du projet

Ce projet consiste à concevoir et configurer un réseau informatique d'une petite entreprise en utilisant Cisco Packet Tracer.

L'objectif est de segmenter le réseau en plusieurs VLAN afin d'améliorer la sécurité, l'organisation et les performances du réseau.

## 2. Objectifs

- Comprendre la segmentation réseau avec les VLAN
- Configurer un switch Cisco
- Créer une communication entre VLAN
- Mettre en place un routage inter-VLAN

## 3. Contexte

Une entreprise possède plusieurs départements :

- Administration
- Informatique
- Finance

Chaque département doit avoir son propre réseau logique.

## 4. Architecture réseau

             Routeur

                |
             Switch

    -------------------------
    |           |           |

  VLAN 10     VLAN 20     VLAN 30

  Admin        IT        Finance

   PC          PC          PC

## 5. Matériel utilisé

- 1 Routeur Cisco
- 1 Switch Cisco
- 3 PC minimum
- Câbles Ethernet

## 6. Technologies

- Cisco Packet Tracer
- Cisco IOS
- VLAN 802.1Q

## 7. Besoins fonctionnels

Le réseau doit permettre :

- Création des VLAN
- Attribution des ports
- Configuration des adresses IP
- Communication entre VLAN
- Vérification avec ping

## 8. Plan d'adressage

VLAN 10 :
192.168.10.0/24

VLAN 20 :
192.168.20.0/24

VLAN 30 :
192.168.30.0/24


## 9. Tests

Tests à réaliser :

- Ping entre machines du même VLAN
- Ping entre VLAN différents
- Vérification configuration switch

## 10. Livrables

- Fichier Packet Tracer (.pkt)
- Capture d'écran architecture
- Documentation configuration