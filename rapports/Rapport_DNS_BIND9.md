# Rapport TP — DNS (BIND9)

**Date d’exécution :** 2026-12-15  
**Serveur DNS :** Ubuntu `ubuntuu` (`192.168.10.1` sur `enp0s8`, réseau isolé TP ; `192.168.1.135` sur `enp0s3`)  
**Client de test :** Kali (`192.168.10.254` sur `vboxnet0` host-only, même réseau isolé 192.168.10.0/24)  
**Accès réel :** commandes exécutées sur Kali et sur Ubuntu via SSH (BatchMode) avec sudo autorisé par l’utilisateur.

> Aucun mot de passe/clé privée n’est inclus.

## 1. Vérification préalable réseau (réelle)

- Ubuntu : enp0s3 `192.168.1.135/24` (bridged LAN box), enp0s8 `192.168.10.1/24` (host-only isolé). 
- Kali : vboxnet0 `192.168.10.254/24` (côté hôte), connectivité IP vers `192.168.10.1` OK (test ping préalable).
- Le service DNS a été configuré pour écouter/répondre sur les interfaces du labo ; les tests client ont été faits contre `192.168.10.1` (réseau isolé).
- Preuves : `captures/cmd_kali_etat_reseau.txt`, `captures/cmd_ubuntu_etat_reseau.txt`.

## 2. Installation BIND9 (exécuté)

Commande (Ubuntu) :
```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y bind9 bind9-utils dnsutils
```
Résultat observé : `INSTALL_OK` (installation réalisée). Service `named/bind9` actif après configuration.

## 3. Configuration réalisée (exécutée)

### 3.1 `/etc/bind/named.conf.options` (extrait appliqué)
```conf
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.10.1; 192.168.1.135; };
    allow-query { any; };
    allow-recursion { 127.0.0.0/8; 192.168.10.0/24; 192.168.1.0/24; };
    forwarders { 1.1.1.1; 8.8.8.8; };
    dnssec-validation auto;
};
```

### 3.2 `/etc/bind/named.conf.local`
```conf
zone "polytech.local" {
    type master;
    file "/etc/bind/zones/db.polytech.local";
};

zone "10.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.10";
};
```

### 3.3 Zone directe `/etc/bind/zones/db.polytech.local`
```dns
$TTL 3600
@   IN SOA ns1.polytech.local. admin.polytech.local. (
        2026121501 ; serial
        3600       ; refresh
        900        ; retry
        604800     ; expire
        3600 )     ; negative cache TTL
@       IN NS  ns1.polytech.local.
ns1     IN A   192.168.10.1
www     IN A   192.168.10.1
srv-dhcp IN A  192.168.10.1
```

### 3.4 Zone inverse `/etc/bind/zones/db.192.168.10`
```dns
$TTL 3600
@   IN SOA ns1.polytech.local. admin.polytech.local. (
        2026121501
        3600
        900
        604800
        3600 )
@   IN NS  ns1.polytech.local.
1   IN PTR ns1.polytech.local.
1   IN PTR www.polytech.local.
```

Preuve : `captures/cmd_dns_config.txt`.

## 4. Validation et démarrage (exécuté)

Commandes :
```bash
sudo named-checkconf
sudo named-checkzone polytech.local /etc/bind/zones/db.polytech.local
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/zones/db.192.168.10
sudo systemctl restart bind9
```
Résultat observé :
- `named-checkconf` : OK (pas d’erreur).
- Zone directe : `loaded serial 2026121501` / `OK`.
- Zone inverse : `loaded serial 2026121501` / `OK`.
- `systemctl is-active bind9` : `active`.
- BIND écoute sur 53 (127.0.0.1, 192.168.10.1, 192.168.1.135, IPv6 locales/link-local).

Preuves : `captures/cmd_dns_checks.txt`, `captures/cmd_ubuntu_etat_reseau.txt`.

## 5. Tests de résolution (exécutés)

### 5.1 Depuis Ubuntu (local)
```bash
dig @127.0.0.1 ns1.polytech.local A +short
dig @127.0.0.1 www.polytech.local A +short
dig @127.0.0.1 -x 192.168.10.1 +short
```
Résultats observés :
- `ns1.polytech.local` → `192.168.10.1`
- `www.polytech.local` → `192.168.10.1`
- `-x 192.168.10.1` → `ns1.polytech.local.` et `www.polytech.local.`

### 5.2 Depuis Kali (client, vers serveur 192.168.10.1) — demandé
```bash
dig @192.168.10.1 ns1.polytech.local A +noall +answer +comments
dig @192.168.10.1 www.polytech.local A +short
dig @192.168.10.1 -x 192.168.10.1 +short
```
Résultats observés (réels) :
- Réponse DNS reçue depuis `192.168.10.1`, `status: NOERROR`, flags `qr aa rd ra` (réponse autoritative `aa`).
- `ns1.polytech.local.` → `192.168.10.1`
- `www.polytech.local.` → `192.168.10.1`
- PTR inverse `192.168.10.1` → `ns1.polytech.local.` et `www.polytech.local.`

Preuve : `captures/cmd_dns_tests_kali.txt`.

### Captures / preuves (intégrées)

**Preuve visuelle (session Ubuntu) — checks BIND + résolutions directe/inverse :**

![Preuve DNS BIND9](../captures/dns_02_preuve_resolution.png)

**Preuves commandes :** `captures/cmd_dns_config.txt`, `captures/cmd_dns_checks.txt`, `captures/cmd_dns_tests_kali.txt`, `captures/cmd_ubuntu_etat_reseau.txt`.

## 6. Problèmes / remarques

- `.local` est réservé à mDNS (avertissement `dig`) ; cela fonctionne en DNS local BIND pour le TP, mais en production il vaut mieux utiliser un domaine interne non `.local`.
- La zone inverse a été faite pour le sous-réseau isolé 192.168.10.0/24 (cohérent avec Kea/VNC du TP). L’IP bridged 192.168.1.135 n’a pas de zone inverse dédiée dans ce TP.
- Le nom de la zone/exemple suit le support (polytech.local) ; l’adressage a été adapté au réseau isolé réel du labo (192.168.10.0/24).

## 7. Conclusion

**TP DNS exécuté avec succès** (sur machines réelles) : installation BIND9, zone directe + inverse configurées, `named-checkconf`/`named-checkzone` OK, service actif, résolutions directe et inverse validées depuis Ubuntu et depuis Kali (`@192.168.10.1`).
