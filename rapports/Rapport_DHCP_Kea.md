# Rapport TP — DHCP (Kea) : attribution automatique d’adresses IP

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Date :** 15/12/2026 (vérifications 16/12/2026)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Serveur DHCP :** Ubuntu `ubuntuu` (`vboxuser`) — 192.168.10.1/24 (enp0s8)  
**Client de test :** Kali (`cypher221`) — interface `vboxnet0` (réseau isolé)

La configuration Kea consignée pour ce TP est versionnée dans [`configs/dhcp-kea/kea-dhcp4.json`](../configs/dhcp-kea/kea-dhcp4.json). Elle n’inclut aucun identifiant secret.

---

## 1. Objectif

Dans ce TP, j’ai installé et configuré **Kea DHCPv4** sur Ubuntu pour distribuer automatiquement des adresses IP aux clients du réseau de labo.  
J’ai aussi fait le test depuis Kali sur un **réseau VirtualBox isolé** pour éviter tout problème sur le réseau 192.168.1.x.

---

## 2. Préparation du réseau (important)

Avant d’activer/tester le DHCP, j’ai vérifié que le test se faisait bien sur un réseau isolé.

### 2.1 Côté Ubuntu

```bash
ip -br a
```

![Adresses IP Ubuntu](../captures/vnc_02_ubuntu_ip_a.png)

- `enp0s8` : 192.168.10.1/24 (réseau isolé, utilisé pour Kea)
- `enp0s3` : 192.168.1.135/24 (réseau de la box/SSH, **non utilisé pour DHCP**)

```bash
ip route
```

![Routes Ubuntu](../captures/vnc_03_ubuntu_ip_route.png)

Les routes montrent bien la séparation entre le réseau 192.168.10.0/24 et le réseau 192.168.1.0/24.

### 2.2 Côté Kali

```bash
ip -br a
```

![Adresses IP Kali](../captures/vnc_04_kali_ip_a.png)

Kali utilise `vboxnet0` sur le réseau isolé (`192.168.10.254/24`) pour les tests DHCP. Le Wi-Fi (`192.168.1.220`) reste séparé.

---

## 3. Installation de Kea

Commandes sur Ubuntu :

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server
```

Vérification :

```bash
dpkg -l kea-dhcp4-server | grep ^ii
```

![Installation Kea](../captures/dhcp_01_install_kea.png)

Le paquet `kea-dhcp4-server` est bien installé.

---

## 4. Configuration de Kea

Commande :

```bash
sudo cat /etc/kea/kea-dhcp4.conf
```

![Configuration Kea](../captures/dhcp_02_conf_kea.png)

Les points importants de la configuration :

- Kea écoute seulement sur `enp0s8` (réseau isolé).
- Le subnet configuré est `192.168.10.0/24`.
- Le pool d’adresses est `192.168.10.100 - 192.168.10.200`.
- La passerelle (router) envoyée aux clients est `192.168.10.1`.
- Les DNS envoyés sont `1.1.1.1` et `8.8.8.8`.
- Le bail est configuré à 3600 secondes (1h).
- Les baux sont enregistrés dans `/var/lib/kea/kea-leases4.csv`.

---

## 5. Vérification de la configuration

Commande :

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

![Test syntaxe Kea](../captures/dhcp_03_kea_test.png)

Le test de configuration passe correctement (`CONFIG_COMPLETE`), donc le fichier de configuration est valide.

---

## 6. Démarrage et vérification du service

### 6.1 Statut du service

Commande :

```bash
sudo systemctl status kea-dhcp4-server --no-pager | head -15
```

![Statut Kea](../captures/dhcp_04_kea_status.png)

Le service Kea est actif (`active (running)`).

### 6.2 Vérification du port 67 (écoute DHCP)

Commande :

```bash
sudo ss -lunp | grep ':67'
```

![Port 67 Kea](../captures/dhcp_05_ss_port67.png)

On voit que Kea écoute sur `192.168.10.1:67` seulement.  
Ça confirme qu’il n’écoute pas sur l’interface du réseau 192.168.1.x.

---

## 7. Test DHCP depuis Kali

### 7.1 Test de découverte (DHCP Discover / Offer)

Commande (sur Kali, interface isolée uniquement) :

```bash
sudo nmap --script broadcast-dhcp-discover -e vboxnet0
```

![Découverte DHCP depuis Kali](../captures/dhcp_06_nmap_discover.png)

Le serveur DHCP `192.168.10.1` répond bien. On voit une offre avec :
- IP proposée dans cette réponse Nmap : `192.168.10.102` (ne pas confondre avec le bail réel `.101` obtenu ensuite par `dhcpcd`)
- passerelle : `192.168.10.1`
- DNS : `1.1.1.1`, `8.8.8.8`
- domaine : `lab.local`
- durée de bail : 1h

### 7.2 Attribution réelle d’un bail

Commande utilisée sur Kali (car `dhclient` n’était pas installé) :

```bash
sudo dhcpcd -B -t 15 -4 vboxnet0
ip -br a show vboxnet0
```

![Bail DHCP obtenu par Kali](../captures/dhcp_07_dhcpcd_bail_kali.png)

Kali obtient bien un bail depuis `192.168.10.1` avec l’adresse `192.168.10.101/24`.

---

## 8. Vérification côté serveur Ubuntu

### 8.1 Fichier des baux

Commande :

```bash
sudo cat /var/lib/kea/kea-leases4.csv
```

![Fichier des baux Kea](../captures/dhcp_08_leases_csv.png)

On retrouve bien le bail `192.168.10.101` dans le fichier des baux Kea.

### 8.2 Logs Kea (DORA)

Commande :

```bash
sudo journalctl -u kea-dhcp4-server --no-pager | grep -E 'DHCP4_LEASE_ALLOC|DHCPOFFER|DHCPACK|DHCPDISCOVER|DHCPREQUEST' | tail -15
```

![Logs DORA Kea](../captures/dhcp_09_logs_dora.png)

Dans les logs on voit bien le cycle DHCP :
- `DHCPDISCOVER`
- `DHCPOFFER`
- `DHCPREQUEST`
- `DHCPACK` / `DHCP4_LEASE_ALLOC`

Ça confirme que le serveur a bien attribué l’adresse.

---

## 9. Nettoyage après le test

Après le test, j’ai libéré le bail sur Kali pour éviter de laisser une route par défaut inutile sur `vboxnet0` :

```bash
sudo dhcpcd -k vboxnet0
sudo ip addr del 192.168.10.101/24 dev vboxnet0
sudo ip route del default via 192.168.10.1 dev vboxnet0
```

---

## 10. Résultats

| Test | Résultat |
|---|---|
| Kea installé | OK |
| Configuration Kea valide | OK |
| Service Kea actif | OK |
| Kea écoute seulement sur 192.168.10.1 (enp0s8) | OK |
| Découverte DHCP depuis Kali (vboxnet0) | OK |
| Bail réel obtenu (192.168.10.101) | OK |
| Bail visible dans le fichier des baux | OK |
| Logs DORA visibles | OK |
| Aucun DHCP lancé sur le réseau 192.168.1.x | OK |

## 11. Problèmes rencontrés

- `dhclient` n’était pas installé sur Kali, donc j’ai utilisé `dhcpcd` pour faire le test de bail.
- Il fallait faire attention à ne pas toucher au réseau 192.168.1.x, donc j’ai limité Kea à `enp0s8` et fait les tests sur `vboxnet0`.

## 12. Conclusion

Le service Kea DHCP fonctionne correctement sur le réseau isolé. Le serveur attribue bien une adresse IP au client Kali, les options DHCP sont correctes, et les logs confirment le déroulement normal du bail.
