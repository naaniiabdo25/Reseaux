# Cahier des charges
# Projet 4 : Déploiement d’un réseau multi-sites avec OSPF (Cisco Packet Tracer)

---

## 1. Présentation du projet

Ce projet consiste à concevoir une infrastructure réseau d’entreprise composée de plusieurs sites interconnectés.

L’objectif est de mettre en place un routage dynamique utilisant le protocole OSPF afin de permettre une communication automatique entre les différents réseaux.

La simulation est réalisée avec Cisco Packet Tracer.

---

# 2. Objectifs du projet

Les objectifs sont :

- Concevoir une architecture réseau multi-sites
- Configurer plusieurs routeurs Cisco
- Mettre en place des communications WAN entre les sites
- Déployer le protocole OSPF
- Vérifier l’échange automatique des routes
- Tester la communication entre les différents réseaux

---

# 3. Architecture réseau

L’entreprise est composée de trois sites :

- Siège principal
- Filiale
- Agence distante


Architecture :
              WAN

          10.0.12.0/30

    R1 --------------- R2
    |                  |
    |                  |
    192.168.10.0/24 192.168.20.0/24
             |           |
            LAN1        LAN2

                10.0.23.0/30

                |
                |
                R3

          192.168.30.0/24
                |
               LAN3     

---

# 4. Matériel utilisé

- Cisco Packet Tracer
- 3 Routeurs Cisco 2911
- 3 Switchs Cisco 2960
- 6 PC clients

---

# 5. Plan d’adressage IP


## Site 1 - Siège

Réseau :

192.168.10.0/24


Routeur :

192.168.10.1


Machines :

192.168.10.10
192.168.10.20


---

## Site 2 - Filiale

Réseau :

192.168.20.0/24


Routeur :

192.168.20.1


Machines :

192.168.20.10
192.168.20.20


---

## Site 3 - Agence

Réseau :

192.168.30.0/24


Routeur :

192.168.30.1


Machines :

192.168.30.10
192.168.30.20


---

# 6. Technologies utilisées

- Cisco IOS
- IPv4
- Routage dynamique OSPF
- LAN
- WAN
- Protocole TCP/IP

---

# 7. Configuration OSPF


## Routeur R1

Activation OSPF :
 router ospf 1

network 192.168.10.0 0.0.0.255 area 0

network 10.0.12.0 0.0.0.3 area 0



## Routeur R2
router ospf 1

network 192.168.20.0 0.0.0.255 area 0

network 10.0.12.0 0.0.0.3 area 0

network 10.0.23.0 0.0.0.3 area 0



## Routeur R3


router ospf 1

network 192.168.30.0 0.0.0.255 area 0

network 10.0.23.0 0.0.0.3 area 0


---

# 8. Tests de validation


## Vérification des voisins OSPF

Commande :


show ip ospf neighbor



Résultat attendu :

Les routeurs doivent apparaître comme voisins.


---

## Vérification des routes

Commande :


show ip route



Les réseaux distants doivent apparaître avec le symbole :


O


(OSPF)


---

## Tests de connectivité


Depuis le site Siège :


ping 192.168.20.10


Résultat :

OK


Depuis le site Siège :


ping 192.168.30.10


Résultat :

OK

---

# 9. Résultats attendus

À la fin du projet :

- Les trois sites communiquent entre eux
- Les routes sont apprises automatiquement
- OSPF assure le routage dynamique
- La panne d’une route peut être gérée automatiquement

---

# 10. Livrables

- Fichier Packet Tracer (.pkt)
- Schéma réseau
- Configuration des routeurs
- Cahier des charges
- Captures des tests


---

# 11. Compétences développées

- Configuration des routeurs Cisco
- Routage dynamique OSPF
- Architecture réseau entreprise
- Déploiement WAN
- Analyse des routes réseau
- Dépannage infrastructure