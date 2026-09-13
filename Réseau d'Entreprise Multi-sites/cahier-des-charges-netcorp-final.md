# Cahier des charges — Projet NetCorp (réseau d'entreprise multi-sites)

## 1. Contexte et objectifs

Simuler le réseau d'une entreprise fictive **NetCorp** avec deux sites (Siège et Agence) interconnectés par un lien WAN sécurisé (VPN IPsec), sous Cisco Packet Tracer.

**Compétences couvertes :** VLAN et trunking 802.1Q, redondance L2 (RSTP) et L3 (HSRP), services réseau (DHCP/DNS/HTTP), routage dynamique (OSPF), traduction d'adresses (NAT/PAT), VPN site-to-site (IPsec), sécurité par ACL et port security.

---

## 2. Topologie (telle que réalisée)

| Équipement | Modèle Packet Tracer | Rôle |
|---|---|---|
| ISP-Router | Router-PT (générique) | Simule Internet, relie les deux sites |
| R-Sige-Edge | 2911 | Routeur edge Siège — WAN, NAT, VPN, router-on-a-stick (actif HSRP) |
| R2-Siege | 2911 | Routeur redondant Siège — router-on-a-stick (standby HSRP) |
| R-Agence-Edge | 2911 | Routeur edge Agence — WAN, NAT, VPN, router-on-a-stick |
| SW-Core-Siege | 3560-24PS | Switch core Siège — trunking, agrégation |
| SW-Access-1 / SW-Access-2 | 2950-24TT | Switches d'accès Siège (liaison redondante entre eux pour RSTP) |
| SW-Core-Agence | 3560-24PS | Switch core Agence |
| SW-Access-Agence | 2950-24TT (ou équivalent) | Switch d'accès Agence |
| Server-PT | Server-PT | DHCP + DNS + HTTP, sur VLAN30 |
| PC / Laptop | PC-PT / Laptop-PT | Postes clients par VLAN |

Schéma général :
```
ISP-Router
   |  \
 (Serial)  (Serial)
   |          \
R-Sige-Edge   R-Agence-Edge
   |   \             |
R2-Siege \      SW-Core-Agence
   \       \          |
  SW-Core-Siege   SW-Access-Agence
    /      \             |
SW-Access-1  SW-Access-2  PCs (VLAN10/20)
 (+ lien redondant entre les deux)
   |            |
  PCs         PCs + Server-PT (VLAN30)
```

---

## 3. Plan d'adressage

| Réseau | Subnet | Passerelle (HSRP) | R-Sige-Edge | R2-Siege |
|---|---|---|---|---|
| VLAN10 — RH (Siège) | 192.168.10.0/24 | .1 | .2 | .3 |
| VLAN20 — IT (Siège) | 192.168.20.0/24 | .1 | .2 | .3 |
| VLAN30 — Serveurs (Siège) | 192.168.30.0/24 | .1 | .2 | .3 |
| VLAN99 — Management (Siège) | 192.168.99.0/24 | .1 | .2 | .3 |
| VLAN10 — RH (Agence) | 192.168.110.0/24 | .1 (pas de HSRP, 1 seul routeur) | R-Agence-Edge | — |
| VLAN20 — IT (Agence) | 192.168.120.0/24 | .1 | R-Agence-Edge | — |

**Liens WAN (/30) :**
- ISP ↔ R-Sige-Edge : 200.100.10.0/30 (ISP `.1`, R-Sige-Edge `.2`)
- ISP ↔ R-Agence-Edge : 200.100.20.0/30 (ISP `.1`, R-Agence-Edge `.2`)

**Adresses de management des switches :** SW-Core-Siege = 192.168.99.10, SW-Access-1 = .11, SW-Access-2 = .12. Serveur = 192.168.30.10.

---

## 4. Étapes du projet

1. **VLANs et trunking (Siège)** — VLANs 10/20/30/99, trunks 802.1Q, router-on-a-stick + HSRP sur R-Sige-Edge/R2-Siege, SSH sur VLAN99 (Telnet désactivé).
2. **Redondance L2/L3** — RSTP avec SW-Core-Siege en root bridge ; HSRP actif/standby testé par bascule.
3. **Services réseau** — Serveur DHCP (un pool par VLAN, y compris Agence via relais), DNS (`www.netcorp.local`, `intranet.netcorp.local`), HTTP.
4. **Routage OSPF** — un processus par site (area 0), pas d'adjacence avec l'ISP (route par défaut à la place).
5. **NAT/PAT** — sur les deux routeurs edge, avec exclusion explicite de tout trafic destiné à l'autre site (sinon le VPN ne fonctionne pas).
6. **VPN site-to-site IPsec** — entre R-Sige-Edge et R-Agence-Edge, ACL crypto couvrant tous les réseaux internes des deux sites (y compris VLAN30).
7. **Sécurité par ACL** — filtrage inter-VLAN, SSH restreint au VLAN management, port security sur les accès.
8. **Vérification et documentation** — captures des tables de routage, VLANs, STP, HSRP, NAT, VPN ; tests de connectivité et de bascule.

---

## 5. Points techniques importants (retenus pendant la réalisation)

- **Les commandes `crypto` (isakmp, ipsec, map) se tapent uniquement sur les routeurs**, jamais sur les switches.
- **`crypto isakmp policy` exige la license `securityk9`** sur les 2911 : `license boot module c2900 technology-package securityk9`, accepter l'accord, puis `write memory` + `reload`.
- **Un tunnel IPsec basé sur crypto map est "on-demand"** : il ne se négocie qu'au passage d'un paquet réel matchant l'ACL crypto (`show crypto isakmp sa` reste vide tant que rien n'a été envoyé).
- **OSPF ne doit pas tourner avec l'ISP** (qui simule Internet) : une route par défaut suffit. L'IPsec classique (sans GRE) ne transporte pas le multicast OSPF, donc le routage inter-sites passe par des **routes statiques**, pas par OSPF.
- **Les ACL NAT doivent être étendues (extended), pas standard**, et doivent explicitement `deny` le trafic destiné à l'autre site — sinon le NAT traduit ce trafic avant qu'il atteigne le crypto map, et le VPN ne s'active jamais. Chaque réseau de destination ajouté à l'ACL VPN (ex. VLAN30) doit être répercuté dans l'ACL NAT correspondante.
- **Les routes statiques vers un réseau distant, sur un lien série point-à-point, sont plus fiables pointées vers l'interface de sortie** (`ip route X.X.X.X 255.255.255.0 Serial0/0/0`) que vers l'IP du next-hop — utile en cas de problème de résolution récursive.
- **`write memory` seul ne suffit pas** : sans sauvegarde du fichier `.pkt` (Ctrl+S dans Packet Tracer), une configuration peut se perdre entre deux sessions.
- **Le relais DHCP (`ip helper-address`) exige un pool DHCP dont le "Default Gateway" correspond exactement à l'IP de la sous-interface d'origine** (le champ `giaddr`) — sans ce pool côté serveur, la requête relayée n'obtient jamais de réponse.
- **Un ping simple (`ping X.X.X.X`) n'utilise pas forcément la bonne source** pour matcher une ACL VPN — utiliser le ping étendu (`ping` puis `Extended commands: y`, `Source address or interface: ...`) pour tester le tunnel correctement.

---

## 6. Checklist de vérification finale

- [ ] VLANs + trunks opérationnels (Siège et Agence)
- [ ] RSTP : root bridge défini, port redondant bloqué
- [ ] HSRP : bascule testée entre R-Sige-Edge et R2-Siege
- [ ] DHCP/DNS/Web fonctionnels sur tous les VLANs (Siège en direct, Agence via relais)
- [ ] OSPF converge sur les routeurs de chaque site
- [ ] NAT/PAT fonctionnel vers Internet simulé, sans intercepter le trafic inter-sites
- [ ] VPN IPsec monté entre les deux sites (`show crypto isakmp sa` en `QM_IDLE`)
- [ ] ACL de sécurité testées (trafic autorisé/bloqué vérifié)
- [ ] Port security actif sur les accès

## 7. Pour aller plus loin (bonus)
- Serveur Syslog centralisé + AAA (RADIUS) pour l'authentification admin
- 802.1X sur les ports d'accès (lien avec ISE/NAC)
- Simulation d'attaque (MAC flooding, DHCP spoofing) pour valider les contre-mesures
