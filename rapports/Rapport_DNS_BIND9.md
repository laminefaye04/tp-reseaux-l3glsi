# Rapport TP — DNS (BIND9) : zone directe et zone inverse

**Date d’exécution :** 2026-12-15 (vérifications du 2026-12-16)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Serveur DNS :** Ubuntu `ubuntuu` — `192.168.10.1` (enp0s8, réseau isolé)  
**Client de test :** Kali — `192.168.10.254` (vboxnet0, même réseau isolé)  

> **Authenticité :** toutes les commandes ont été exécutées réellement sur Ubuntu (SSH) et Kali. Les captures ci-dessous sont des captures terminal réelles (sorties observées). Aucun mot de passe/clé privée n’est inclus.

---

## 1. Objectif du TP

Installer et configurer **BIND9** pour :
- créer une **zone directe** (nom → adresse IP) ;
- créer une **zone inverse** (adresse IP → nom) ;
- valider la configuration (`named-checkconf`, `named-checkzone`) ;
- tester la résolution depuis le client Kali avec `dig`.

## 2. Environnement réseau réel

Le DNS est testé sur le réseau isolé du labo (host-only VirtualBox `vboxnet0`), séparé du LAN 192.168.1.x.

**Réseau Ubuntu (serveur DNS) :**

![Réseau Ubuntu](../captures/vnc_02_reseau_ubuntu.png)

**Réseau Kali (client DNS) :**

![Réseau Kali](../captures/vnc_03_reseau_kali.png)

**Explication :** le serveur DNS répond sur `192.168.10.1` (enp0s8). Kali utilise `192.168.10.254` sur `vboxnet0` pour interroger le DNS du labo. L’interface `enp0s3` (192.168.1.135) reste l’interface bridged d’administration (non utilisée pour ce test DNS).

## 3. Étape 1 — Installation de BIND9 (Ubuntu)

**Commandes exécutées :**
```bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils
sudo systemctl enable --now bind9
```

**Vérification du service (état réel) :**
- BIND9 installé (`named -v` : BIND 9.20.x).
- service `bind9` actif.

*(La preuve de l’état actif apparaît dans la capture “checks BIND9” à l’étape 4.)*

## 4. Étape 2 — Configuration de BIND9

### 4.1 `named.conf.options` et `named.conf.local`

**Preuve réelle (fichiers de configuration) :**

![Configuration BIND9 options et local](../captures/dns_01_conf_bind.png)

**Explication détaillée :**

Dans `named.conf.options` :
- `directory "/var/cache/bind";` : répertoire de travail de BIND.
- `listen-on { 127.0.0.1; 192.168.10.1; 192.168.1.135; };` : BIND écoute en IPv4 sur localhost et les IP du serveur (dont l’IP du labo 192.168.10.1).
- `allow-query { any; };` : autorise les requêtes DNS (adapté au labo ; en prod on restreindrait).
- `allow-recursion { 127.0.0.0/8; 192.168.10.0/24; 192.168.1.0/24; };` : limite la récursion aux réseaux locaux.
- `forwarders { 1.1.1.1; 8.8.8.8; };` : redirige les requêtes externes vers des résolveurs publics.
- `dnssec-validation auto;` : validation DNSSEC automatique.

Dans `named.conf.local` :
- déclare la **zone directe** `polytech.local` (type master) avec le fichier `/etc/bind/zones/db.polytech.local`.
- déclare la **zone inverse** `10.168.192.in-addr.arpa` (type master) avec le fichier `/etc/bind/zones/db.192.168.10`.
- Le nom de la zone inverse correspond au réseau `192.168.10.0/24` écrit en ordre inverse (`10.168.192`).

### 4.2 Fichiers de zone

**Preuve réelle (zone directe + inverse) :**

![Fichiers de zones DNS](../captures/dns_02_fichiers_zones.png)

**Explication — zone directe `db.polytech.local` :**
- `$TTL 3600` : durée de cache par défaut (1h).
- `SOA ns1.polytech.local. admin.polytech.local.` : enregistrement d’autorité (serveur principal + contact admin).
- `Serial 2026121501` : numéro de série (à incrémenter à chaque modification).
- `NS ns1.polytech.local.` : serveur DNS autoritaire de la zone.
- `A` : associe un nom à une IPv4.
  - `ns1` → `192.168.10.1` (serveur DNS)
  - `www` → `192.168.10.1`
  - `srv-dhcp` → `192.168.10.1`
- Le point final sur les FQDN (`ns1.polytech.local.`) évite que BIND ajoute le nom de zone.

**Explication — zone inverse `db.192.168.10` :**
- Même SOA/NS pour la cohérence.
- `PTR` : associe une IP (dernier octet) à un nom.
  - `1` → `ns1.polytech.local.` (correspond à 192.168.10.1)
  - `1` → `www.polytech.local.`
- La zone inverse permet les requêtes `dig -x 192.168.10.1`.

## 5. Étape 3 — Vérification de la configuration et redémarrage

**Commandes exécutées :**
```bash
sudo named-checkconf
sudo named-checkzone polytech.local /etc/bind/zones/db.polytech.local
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/zones/db.192.168.10
sudo systemctl restart bind9
sudo systemctl is-active bind9
```

**Preuve réelle :**

![Checks BIND9](../captures/dns_03_checks_bind.png)

**Explication détaillée :**
- `named-checkconf` sans sortie d’erreur = syntaxe des fichiers de conf OK.
- `named-checkzone ...` affiche `loaded serial 2026121501` puis `OK` pour chaque zone : les fichiers de zone sont valides.
- `systemctl is-active bind9` renvoie `active` : le service DNS tourne.

## 6. Étape 4 — Tests de résolution (depuis Kali)

**Commandes exécutées depuis Kali (client) :**
```bash
dig @192.168.10.1 ns1.polytech.local A +noall +answer +comments
dig @192.168.10.1 www.polytech.local A +short
dig @192.168.10.1 -x 192.168.10.1 +noall +answer +comments
```

**Preuve réelle (tests depuis Kali) :**

![Tests dig depuis Kali](../captures/dns_04_tests_dig_kali.png)

**Explication détaillée des résultats :**
- `@192.168.10.1` : on interroge directement le serveur BIND9 Ubuntu sur le réseau isolé.
- `status: NOERROR` : la résolution a réussi.
- `flags: qr aa rd ra` : `aa` = *Authoritative Answer* (le serveur fait autorité pour la zone) — preuve que c’est bien notre BIND9 qui répond.
- `ns1.polytech.local.` → `192.168.10.1` : résolution directe OK.
- `www.polytech.local.` → `192.168.10.1` : résolution directe OK.
- `-x 192.168.10.1` renvoie `ns1.polytech.local.` et `www.polytech.local.` : résolution inverse OK (PTR).
- L’avertissement `.local` (réservé mDNS) est normal dans ce labo ; le résultat est correct.

## 7. Résultats observés

| Test | Attendu | Observé | Statut |
|---|---|---|---|
| Syntaxe BIND | pas d’erreur | `named-checkconf` OK | Réussi |
| Zone directe | serial chargé + OK | `loaded serial 2026121501` / OK | Réussi |
| Zone inverse | serial chargé + OK | `loaded serial 2026121501` / OK | Réussi |
| Service BIND9 | actif | `active` | Réussi |
| Résolution directe ns1 (Kali) | 192.168.10.1 | 192.168.10.1 (NOERROR, aa) | Réussi |
| Résolution directe www (Kali) | 192.168.10.1 | 192.168.10.1 | Réussi |
| Résolution inverse (Kali) | nom(s) PTR | ns1.polytech.local., www.polytech.local. | Réussi |

## 8. Problèmes rencontrés / remarques

- **`.local` réservé mDNS** : avertissement de `dig`, mais la résolution DNS BIND fonctionne correctement dans ce contexte de TP.
- **Zone inverse limitée au réseau de labo** : la zone inverse couvre `192.168.10.0/24` (réseau isolé). L’IP bridged `192.168.1.135` n’a pas de PTR dans cette zone.
- **Sécurité** : récursion limitée aux réseaux locaux ; en production, restreindre aussi `allow-query` et le transfert de zone.

## 9. Conclusion

Le TP DNS a été réalisé avec succès sur les machines réelles : BIND9 installé et configuré sur Ubuntu, zone directe `polytech.local` et zone inverse `10.168.192.in-addr.arpa` créées et validées (`checkconf/checkzone OK`), service actif, et résolutions directe/inverse confirmées depuis Kali (`dig @192.168.10.1`).
