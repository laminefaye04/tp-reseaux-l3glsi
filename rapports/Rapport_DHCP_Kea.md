# Rapport TP — DHCP (Kea) : attribution automatique d’adresses

**Date d’exécution :** 2026-12-15 (vérifications 2026-12-16)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Serveur DHCP :** Ubuntu `ubuntuu` (`vboxuser`) — `192.168.10.1/24` (enp0s8, réseau isolé)  
**Client de test :** Kali (`cypher221@192`) — interface `vboxnet0` (réseau isolé)

> **Authenticité :** chaque étape ci-dessous correspond à une commande exécutée réellement sur Kali ou Ubuntu. Chaque capture montre la sortie réelle. Aucun mot de passe ni clé privée n’est affiché.
>
> **Sécurité réseau (respectée) :** Kea est limité à l’interface isolée `enp0s8` (192.168.10.0/24). **Aucun service DHCP n’a été activé sur le LAN 192.168.1.x**.

---

## 1. Objectif

- Installer et configurer **Kea DHCPv4** sur Ubuntu.
- Définir un sous-réseau/pool d’adresses, passerelle, DNS, durée de bail.
- Vérifier la configuration et le statut du service.
- Tester l’attribution d’une adresse IP depuis Kali sur un **réseau VirtualBox isolé**.

---

## 2. Préalable réseau (isolation obligatoire)

### 2.1 Réseau Ubuntu (serveur)

**Commande :** `ip -br a`

![IP Ubuntu](../captures/vnc_02_ubuntu_ip_a.png)

**Explication :** `enp0s8` = `192.168.10.1/24` (réseau isolé du labo, utilisé par Kea). `enp0s3` = `192.168.1.135/24` (LAN/SSH admin) — **non utilisé pour DHCP**.

**Commande :** `ip route`

![Routes Ubuntu](../captures/vnc_03_ubuntu_ip_route.png)

**Explication :** les routes confirment la séparation des réseaux : `192.168.10.0/24` sur `enp0s8`, `192.168.1.0/24` sur `enp0s3`.

### 2.2 Réseau Kali (client)

**Commande :** `ip -br a`

![IP Kali](../captures/vnc_04_kali_ip_a.png)

**Explication :** Kali utilise `vboxnet0` (réseau host-only isolé) avec `192.168.10.254/24` pour tester le DHCP du labo. Le LAN réel reste sur `wlan0` (`192.168.1.220/24`).

---

## 3. Étape 1 — Installation de Kea (Ubuntu)

**Commande :**
```bash
sudo apt update
sudo apt install -y kea-dhcp4-server
```

**Vérification :** `dpkg -l kea-dhcp4-server | grep ^ii`

![Installation Kea](../captures/dhcp_01_install_kea.png)

**Explication :** le paquet `kea-dhcp4-server` est installé (`ii`), ce qui fournit le service DHCPv4.

---

## 4. Étape 2 — Configuration de Kea

**Commande :** `sudo cat /etc/kea/kea-dhcp4.conf`

![Configuration Kea](../captures/dhcp_02_conf_kea.png)

**Explication (bloc par bloc) :**
- `"interfaces-config": { "interfaces": ["enp0s8"] }` : Kea écoute uniquement sur le réseau isolé (sécurité).
- `lease-database` (memfile, `persist: true`) : baux enregistrés dans `/var/lib/kea/kea-leases4.csv`.
- `valid-lifetime` / `renew-timer` / `rebind-timer` : durée de bail 3600s (1h), renouvellement 900s, rebind 1800s.
- `subnet4` `192.168.10.0/24` : réseau servi.
- `pools` `192.168.10.100 - 192.168.10.200` : plage d’adresses distribuées.
- Options DHCP : `routers` = `192.168.10.1`, `domain-name-servers` = `1.1.1.1, 8.8.8.8`, `domain-name` = `lab.local`.

---

## 5. Étape 3 — Vérification de la configuration

**Commande :** `sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`

![Test config Kea](../captures/dhcp_03_kea_test.png)

**Explication :** `-t` teste la configuration. Les messages `INFO ... CONFIG_COMPLETE ... server has completed configuration` confirment que la configuration est valide.

---

## 6. Étape 4 — Démarrage et état du service

### 6.1 Statut du service

**Commande :** `sudo systemctl status kea-dhcp4-server --no-pager | head -15`

![Statut Kea](../captures/dhcp_04_kea_status.png)

**Explication :** le service `kea-dhcp4-server` est `active (running)`.

### 6.2 Vérification du port d’écoute (sécurité)

**Commande :** `sudo ss -lunp | grep ':67'`

![Port 67 Kea](../captures/dhcp_05_ss_port67.png)

**Explication :** Kea écoute sur `192.168.10.1:67` (interface isolée `enp0s8`) uniquement. Aucune écoute sur `192.168.1.135` → pas de risque DHCP sur le LAN box.

---

## 7. Étape 5 — Test d’attribution depuis Kali (réseau isolé)

### 7.1 Découverte DHCP (broadcast)

**Commande (Kali) :** `sudo nmap --script broadcast-dhcp-discover -e vboxnet0`

![Découverte DHCP nmap](../captures/dhcp_06_nmap_discover.png)

**Explication :** Nmap envoie un DHCP Discover sur `vboxnet0` uniquement (`-e vboxnet0`). Le serveur `192.168.10.1` répond avec une offre (`DHCPOFFER`) contenant l’IP proposée (`192.168.10.100`), masque, routeur, DNS, domaine et durée de bail. Cela confirme que Kea répond sur le bon réseau.

### 7.2 Demande de bail réelle (client Kali)

**Commande (Kali) :** `sudo dhcpcd -B -t 15 -4 vboxnet0` (puis vérification `ip -br a show vboxnet0`)

![Bail DHCP côté Kali](../captures/dhcp_07_dhcpcd_bail_kali.png)

**Explication :** `dhcpcd` obtient un bail réel du serveur `192.168.10.1` : IP `192.168.10.101/24` louée pour 3600s, route ajoutée. (Le test a été fait sur `vboxnet0` uniquement.)

> Note : `dhclient` n’était pas installé sur Kali ; `dhcpcd` a été utilisé (fonction équivalente).

---

## 8. Étape 6 — Vérification côté serveur (baux + logs)

### 8.1 Fichier de baux Kea

**Commande :** `sudo cat /var/lib/kea/kea-leases4.csv`

![Leases Kea](../captures/dhcp_08_leases_csv.png)

**Explication :** le bail `192.168.10.101` est enregistré (adresse, MAC/client-id, durée, subnet, état valide). Cela prouve l’attribution côté serveur.

### 8.2 Logs Kea (cycle DORA)

**Commande :** `sudo journalctl -u kea-dhcp4-server ... | grep -E 'DHCP4_LEASE_ALLOC|DHCPOFFER|DHCPACK|DHCPDISCOVER|DHCPREQUEST'`

![Logs DORA Kea](../captures/dhcp_09_logs_dora.png)

**Explication :** on observe le cycle DHCP complet :
- **DISCOVER** : le client demande une adresse.
- **OFFER** : Kea propose `192.168.10.101`.
- **REQUEST** : le client demande cette IP.
- **ACK / LEASE_ALLOC** : Kea confirme et alloue le bail (3600s).

---

## 9. Nettoyage après test (exécuté)

Pour éviter qu’une route par défaut DHCP parasite reste sur Kali :
```bash
sudo dhcpcd -k vboxnet0
sudo ip addr del 192.168.10.101/24 dev vboxnet0
sudo ip route del default via 192.168.10.1 dev vboxnet0
```

## 10. Résultats observés

| Test | Commande | Résultat observé | Statut |
|---|---|---|---|
| Installation Kea | `dpkg -l kea-dhcp4-server` | paquet installé | Réussi |
| Syntaxe config | `kea-dhcp4 -t ...` | configuration complète (OK) | Réussi |
| Service actif | `systemctl status kea-dhcp4-server` | active (running) | Réussi |
| Écoute interface isolée seulement | `ss -lunp \| grep :67` | `192.168.10.1:67` uniquement | Réussi |
| Découverte DHCP (Kali, vboxnet0) | `nmap --script broadcast-dhcp-discover -e vboxnet0` | DHCPOFFER depuis 192.168.10.1 | Réussi |
| Bail réel attribué | `dhcpcd -B -t 15 -4 vboxnet0` | 192.168.10.101/24 (3600s) | Réussi |
| Bail enregistré côté serveur | `cat /var/lib/kea/kea-leases4.csv` | 192.168.10.101 présent | Réussi |
| Logs DORA | `journalctl -u kea-dhcp4-server ...` | DISCOVER/OFFER/REQUEST/ACK/LEASE_ALLOC | Réussi |
| Aucune action sur LAN 192.168.1.x | config + ss | enp0s3 non utilisé par Kea | Réussi |

## 11. Problèmes / remarques

- **Risque LAN 192.168.1.x** évité : Kea bindé uniquement sur `enp0s8`.
- **`dhclient` absent sur Kali** : `dhcpcd` utilisé pour le test.
- **Route par défaut DHCP** ajoutée temporairement sur Kali pendant le test : supprimée après validation.
- Interface host-only `vboxnet0` alignée sur `192.168.10.254/24` pour être dans le même subnet que Kea.

## 12. Conclusion

Le TP DHCP Kea est validé sur réseau isolé : service Kea actif sur `enp0s8` uniquement, offre et bail réel (`192.168.10.101`) attribués à Kali, options correctes, baux/logs confirmés. Aucune interférence avec le réseau 192.168.1.x.
