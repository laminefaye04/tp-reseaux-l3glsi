# Compte rendu — Serveur DNS avec BIND9

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Date :** …  
**État :** procédure du support adaptée ; résultats et captures à relever pendant l'exécution.

## 1. Objectif et zone de laboratoire

Installer BIND9, déclarer une zone directe et une zone inverse, valider les fichiers, puis interroger le serveur depuis Ubuntu et Kali.

| Élément | Valeur de laboratoire |
|---|---|
| Zone directe | `polytech.local` |
| DNS primaire | `ns1.polytech.local` — `192.168.10.1` |
| Client Kali | même réseau isolé que le serveur |
| Zone inverse | `10.168.192.in-addr.arpa` |

Les enregistrements ci-dessous supposent un réseau de laboratoire isolé avec Ubuntu à `192.168.10.1`. Adapter cette adresse si la topologie réellement montée diffère.

## 2. Installation et vérification du service

Sur Ubuntu :

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils
sudo systemctl enable --now bind9
sudo systemctl status bind9 --no-pager
sudo ss -lntup | grep ':53'
```

**Résultat attendu :** BIND9 est actif et écoute sur le port 53.  
**Sortie observée / capture :** à compléter.

## 3. Déclaration des zones

Ajouter à `/etc/bind/named.conf.local` :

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

Créer le dossier et le fichier de zone directe :

```bash
sudo mkdir -p /etc/bind/zones
sudo nano /etc/bind/zones/db.polytech.local
```

Contenu :

```dns
$TTL 3600
@ IN SOA ns1.polytech.local. admin.polytech.local. (
    2026121401 ; serial AAAAMMJJnn, incrémenter à chaque modification
    3600       ; refresh
    900        ; retry
    604800     ; expire
    3600       ; negative cache TTL
)
@    IN NS  ns1.polytech.local.
ns1  IN A   192.168.10.1
www  IN A   192.168.10.1
```

Créer le fichier inverse :

```bash
sudo nano /etc/bind/zones/db.192.168.10
```

Contenu :

```dns
$TTL 3600
@ IN SOA ns1.polytech.local. admin.polytech.local. (
    2026121401
    3600
    900
    604800
    3600
)
@  IN NS  ns1.polytech.local.
1  IN PTR ns1.polytech.local.
```

Dans les noms pleinement qualifiés, le point final est nécessaire. Incrémenter le numéro de série lors de chaque modification de zone.

## 4. Validation et rechargement

```bash
sudo named-checkconf
sudo named-checkzone polytech.local /etc/bind/zones/db.polytech.local
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/zones/db.192.168.10
sudo systemctl restart bind9
sudo systemctl status bind9 --no-pager
```

**Résultat attendu :** `named-checkconf` ne renvoie pas d'erreur et les deux zones sont marquées ` loaded serial ...` avec `OK`.

**Sortie observée / capture :** à compléter.

## 5. Tests de résolution

Depuis Ubuntu :

```bash
dig @127.0.0.1 ns1.polytech.local A
dig @127.0.0.1 www.polytech.local A
dig @127.0.0.1 -x 192.168.10.1
```

Depuis Kali sur le réseau de laboratoire :

```bash
dig @192.168.10.1 www.polytech.local A
dig @192.168.10.1 -x 192.168.10.1
```

**Résultat attendu :** `www.polytech.local` renvoie `192.168.10.1` ; la requête inverse renvoie `ns1.polytech.local`.  
**Sorties observées / capture :** à compléter.

## 6. Bilan

BIND9 répond de façon autoritaire pour la zone locale directe et la zone inverse. Les enregistrements A associent un nom à une IPv4 ; PTR effectue la résolution inverse ; NS désigne le serveur faisant autorité ; SOA porte les paramètres administratifs de la zone.

**Conclusion après réalisation :** à compléter avec les tests réellement effectués.