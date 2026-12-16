# Rapport TP — DNS (BIND9) : zone directe et zone inverse

**Date d’exécution :** 2026-12-15 (vérifications 2026-12-16)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Serveur DNS :** Ubuntu `ubuntuu` (`vboxuser`) — `192.168.10.1` (enp0s8, réseau isolé)  
**Client de test :** Kali (`cypher221@192`) — `192.168.10.254` (vboxnet0, réseau isolé)

> **Authenticité :** chaque étape ci-dessous correspond à une commande exécutée réellement sur Kali ou Ubuntu. Chaque capture montre la sortie réelle. Aucun mot de passe ni clé privée n’est affiché.

---

## 1. Objectif

- Installer et configurer **BIND9** sur Ubuntu.
- Créer une **zone directe** `polytech.local` (nom → IP).
- Créer une **zone inverse** `10.168.192.in-addr.arpa` (IP → nom).
- Vérifier la syntaxe/configuration.
- Tester la résolution depuis Kali avec `dig`.

---

## 2. Vérification du réseau (préalable)

### 2.1 Réseau Ubuntu (serveur DNS)

**Commande :** `ip -br a`

![IP Ubuntu](../captures/vnc_02_ubuntu_ip_a.png)

**Explication :** le serveur DNS Ubuntu possède `192.168.10.1/24` sur `enp0s8` (réseau isolé labo) — c’est l’adresse sur laquelle BIND répondra pour le test. `192.168.1.135/24` sur `enp0s3` sert à l’administration SSH.

### 2.2 Réseau Kali (client DNS)

**Commande :** `ip -br a`

![IP Kali](../captures/vnc_04_kali_ip_a.png)

**Explication :** Kali possède `192.168.10.254/24` sur `vboxnet0` (même réseau isolé que le serveur). Les requêtes DNS de test seront envoyées vers `192.168.10.1`.

---

## 3. Étape 1 — Installation de BIND9 (Ubuntu)

**Commandes exécutées :**
```bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils
```

**Vérification :** `dpkg -l bind9 bind9-utils dnsutils | grep ^ii`

![Installation BIND9](../captures/dns_01_install_bind.png)

**Explication :** les paquets `bind9` (serveur DNS), `bind9-utils` (outils comme `named-checkconf/checkzone`) et `dnsutils` (outils DNS) sont installés (`ii`).

---

## 4. Étape 2 — Configuration de BIND9

### 4.1 Fichier `/etc/bind/named.conf.options`

**Commande :** `sudo cat /etc/bind/named.conf.options`

![named.conf.options](../captures/dns_02_named_options.png)

**Explication :**
- `directory "/var/cache/bind";` : répertoire de travail.
- `listen-on { 127.0.0.1; 192.168.10.1; 192.168.1.135; };` : BIND écoute sur localhost et les IP du serveur (dont `192.168.10.1` du labo).
- `allow-query { any; };` : accepte les requêtes (contexte TP/labo).
- `allow-recursion { 127.0.0.0/8; 192.168.10.0/24; 192.168.1.0/24; };` : récursion limitée aux réseaux locaux.
- `forwarders { 1.1.1.1; 8.8.8.8; };` : redirection des requêtes non locales.
- `dnssec-validation auto;` : validation DNSSEC.

### 4.2 Fichier `/etc/bind/named.conf.local` (déclaration des zones)

**Commande :** `sudo cat /etc/bind/named.conf.local`

![named.conf.local](../captures/dns_03_named_local.png)

**Explication :**
- Zone directe `polytech.local` (master) → fichier `/etc/bind/zones/db.polytech.local`.
- Zone inverse `10.168.192.in-addr.arpa` (master) → fichier `/etc/bind/zones/db.192.168.10` (inverse de `192.168.10.0/24`).

### 4.3 Fichier de zone directe

**Commande :** `sudo cat /etc/bind/zones/db.polytech.local`

![Zone directe](../captures/dns_04_zone_directe.png)

**Explication :**
- `SOA` définit le serveur principal (`ns1.polytech.local.`) et le contact admin.
- `Serial 2026121501` : version de la zone.
- `@ IN NS ns1.polytech.local.` : serveur DNS autoritaire.
- Enregistrements `A` : `ns1` → `192.168.10.1`, `www` → `192.168.10.1`, `srv-dhcp` → `192.168.10.1`.

### 4.4 Fichier de zone inverse

**Commande :** `sudo cat /etc/bind/zones/db.192.168.10`

![Zone inverse](../captures/dns_05_zone_inverse.png)

**Explication :**
- `PTR` mappe l’IP vers le nom.
- `1 IN PTR ns1.polytech.local.` = `192.168.10.1` → `ns1.polytech.local`.
- `1 IN PTR www.polytech.local.` = `192.168.10.1` → `www.polytech.local`.

---

## 5. Étape 3 — Vérification de la configuration

### 5.1 Vérification de la syntaxe globale

**Commande :** `sudo named-checkconf && echo OK`

![named-checkconf](../captures/dns_06_named_checkconf.png)

**Explication :** aucune erreur affichée et `OK` retourné → syntaxe correcte.

### 5.2 Vérification de la zone directe

**Commande :** `sudo named-checkzone polytech.local /etc/bind/zones/db.polytech.local`

![checkzone directe](../captures/dns_07_checkzone_directe.png)

**Explication :** `loaded serial 2026121501` puis `OK` → zone directe valide.

### 5.3 Vérification de la zone inverse

**Commande :** `sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/zones/db.192.168.10`

![checkzone inverse](../captures/dns_08_checkzone_inverse.png)

**Explication :** `loaded serial 2026121501` puis `OK` → zone inverse valide.

### 5.4 Redémarrage/état du service BIND9

**Commandes :**
```bash
sudo systemctl restart bind9
sudo systemctl is-active bind9
sudo ss -tulnp | grep ':53'
```

![Statut bind9](../captures/dns_09_bind_status_ss.png)

**Explication :** le service est `active` et `named` écoute sur le port 53 (TCP/UDP), ce qui confirme que le serveur DNS est en service.

---

## 6. Étape 4 — Tests de résolution depuis Kali

### 6.1 Test résolution directe (enregistrement A `ns1`)

**Commande :** `dig @192.168.10.1 ns1.polytech.local A +noall +answer +comments`

![dig ns1](../captures/dns_10_dig_ns1.png)

**Explication :** `@192.168.10.1` interroge notre serveur BIND. La réponse `NOERROR` avec `aa` (authoritative answer) montre que la zone `polytech.local` est bien servie par notre serveur ; `ns1.polytech.local` résout vers `192.168.10.1`.

### 6.2 Test résolution directe (`www`)

**Commande :** `dig @192.168.10.1 www.polytech.local A +short`

![dig www](../captures/dns_11_dig_www.png)

**Explication :** `www.polytech.local` renvoie `192.168.10.1` (résolution directe OK).

### 6.3 Test résolution inverse (PTR)

**Commande :** `dig @192.168.10.1 -x 192.168.10.1 +noall +answer +comments`

![dig reverse](../captures/dns_12_dig_reverse.png)

**Explication :** la requête inverse (`-x`) sur `192.168.10.1` renvoie les PTR `ns1.polytech.local.` et `www.polytech.local.` avec `NOERROR` → résolution inverse OK.

---

## 7. Résultats observés

| Test | Commande | Résultat observé | Statut |
|---|---|---|---|
| Installation BIND9 | `dpkg -l ...` | paquets installés | Réussi |
| Syntaxe config | `named-checkconf` | OK | Réussi |
| Zone directe | `named-checkzone polytech.local ...` | serial 2026121501 / OK | Réussi |
| Zone inverse | `named-checkzone 10.168.192.in-addr.arpa ...` | serial 2026121501 / OK | Réussi |
| Service DNS | `systemctl is-active bind9` | active | Réussi |
| Résolution directe ns1 | `dig @192.168.10.1 ns1...` | 192.168.10.1, NOERROR, aa | Réussi |
| Résolution directe www | `dig @192.168.10.1 www...` | 192.168.10.1 | Réussi |
| Résolution inverse | `dig @192.168.10.1 -x 192.168.10.1` | PTR ns1/www.polytech.local | Réussi |

## 8. Problèmes / remarques

- Avertissement `dig` sur `.local` réservé au mDNS : attendu en labo, mais la résolution BIND fonctionne.
- Zone inverse créée pour le réseau de labo `192.168.10.0/24` (pas pour 192.168.1.0/24).

## 9. Conclusion

BIND9 est installé, configuré et validé sur Ubuntu. Les zones directe et inverse fonctionnent et les tests `dig` depuis Kali confirment la résolution correcte (directe + inverse) via le serveur `192.168.10.1`.
