# Exercice de synthèse — DNS, DHCP et accès distant

**Nom :** Mamadou Lamine Faye
**Classe :** GLSI3B
**Domaine :** `group56.lab`
**Réseau isolé :** `192.168.56.0/24`

> Le sujet indiquait `groupeX.lab`; pour ce labo, `X=56` a été retenu, d’où `group56.lab`. Les commandes et résultats ci-dessous proviennent des tests consignés sur les VMs. Les PNG sont des rendus visuels lisibles de ces sorties réelles, avec le style de terminal Kali ou Ubuntu — pas des photos du bureau. Les sorties brutes sont conservées dans [preuves texte](../captures/) et les configurations, sans secret TSIG, dans [configurations](../configs/group56/).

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

### Vérifications du réseau et des services

La première capture vérifie l’adresse et la route du client Kali sur le réseau host-only. Les captures suivantes montrent, service par service, les adresses labo et l’état des services sur les quatre VMs.

**01 — Kali : interface host-only et route du labo**

`ip -4 -br a` affiche rapidement l’adresse IPv4 de Kali. La route confirme que le réseau labo est bien `192.168.56.0/24`.

![01 — Kali : interface host-only et route du labo](../captures/exercice_g56_01_reseau_client.png)

**02 — ns1 : adresse labo et BIND actif**

Je vérifie par SSH que la machine répond comme `ns1`, porte l’adresse `.10` sur son interface labo et que BIND est actif.

![02 — ns1 : adresse labo et BIND actif](../captures/exercice_g56_02_service_ns1.png)

**03 — ns2 : adresse labo et BIND actif**

Même contrôle pour le secondaire : `ns2` doit répondre sur `.11` et son service BIND doit être actif.

![03 — ns2 : adresse labo et BIND actif](../captures/exercice_g56_03_service_ns2.png)

**04 — dhcp : Kea actif et écoute UDP/67 sur le réseau isolé**

Cette sortie confirme que Kea fonctionne et écoute sur UDP/67 à l’adresse labo `.5`, et non sur le LAN de la box.

![04 — dhcp : Kea actif et écoute UDP/67 sur le réseau isolé](../captures/exercice_g56_04_service_kea.png)

**05 — srv-web : SSH/VNC/noVNC actifs et ports d’écoute**

Les états `active` confirment que SSH, TigerVNC et websockify tournent. Les ports VNC/noVNC sont liés à localhost pour passer par le tunnel SSH.

![05 — srv-web : SSH/VNC/noVNC actifs et ports d’écoute](../captures/exercice_g56_05_services_srvweb.png)


### Commandes simples à refaire et à expliquer

Les captures gardent les commandes de preuve consignées. Pour refaire les vérifications en classe, voici des versions courtes avec leur rôle ; les adresses correspondent au réseau de ce labo.

**Depuis Kali (client1) :**

- `ip -4 -br a show vboxnet0` — vérifier l’adresse du client sur le réseau isolé.
- `nmcli -f IP4.ADDRESS,IP4.DNS,IP4.DOMAIN device show vboxnet0` — afficher le bail, les DNS et le domaine reçus.
- `dig @192.168.56.10 srv-web.group56.lab A +short` — demander l’adresse de `srv-web` à ns1.
- `dig @192.168.56.10 -x 192.168.56.20 +short` — faire la résolution inverse de srv-web.
- `dig @192.168.56.11 group56.lab SOA +short` — lire le serial servi par le secondaire ns2.
- `getent hosts srv-web` puis `ping -c 2 srv-web` — vérifier la résolution courte et la connectivité.
- `dig @192.168.56.10 group56.lab AXFR +time=2 +tries=1` — vérifier qu’un transfert non autorisé est refusé.
- `dig @192.168.56.10 version.bind chaos txt +short` — vérifier que la version BIND est masquée.
- `ssh vboxuser@ssh.group56.lab hostname` — ouvrir SSH par le nom DNS et afficher le nom du serveur.

**Sur les serveurs Ubuntu concernés :**

- `sudo named-checkzone group56.lab /etc/bind/zones/db.group56.lab` — valider la zone directe.
- `sudo systemctl is-active bind9` — vérifier si BIND tourne.
- `sudo systemctl is-active kea-dhcp4-server` et `sudo ss -lunp | grep :67` — vérifier Kea et son port DHCP.
- `sudo grep '^192.168.56.100,' /var/lib/kea/kea-leases4.csv` — vérifier le bail réservé à client1.
- `sudo rndc flushname google.com`, puis `dig @127.0.0.1 google.com +stats` — vider une entrée et observer la requête DNS.

**Pour noVNC, depuis Kali :**

- `ssh -fN -L 16080:localhost:6080 vboxuser@novnc.group56.lab` — créer le tunnel SSH local.
- `curl -s http://localhost:16080/vnc.html | head -n 2` — vérifier que la page web répond dans le tunnel.

Ces commandes courtes servent de mémo pour refaire et expliquer les tests ; les sorties brutes et les captures de preuve restent conservées séparément.

## 2. DNS primaire : récursion, redirecteur et ACL

BIND9 est installé sur `ns1`. Le service écoute sur `127.0.0.1` et `192.168.56.10`; les requêtes et la récursion sont limitées à localhost et au LAN `192.168.56.0/24`. Le redirecteur est configuré sur `1.1.1.1` et `8.8.8.8`, avec `forward only`.

Après vidage ciblé du cache, deux requêtes identiques pour `google.com` ont donné des temps de **218 ms puis 0 ms** (mesure faite sur ns1). Les temps dépendent du réseau et peuvent varier d’un essai à l’autre.

**06 — Cache récursif : première requête et réponse répétée**

`rndc flushname` vide l’entrée de cache avant le test. La première requête prend 218 ms ; la seconde, servie depuis le cache, 0 ms.

![06 — Cache récursif : première requête et réponse répétée](../captures/exercice_g56_06_cache_recursif.png)

## 3. Zones directe et inverse

La zone directe est `group56.lab`, serial actuel **`2026121604`**. Elle contient SOA, NS, A pour les machines fixes et `client1`, CNAME `ssh`/`novnc`, MX et TXT. Le PTR de `client1` correspond à sa réservation DHCP actuelle `.100`.

La zone inverse est `56.168.192.in-addr.arpa`. `named-checkconf` et `named-checkzone` ont validé les configurations. Les requêtes `dig` confirment les enregistrements directs et les PTR des adresses fixes.

### Vérifications des zones et des réponses DNS

Chaque capture ci-dessous conserve la commande de contrôle ou le groupe de requêtes et sa sortie observée.

**07 — Vérification de la zone directe sur ns1**

`named-checkzone` vérifie que BIND peut charger la zone directe et que son serial est bien `2026121604`. `OK` indique que le contrôle passe.

![07 — Vérification de la zone directe sur ns1](../captures/exercice_g56_07_zone_direct_check.png)

**08 — Vérification de la zone inverse sur ns1**

Même vérification pour la zone inverse, qui associe les adresses du réseau aux noms des machines.

![08 — Vérification de la zone inverse sur ns1](../captures/exercice_g56_08_zone_reverse_check.png)

**09 — Interrogation des SOA, NS, A, MX, TXT et CNAME depuis Kali**

Chaque itération de `dig` demande un type d’enregistrement à ns1. Les réponses montrent les serveurs DNS, les adresses, le MX, le TXT et les alias.

![09 — Interrogation des SOA, NS, A, MX, TXT et CNAME depuis Kali](../captures/exercice_g56_09_zone_direct_records.png)

**10 — Résolution inverse des cinq adresses du labo depuis Kali**

Les requêtes `dig -x` vérifient que les cinq adresses fixes et réservées retournent leur nom PTR attendu.

![10 — Résolution inverse des cinq adresses du labo depuis Kali](../captures/exercice_g56_10_zone_reverse_records.png)

Les fichiers actifs sont disponibles dans `configs/` : `ns1_db.group56.lab`, `ns1_db.192.168.56`, et les configurations BIND de ns1/ns2. Le fichier secret TSIG n’est volontairement pas dans le dépôt.

## 4. Intégration Kea / client1

Kea distribue :
- une réservation DHCP pour Kali (`client1`) à `192.168.56.100` ;
- les DNS `192.168.56.10` et `192.168.56.11` ;
- `domain-name` et `domain-search` = `group56.lab`.

Le pool dynamique est `192.168.56.101–192.168.56.200`. La configuration est restreinte à `enp0s8`. NetworkManager affiche le bail `.100`, les deux DNS et le domaine de recherche. `getent hosts srv-web` et `ping srv-web` résolvent le nom court et atteignent `192.168.56.20`.

### Vérifications DHCP côté client et serveur

Les captures distinguent les options reçues sur Kali, la réservation Kea, les événements du journal, puis la résolution du nom court et le ping.

**11 — Kali : adresse réservée, serveurs DNS et domaine de recherche**

`nmcli` montre les paramètres reçus par l’interface de Kali : bail `.100`, deux DNS et domaine de recherche `group56.lab`.

![11 — Kali : adresse réservée, serveurs DNS et domaine de recherche](../captures/exercice_g56_11_client_dhcp_options.png)

**12 — dhcp : réservation de client1 dans le fichier des baux Kea**

La ligne du CSV Kea confirme que l’adresse `.100` est enregistrée pour `client1`.

![12 — dhcp : réservation de client1 dans le fichier des baux Kea](../captures/exercice_g56_12_reservation_kea.png)

**13 — dhcp : événements d’allocation de baux consignés par Kea**

Le journal garde plusieurs allocations historiques. Les entrées `.101` ont un identifiant client différent ; le bail réservé actuel de Kali est `.100`.

![13 — dhcp : événements d’allocation de baux consignés par Kea](../captures/exercice_g56_13_kea_lease_logs.png)

**14 — Kali : résolution de client1/srv-web et ping du nom court**

`getent` résout les noms courts, puis `ping` envoie deux paquets à `srv-web`. Les deux réponses confirment la connectivité.

![14 — Kali : résolution de client1/srv-web et ping du nom court](../captures/exercice_g56_14_client_names_ping.png)

Le journal Kea conserve aussi des événements d’autres allocations du pool dynamique (`.101`) avec un identifiant client différent. La réservation courante de Kali est `.100`, confirmée par NetworkManager et le fichier de baux.

## 5. DNS secondaire, transfert et propagation

`ns2` sert les deux zones en secondaire. Une modification de zone accompagnée de l’incrément du serial a été notifiée et transférée depuis ns1 ; les journaux de ns2 montrent le transfert avec TSIG et le serial `2026121604`. La donnée de test est résolue sur ns2.

**15 — ns2 renvoie le serial propagé et les enregistrements de test**

Le SOA servi par ns2 porte le même serial que ns1 ; les réponses suivantes confirment que les données de zone sont présentes sur le secondaire.

![ns2 : serial et enregistrements](../captures/exercice_g56_15_secondary_serial_records.png)

**16 — Le journal de ns2 confirme les transferts authentifiés par TSIG**

Le journal montre le transfert réussi des deux zones avec TSIG et le serial attendu. Seul le nom de la clé apparaît, jamais son secret.

![Journal de transfert TSIG](../captures/exercice_g56_16_tsig_transfer_logs.png)

Un essai `dig @192.168.56.10 group56.lab AXFR` depuis Kali reçoit **REFUSED**, car le transfert est réservé à la clé TSIG utilisée par ns2.

**17 — AXFR non signé refusé par ns1**

La tentative de transfert complet sans clé est refusée (`REFUSED`), comme prévu par la configuration.

![AXFR refusé](../captures/exercice_g56_17_axfr_refused.png)

## 6. Sécurisation et journaux

- La clé de transfert `transfer-group56` utilise HMAC-SHA256 ; sa valeur secrète reste locale sur ns1/ns2 et n’est pas publiée.
- `version.bind` renvoie `"none"`.
- UFW applique `deny incoming` par défaut. Les ports DNS TCP/UDP 53 sont autorisés depuis le réseau labo uniquement ; UDP/67 n’est autorisé sur le serveur DHCP que sur l’interface labo. SSH est autorisé pour l’administration.
- Les journaux systemd montrent l’allocation Kea et les transferts de zones authentifiés par TSIG.

`version.bind` est interrogé depuis Kali et renvoie `"none"`. Les captures UFW montrent les règles relevées sur les deux serveurs DNS.

**18 — La version BIND est masquée**

La requête CHAOS `version.bind` ne révèle pas la version du serveur : BIND renvoie `none`.

![version.bind renvoie none](../captures/exercice_g56_18_version_hidden.png)

**19 — Règles UFW relevées sur ns1**

Je contrôle les règles UFW de ns1 : le DNS est autorisé depuis le réseau du labo, tandis que la politique entrante par défaut est restrictive.

![UFW ns1](../captures/exercice_g56_19_firewall_ns1.png)

**20 — Règles UFW relevées sur ns2**

Même contrôle sur ns2 pour vérifier que le secondaire applique les règles prévues.

![UFW ns2](../captures/exercice_g56_20_firewall_ns2.png)

## 7. Test de bascule DNS

Pour le test de bascule, le service BIND de ns1 a été arrêté. Pendant cet arrêt, ns2 a encore résolu `srv-web.group56.lab`, `securetest.group56.lab` et le PTR de srv-web. BIND a ensuite été redémarré sur ns1.

**21 — Arrêt de BIND sur ns1**

J’arrête BIND sur ns1 pour simuler sa panne. Le résultat `inactive` confirme que l’arrêt a bien eu lieu.

![BIND ns1 arrêté](../captures/exercice_g56_21_failover_stop_ns1.png)

**22 — ns2 continue les résolutions pendant l’arrêt de ns1**

Pendant cette panne, les requêtes sont envoyées directement à ns2. Il répond pour les enregistrements directs, le nom de test et le PTR.

![Résolution par le secondaire pendant le failover](../captures/exercice_g56_22_failover_dns_ns2.png)

**23 — Redémarrage de BIND sur ns1**

Après le test, je redémarre BIND sur ns1 ; `active` confirme le retour du service.

![BIND ns1 redémarré](../captures/exercice_g56_23_failover_restart_ns1.png)

## 8. SSH et noVNC par nom

Depuis Kali, la connexion SSH par `ssh.group56.lab` aboutit à `srv-web`. Le serveur VNC TigerVNC est en session `:2`, limité à localhost (`127.0.0.1:5902`). Le service websockify sert noVNC sur `127.0.0.1:6080`; les deux services sont persistants via systemd. Un tunnel SSH vers le nom `novnc.group56.lab` donne une réponse HTTP **200** pour `vnc.html`.

**Limite à signaler :** les tests exécutés ici ont validé la résolution, SSH et l’accès HTTP noVNC à travers le tunnel. L’authentification interactive dans l’interface web noVNC avec le mot de passe VNC n’a pas été saisie/observée par l’agent ; cette dernière vérification visuelle reste à faire dans le navigateur si le professeur exige une capture de session graphique ouverte.

La capture 24 montre l’accès SSH par l’alias DNS. La capture 25 reprend, dans la même séquence de terminal, l’ouverture du tunnel SSH local et le test HTTP de `vnc.html` à travers ce tunnel.

**24 — Connexion SSH à srv-web par son alias DNS**

La connexion SSH utilise l’alias DNS `ssh.group56.lab`. Le nom d’hôte retourné est `srv-web`.

![24 — Connexion SSH à srv-web par son alias DNS](../captures/exercice_g56_24_ssh_alias.png)

**25 — Page noVNC accessible dans le tunnel SSH : HTTP 200**

La première commande ouvre le tunnel local ; `curl` demande ensuite la page noVNC à travers ce tunnel et reçoit HTTP 200. Cela valide la page web, pas encore la saisie interactive du mot de passe VNC.

![Tunnel SSH puis réponse HTTP 200 de noVNC](../captures/exercice_g56_25_novnc_tunnel_http.png)

## 9. Résultats et points restants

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

## 10. Sources des preuves

Les captures sont présentées au fil des étapes, avec une explication pour chaque commande ou test. Leurs sorties sources sont conservées dans [preuves texte](../captures/) ; les configurations publiées dans [configurations](../configs/group56/) ne contiennent pas le secret TSIG. La fermeture propre du tunnel, étape de nettoyage, est également consignée dans `../captures/exercice_g56_preuve_06_failover_ssh_novnc.txt`.
