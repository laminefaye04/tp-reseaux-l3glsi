# Exercice de synthèse — DNS, DHCP et accès distant

**Nom :** Mamadou Lamine Faye
**Classe :** GLSI3B
**Domaine :** `group56.lab`
**Réseau isolé :** `192.168.56.0/24`

> Le sujet indiquait `groupeX.lab`; pour ce labo, `X=56` a été retenu, d’où `group56.lab`. Les commandes et résultats ci-dessous proviennent de la configuration/test des VMs. Les sorties brutes sont conservées dans [`preuves/`](preuves/) et les fichiers de configuration (sans secret TSIG) dans [`configs/`](configs/).

## 1. Architecture du labo

Le réseau de test est un réseau VirtualBox **Host-only** `vboxnet0`, avec le DHCP VirtualBox désactivé. Les VMs utilisent aussi une carte NAT pour les mises à jour et l’administration ; aucune VM DHCP n’est connectée en mode bridged au LAN de la box. Kea écoute seulement sur l’interface labo `enp0s8`.

| Hôte | Rôle | Adresse labo | Services principaux |
|---|---|---:|---|
| `ns1` | DNS primaire, cache récursif | `192.168.56.10` | BIND9, zones principale et inverse |
| `ns2` | DNS secondaire | `192.168.56.11` | BIND9, zones transférées avec TSIG |
| `dhcp` | DHCPv4 | `192.168.56.5` | Kea, UDP/67 sur `enp0s8` uniquement |
| `srv-web` | Serveur d’accès distant | `192.168.56.20` | SSH, TigerVNC, noVNC/websockify |
| `client1` | Client de test (Kali) | **`192.168.56.100` réservé par Kea** | DNS/DHCP, ping, SSH, navigateur |

Sur l’hôte Kali, le profil NetworkManager `group56-client1` utilise DHCP sur `vboxnet0`, ne crée pas de route par défaut et reçoit le domaine de recherche `group56.lab` ainsi que les DNS `.10` et `.11`. Les VMs utilisent une carte NAT pour l’accès sortant et des redirections SSH locales de l’hôte vers les ports 22 des VMs : `2221` (ns1), `2222` (ns2), `2223` (dhcp), `2224` (srv-web). Elles ne sont pas en mode bridged. Chaque clone a été limité à 1 Go de RAM et 1 vCPU.

L’ancienne VM `ubuntuu` a été laissée **éteinte** après clonage : elle contient l’ancien labo et son ancien Kea pourrait interférer si elle était reconnectée au même réseau host-only.

## 2. DNS primaire : récursion, redirecteur et ACL

BIND9 est installé sur `ns1`. Le service écoute sur `127.0.0.1` et `192.168.56.10`; les requêtes et la récursion sont limitées à localhost et au LAN `192.168.56.0/24`. Le redirecteur est configuré sur `1.1.1.1` et `8.8.8.8`, avec `forward only`.

Après vidage ciblé du cache, deux requêtes identiques pour `google.com` ont donné des temps de **218 ms puis 0 ms** (mesure faite sur ns1). Les temps dépendent du réseau et peuvent varier d’un essai à l’autre.

## 3. Zones directe et inverse

La zone directe est `group56.lab`, serial actuel **`2026121604`**. Elle contient SOA, NS, A pour les machines fixes et `client1`, CNAME `ssh`/`novnc`, MX et TXT. Le PTR de `client1` correspond à sa réservation DHCP actuelle `.100`.

La zone inverse est `56.168.192.in-addr.arpa`. `named-checkconf` et `named-checkzone` ont validé les configurations. Les requêtes `dig` confirment les enregistrements directs et les PTR des adresses fixes.

Les fichiers actifs sont disponibles dans `configs/` : `ns1_db.group56.lab`, `ns1_db.192.168.56`, et les configurations BIND de ns1/ns2. Le fichier secret TSIG n’est volontairement pas dans le dépôt.

## 4. SSH et noVNC par nom

Depuis Kali, la connexion SSH par `ssh.group56.lab` aboutit à `srv-web`. Le serveur VNC TigerVNC est en session `:2`, limité à localhost (`127.0.0.1:5902`). Le service websockify sert noVNC sur `127.0.0.1:6080`; les deux services sont persistants via systemd. Un tunnel SSH vers le nom `novnc.group56.lab` donne une réponse HTTP **200** pour `vnc.html`.

**Limite à signaler :** les tests exécutés ici ont validé la résolution, SSH et l’accès HTTP noVNC à travers le tunnel. L’authentification interactive dans l’interface web noVNC avec le mot de passe VNC n’a pas été saisie/observée par l’agent ; cette dernière vérification visuelle reste à faire dans le navigateur si le professeur exige une capture de session graphique ouverte.

## 5. Intégration Kea / client1

Kea distribue :
- une réservation DHCP pour Kali (`client1`) à `192.168.56.100` ;
- les DNS `192.168.56.10` et `192.168.56.11` ;
- `domain-name` et `domain-search` = `group56.lab`.

Le pool dynamique est `192.168.56.101–192.168.56.200`. La configuration est restreinte à `enp0s8`. NetworkManager affiche le bail `.100`, les deux DNS et le domaine de recherche. `getent hosts srv-web` et `ping srv-web` résolvent le nom court et atteignent `192.168.56.20`.

## 6. Secondaire, transfert, propagation et bascule

`ns2` sert les deux zones en secondaire. Une modification de zone accompagnée de l’incrément du serial a été notifiée et transférée depuis ns1 ; les journaux de ns2 montrent le transfert avec TSIG et le serial `2026121604`. La donnée de test est résolue sur ns2.

Un essai `dig @192.168.56.10 group56.lab AXFR` depuis Kali reçoit **REFUSED**, car le transfert est réservé à la clé TSIG utilisée par ns2.

Pour le test de bascule, le service BIND de ns1 a été arrêté. Pendant cet arrêt, ns2 a encore résolu `srv-web.group56.lab`, `securetest.group56.lab` et le PTR de srv-web. BIND a ensuite été redémarré sur ns1.

## 7. Sécurisation et journaux

- La clé de transfert `transfer-group56` utilise HMAC-SHA256 ; sa valeur secrète reste locale sur ns1/ns2 et n’est pas publiée.
- `version.bind` renvoie `"none"`.
- UFW applique `deny incoming` par défaut. Les ports DNS TCP/UDP 53 sont autorisés depuis le réseau labo uniquement ; UDP/67 n’est autorisé sur le serveur DHCP que sur l’interface labo. SSH est autorisé pour l’administration.
- Les journaux systemd montrent l’allocation Kea et les transferts de zones authentifiés par TSIG.

## 8. Résultats et points restants

| Exigence | État observé |
|---|---|
| Cache récursif et redirecteur | Validé (218 ms puis 0 ms lors de la mesure consignée) |
| Zone directe : SOA, NS, A, CNAME, MX, TXT | Validée |
| Zone inverse et `dig -x` | Validée |
| DHCP : IP, DNS, domaine de recherche ; ping nom court | Validé avec NetworkManager sur Kali |
| SSH par nom | Validé |
| noVNC par nom via tunnel SSH | Page HTTP 200 validée ; authentification/affichage graphique final à confirmer manuellement |
| Secondaire, notify, propagation du serial | Validé |
| AXFR anonyme depuis client1 | Refusé comme attendu |
| Résolution quand ns1 est arrêté | Validée via ns2 |
| TSIG, version masquée, filtrage et journaux | Validés |

## 9. Preuves

Les sorties de commandes réelles sont rangées dans [`preuves/`](preuves/) : réseau et services, cache, zones, DHCP/client1, sécurité/TSIG, bascule et noVNC.

### Captures d’écran du terminal

Ces captures montrent des commandes exécutées dans le terminal pendant la vérification du labo :

![Client1 : bail réseau, DNS et résolution des enregistrements](../captures/exercice_01_client_dhcp_dns.png)

![DNS : enregistrements, refus AXFR anonyme et version masquée](../captures/exercice_02_dns_securite.png)

![DNS récursif : requête et temps de réponse du cache](../captures/exercice_03_cache_dns.png)

![Secondaire DNS : serial propagé et enregistrements servis par ns2](../captures/exercice_04_dns_secondaire.png)

![Connectivité IP de client1 vers srv-web](../captures/exercice_05_ping_srvweb.png)

La connexion graphique noVNC avec saisie du mot de passe VNC reste à confirmer manuellement dans le navigateur ; ces captures du terminal ne prétendent pas montrer une session VNC ouverte.
