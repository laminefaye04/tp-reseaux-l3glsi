# Rapport TP — DNS (BIND9) : zone directe et zone inverse

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Date :** 15/12/2026 (vérifications 16/12/2026)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Serveur DNS :** Ubuntu `ubuntuu` (`vboxuser`) — 192.168.10.1 (enp0s8)  
**Client de test :** Kali (`cypher221`) — 192.168.10.254 (vboxnet0)

Les fichiers BIND et zones consignés pour ce TP sont versionnés dans [`configs/dns-polytech/`](../configs/dns-polytech/). Ils ne contiennent aucun secret TSIG.

---

## 1. Objectif

L’objectif de ce TP était d’installer et configurer **BIND9** sur Ubuntu pour mettre en place :
- une **zone directe** (résolution nom -> IP)
- une **zone inverse** (résolution IP -> nom)

Puis de tester la résolution depuis la machine Kali.

---

## 2. Vérification du réseau

J’ai d’abord vérifié les adresses IP des deux machines sur le réseau isolé du labo.

### 2.1 Côté Ubuntu (serveur DNS)

```bash
ip -br a
```

![Adresses IP Ubuntu](../captures/vnc_02_ubuntu_ip_a.png)

Ubuntu a l’adresse `192.168.10.1/24` sur `enp0s8` (réseau isolé), c’est cette IP qui est utilisée pour le DNS du TP.

### 2.2 Côté Kali (client)

```bash
ip -br a
```

![Adresses IP Kali](../captures/vnc_04_kali_ip_a.png)

Kali a l’adresse `192.168.10.254/24` sur `vboxnet0`, donc il peut interroger le serveur DNS en `192.168.10.1`.

---

## 3. Installation de BIND9

Commandes utilisées sur Ubuntu :

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils
```

Vérification :

```bash
dpkg -l bind9 bind9-utils dnsutils | grep ^ii
```

![Installation BIND9](../captures/dns_01_install_bind.png)

Les paquets BIND9 et les outils nécessaires sont bien installés.

---

## 4. Configuration de BIND9

### 4.1 Fichier `named.conf.options`

Commande :

```bash
sudo cat /etc/bind/named.conf.options
```

![named.conf.options](../captures/dns_02_named_options.png)

Dans ce fichier j’ai configuré :
- le répertoire de travail (`/var/cache/bind`)
- les adresses d’écoute (`127.0.0.1`, `192.168.10.1`, `192.168.1.135`)
- `allow-query { any; };` pour autoriser les requêtes
- la récursion limitée aux réseaux locaux
- des forwarders (`1.1.1.1`, `8.8.8.8`)

### 4.2 Fichier `named.conf.local`

Commande :

```bash
sudo cat /etc/bind/named.conf.local
```

![named.conf.local](../captures/dns_03_named_local.png)

J’ai déclaré les deux zones :
- `polytech.local` (zone directe)
- `10.168.192.in-addr.arpa` (zone inverse pour le réseau 192.168.10.0/24)

### 4.3 Zone directe

Commande :

```bash
sudo cat /etc/bind/zones/db.polytech.local
```

![Zone directe](../captures/dns_04_zone_directe.png)

Dans la zone directe :
- le serveur DNS est `ns1.polytech.local.`
- le serial est `2026121501`
- `ns1` pointe vers `192.168.10.1`
- `www` pointe vers `192.168.10.1`
- `srv-dhcp` pointe vers `192.168.10.1`

### 4.4 Zone inverse

Commande :

```bash
sudo cat /etc/bind/zones/db.192.168.10
```

![Zone inverse](../captures/dns_05_zone_inverse.png)

Dans la zone inverse, j’ai ajouté les enregistrements PTR pour que `192.168.10.1` renvoie vers les noms (`ns1` et `www`).

---

## 5. Vérification de la configuration

### 5.1 Vérification de la syntaxe

Commande :

```bash
sudo named-checkconf && echo OK
```

![named-checkconf](../captures/dns_06_named_checkconf.png)

La commande ne renvoie pas d’erreur (`OK`), donc la syntaxe est bonne.

### 5.2 Vérification de la zone directe

Commande :

```bash
sudo named-checkzone polytech.local /etc/bind/zones/db.polytech.local
```

![checkzone directe](../captures/dns_07_checkzone_directe.png)

La zone directe est bien chargée (serial 2026121501) et validée.

### 5.3 Vérification de la zone inverse

Commande :

```bash
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/zones/db.192.168.10
```

![checkzone inverse](../captures/dns_08_checkzone_inverse.png)

La zone inverse est aussi valide.

### 5.4 Statut du service BIND9

Commandes :

```bash
sudo systemctl restart bind9
sudo systemctl is-active bind9
sudo ss -tulnp | grep ':53'
```

![Statut bind9](../captures/dns_09_bind_status_ss.png)

Le service est actif et BIND écoute bien sur le port 53.

---

## 6. Tests depuis Kali

### 6.1 Résolution directe de `ns1.polytech.local`

Commande :

```bash
dig @192.168.10.1 ns1.polytech.local A +noall +answer +comments
```

![dig ns1](../captures/dns_10_dig_ns1.png)

La sortie texte conservée indique `NOERROR` et l’adresse `192.168.10.1`. L’ancienne capture montrait des timeouts ; je l’ai remplacée par un rendu de cette sortie archivée. Ce rendu n’est pas une nouvelle exécution : le réseau `192.168.10.0/24` du TP n’est pas disponible dans l’environnement actuel. Il faut refaire ce test depuis Kali pendant la préparation de la démonstration.

### 6.2 Résolution directe de `www.polytech.local`

Commande :

```bash
dig @192.168.10.1 www.polytech.local A +short
```

![dig www](../captures/dns_11_dig_www.png)

La sortie texte conservée contient `www.polytech.local` associé à `192.168.10.1` ; la capture a été refaite à partir de cette sortie. Refaire la requête depuis Kali avant de la présenter comme résultat du jour.

### 6.3 Résolution inverse de `192.168.10.1`

Commande :

```bash
dig @192.168.10.1 -x 192.168.10.1 +noall +answer +comments
```

![dig reverse](../captures/dns_12_dig_reverse.png)

La sortie texte conservée contient les deux réponses PTR (`www` et `ns1`). La capture a été refaite à partir de cette sortie ; refaire le test inverse depuis Kali avant la démonstration.

---

## 7. Résultats

| Test | Résultat |
|---|---|
| Installation BIND9 | OK |
| Syntaxe `named-checkconf` | OK |
| Zone directe valide | OK |
| Zone inverse valide | OK |
| Service `bind9` actif | OK |
| Résolution directe `ns1` | `NOERROR` dans la sortie texte archivée ; à rejouer en démonstration |
| Résolution directe `www` | `192.168.10.1` dans la sortie texte archivée ; à rejouer en démonstration |
| Résolution inverse `192.168.10.1` | Deux PTR dans la sortie texte archivée ; à rejouer en démonstration |

## 8. Remarques

- Le suffixe `.local` est réservé à mDNS et peut causer des avertissements. Les captures DNS sont des rendus des sorties textuelles conservées, pas des tests réexécutés ici.
- La zone inverse est faite pour le réseau du labo `192.168.10.0/24`.

## 9. Conclusion

Les fichiers de zone ont été validés côté serveur et les sorties textuelles archivées montrent des réponses DNS réussies. Les captures ont été réalignées sur ces sorties ; il reste à rejouer les trois requêtes depuis Kali sur le réseau du TP avant de les annoncer comme démontrées.
