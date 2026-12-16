# Rapport TP — DHCP (Kea) : attribution automatique d’adresses

**Date d’exécution :** 2026-12-15 (vérifications du 2026-12-16)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Serveur DHCP :** Ubuntu `ubuntuu` — `192.168.10.1/24` (enp0s8, réseau isolé)  
**Client de test :** Kali — `vboxnet0` (même réseau isolé host-only)  

> **Authenticité :** toutes les commandes ont été exécutées réellement sur Ubuntu (SSH) et Kali. Les captures ci-dessous sont des captures terminal réelles (sorties observées). Aucun mot de passe/clé privée n’est inclus.

> **Sécurité réseau (respectée) :** Kea a été configuré/validé **uniquement** sur l’interface isolée `enp0s8` (192.168.10.0/24). Aucun service DHCP n’a été activé sur `enp0s3` (192.168.1.x, réseau de la box/LAN réel).

---

## 1. Objectif du TP

Installer/configurer **Kea DHCPv4** pour :
- distribuer automatiquement des adresses IP aux clients du réseau de labo ;
- configurer un pool, une passerelle, un DNS, un bail ;
- vérifier la configuration et le service ;
- tester l’attribution depuis Kali sur un **réseau VirtualBox isolé**.

## 2. Précaution réseau (obligatoire)

Avant tout test DHCP, le réseau doit être isolé pour éviter de perturber le LAN réel (192.168.1.x).

**Mesures appliquées (réelles) :**
- Réseau VirtualBox **host-only** `vboxnet0` utilisé (isolé du LAN box).
- DHCP VirtualBox intégré sur `vboxnet0` : **désactivé**.
- Ubuntu : `enp0s8` = `192.168.10.1/24` (interface de labo). `enp0s3` = `192.168.1.135/24` (admin/SSH, non utilisée pour DHCP).
- Kea écoute uniquement sur `enp0s8` (vérifié par config + `ss -lunp`).

**Réseau Ubuntu :**

![Réseau Ubuntu](../captures/vnc_02_reseau_ubuntu.png)

**Réseau Kali :**

![Réseau Kali](../captures/vnc_03_reseau_kali.png)

**Explication :** Kali possède `192.168.10.254/24` sur `vboxnet0` (même sous-réseau que le serveur DHCP Ubuntu `192.168.10.1`) pour tester l’attribution. La connexion Internet de Kali reste sur `wlan0` (192.168.1.220).

## 3. Étape 1 — Installation de Kea (Ubuntu)

**Commande exécutée :**
```bash
sudo apt update
sudo apt install -y kea-dhcp4-server
```

**État constaté :** `kea-dhcp4-server` installé (Kea 3.0.3) et service présent.

## 4. Étape 2 — Configuration Kea (`/etc/kea/kea-dhcp4.conf`)

**Preuve réelle de la configuration :**

![Configuration Kea DHCP](../captures/dhcp_01_conf_kea.png)

**Explication détaillée de chaque bloc :**

- `"interfaces-config": { "interfaces": [ "enp0s8" ] }`
  - Kea écoute **uniquement** sur `enp0s8` (interface du réseau isolé). C’est le point clé de sécurité.

- `"lease-database": { "type": "memfile", "persist": true, "name": "/var/lib/kea/kea-leases4.csv" }`
  - Stocke les baux DHCP dans un fichier CSV persistant (survit au redémarrage du service).

- `"valid-lifetime": 3600`, `"renew-timer": 900`, `"rebind-timer": 1800`
  - Durée du bail : 3600 s (1h). Renouvellement à 900 s (T1), rebind à 1800 s (T2).

- `"authoritative": true`
  - Le serveur est autoritaire sur ce réseau (répond fermement aux requêtes DHCP du subnet).

- `"subnet4"` / `"subnet": "192.168.10.0/24"`
  - Définit le réseau géré.

- `"pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ]`
  - Plage d’adresses distribuables aux clients.

- `"option-data"`
  - `routers` = `192.168.10.1` : passerelle fournie aux clients.
  - `domain-name-servers` = `1.1.1.1, 8.8.8.8` : DNS fournis aux clients.
  - `domain-name` = `lab.local` : nom de domaine local.

## 5. Étape 3 — Validation de la syntaxe et démarrage du service

**Commandes exécutées :**
```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server
sudo ss -lunp | grep :67
```

**Preuve réelle :**

![Statut et validation Kea](../captures/dhcp_02_statut_kea.png)

**Explication détaillée :**
- `kea-dhcp4 -t` : teste la syntaxe/validité de la configuration JSON. Les lignes `INFO` montrent que la config est chargée correctement (backends memfile, etc.). 
- `systemctl status kea-dhcp4-server` : service **active (running)** (Kea DHCPv4 3.0.3).
- `ss -lunp | grep :67` : montre `UNCONN ... 192.168.10.1:67 ... kea-dhcp4` → le serveur DHCP écoute **uniquement** sur l’IP du réseau isolé (`enp0s8`). Il n’écoute pas sur `192.168.1.135` (LAN box).

## 6. Étape 4 — Test d’attribution d’adresse depuis Kali (réseau isolé)

### 6.1 Test de découverte DHCP (broadcast)

**Commande exécutée (Kali, sur interface isolée vboxnet0 uniquement) :**
```bash
sudo nmap --script broadcast-dhcp-discover -e vboxnet0
```

**Preuve réelle :**

![Découverte DHCP depuis Kali](../captures/dhcp_03_decouverte_nmap_kali.png)

**Explication détaillée :**
- `-e vboxnet0` : force le test sur l’interface isolée (pas sur wlan0/LAN box).
- Nmap envoie une requête DHCP Discover et affiche les offres reçues.
- Résultat observé : **DHCPOFFER** du serveur `192.168.10.1`.
  - IP offerte : `192.168.10.100`
  - Masque : `255.255.255.0`
  - Routeur : `192.168.10.1`
  - DNS : `1.1.1.1, 8.8.8.8`
  - Domaine : `lab.local`
  - Bail : 1h (renouvellement 15m, rebind 30m)
- Cela confirme que Kea répond correctement sur le réseau isolé.

### 6.2 Attribution réelle d’un bail (client)

**Commande exécutée (Kali) :**
```bash
sudo dhcpcd -B -t 15 -4 vboxnet0
ip -br a show vboxnet0
ip route show dev vboxnet0
```

**Résultat observé (réel, preuve dans les logs/bail ci-dessous) :**
- Kali a reçu le bail `192.168.10.101/24` sur `vboxnet0` depuis `192.168.10.1`.
- Route/passerelle reçues pour le sous-réseau 192.168.10.0/24.
- L’interface `wlan0` (192.168.1.220) n’a pas été utilisée pour ce test.

> Note : `dhclient` n’était pas installé sur Kali ; `dhcpcd` a été utilisé (fonction équivalente pour obtenir un bail DHCP).

## 7. Étape 5 — Vérification côté serveur (bail + logs DORA)

**Preuve réelle (fichier de baux + logs Kea) :**

![Bail DHCP et logs Kea](../captures/dhcp_04_bail_logs_ubuntu.png)

**Explication détaillée :**

### Fichier de baux `/var/lib/kea/kea-leases4.csv`
- `address,hwaddr,client_id,valid_lifetime,expire,subnet_id,...`
- Bail observé : `192.168.10.101` attribué au client (MAC/client-id visibles), `valid_lifetime 3600`, `subnet_id 1`, état actif (`0`). 
- Cela prouve que le serveur a bien enregistré l’attribution.

### Logs Kea (cycle DORA)
On observe la séquence normale DHCP :
- `DHCPDISCOVER` reçu sur `enp0s8` (le client cherche un serveur DHCP)
- `DHCPOFFER` envoyé (Kea propose `192.168.10.101`)
- `DHCPREQUEST` reçu (le client demande cette adresse)
- `DHCPACK` envoyé + `DHCP4_LEASE_ALLOC ... lease 192.168.10.101 has been allocated for 3600 seconds` (bail confirmé)

Cette séquence confirme le fonctionnement complet DORA (Discover, Offer, Request, Ack).

## 8. Nettoyage après test (exécuté)

Après validation, le bail de test sur Kali a été libéré pour éviter une route par défaut parasite :
```bash
sudo dhcpcd -k vboxnet0
sudo ip addr del 192.168.10.101/24 dev vboxnet0
sudo ip route del default via 192.168.10.1 dev vboxnet0
```

## 9. Résultats observés

| Test | Attendu | Observé | Statut |
|---|---|---|---|
| Kea écoute interface isolée seulement | enp0s8 / 192.168.10.1:67 | 192.168.10.1:67 uniquement | Réussi |
| Syntaxe config Kea | valide | `kea-dhcp4 -t` OK | Réussi |
| Service Kea | actif | `active (running)` | Réussi |
| Découverte DHCP depuis Kali (vboxnet0) | offre reçue | DHCPOFFER 192.168.10.100 depuis 192.168.10.1 | Réussi |
| Attribution bail réelle | IP du pool | 192.168.10.101 attribuée (ACK/LEASE_ALLOC) | Réussi |
| Options DHCP | routeur/DNS/domaine | 192.168.10.1 / 1.1.1.1,8.8.8.8 / lab.local | Réussi |
| Pas de DHCP sur LAN 192.168.1.x | aucune écoute | aucune écoute Kea sur enp0s3 | Réussi |

## 10. Problèmes rencontrés / remarques

- **Risque LAN 192.168.1.x** : écarté en limitant Kea à `enp0s8` et en utilisant `vboxnet0` (host-only, DHCP VirtualBox désactivé).
- **Sous-réseau hôte à aligner** : `vboxnet0` côté hôte a été aligné sur `192.168.10.254/24` pour tester avec le subnet Kea (192.168.10.0/24).
- **`dhclient` absent sur Kali** : `dhcpcd` utilisé pour le test de bail réel.
- **Route par défaut DHCP** : la route reçue via vboxnet0 pouvait concurrencer la route wlan0 ; nettoyée après test.

## 11. Conclusion

Le TP DHCP Kea a été réalisé avec succès sur un **réseau isolé** : Kea configuré sur `enp0s8` uniquement, syntaxe validée, service actif, offre DHCP et bail réel (`192.168.10.101`) attribués à Kali sur `vboxnet0`, avec options correctes et logs DORA confirmés. Aucune action DHCP n’a été effectuée sur le réseau 192.168.1.x.
