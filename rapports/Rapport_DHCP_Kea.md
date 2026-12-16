# Rapport TP — DHCP (Kea)

**Date d’exécution :** 2026-12-15  
**Serveur DHCP :** Ubuntu `ubuntuu` (`enp0s8` = `192.168.10.1/24`, réseau isolé)  
**Client de test :** Kali (interface hôte `vboxnet0` sur le même réseau isolé host-only)  
**Accès réel :** commandes exécutées sur Kali et sur Ubuntu via SSH (BatchMode) avec sudo autorisé par l’utilisateur.

> Aucun mot de passe/clé privée n’est inclus.

## 1. Précaution réseau (respectée)

- **Aucun serveur DHCP n’a été démarré sur le LAN box / réseau 192.168.1.x.**
- L’interface bridged Ubuntu `enp0s3` (`192.168.1.135/24`, réseau 192.168.1.x) n’a pas été utilisée pour Kea.
- Le service Kea écoute uniquement sur `enp0s8` / `192.168.10.1` (réseau isolé).
- Le réseau VirtualBox utilisé est `vboxnet0` (host-only, isolé du LAN). DHCP intégré VirtualBox sur ce réseau : **désactivé**.
- Confirmation utilisateur demandée avant tests DHCP : l’utilisateur a donné l’instruction de continuer dans ce contexte de TP (réseau isolé en place).

Preuves : `captures/cmd_ubuntu_etat_reseau.txt`, `captures/cmd_kali_etat_reseau.txt`, `captures/cmd_dhcp_kea.txt`.

## 2. État constaté / configuration Kea (réelle)

Le paquet `kea-dhcp4-server` était déjà installé et le service actif. La configuration réelle a été vérifiée (lecture seule) :

**Fichier : `/etc/kea/kea-dhcp4.conf`**
```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "enp0s8" ] },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "lab.local" }
        ]
      }
    ]
  }
}
```

Points vérifiés :
- Interface d’écoute : `enp0s8` uniquement (pas `enp0s3`).
- Sous-réseau isolé : `192.168.10.0/24`.
- Pool : `192.168.10.100 - 192.168.10.200`.
- Options : routeur `192.168.10.1`, DNS `1.1.1.1, 8.8.8.8`, domaine `lab.local`.

## 3. Validation / service (exécuté)

Commandes exécutées (Ubuntu) :
```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl status kea-dhcp4-server --no-pager
sudo ss -lunp | grep ':67'
```

Résultats observés :
- Test de syntaxe Kea (`kea-dhcp4 -t`) : **réussi** (backend memfile chargé, config parsée). (Note : l’exécution en root échouait sur la lecture du fichier à cause des permissions `root:_kea 640`, ce qui est normal ; le test avec l’utilisateur `_kea` passe.)
- Service `kea-dhcp4-server` : **active (running)** (Kea DHCPv4 3.0.3).
- Écoute UDP 67 : `192.168.10.1:67` uniquement (processus `kea-dhcp4`). Aucune écoute DHCP sur 192.168.1.135.

Preuve : `captures/cmd_dhcp_kea.txt`.

## 4. Test d’attribution DHCP depuis Kali (exécuté, réseau isolé)

### 4.1 Préparation côté Kali (isolé)
- `vboxnet0` (host-only) utilisé. IP hôte alignée temporairement : `192.168.10.254/24` ajoutée sur `vboxnet0` (pour être dans le même L2/L3 que Ubuntu 192.168.10.1). Pas de modification de `wlan0`.
- Test de connectivité préalable : ping `192.168.10.1` OK.

### 4.2 Test par découverte DHCP (nmap) — exécuté
Commande (Kali) :
```bash
sudo nmap --script broadcast-dhcp-discover -e vboxnet0
```
Résultat observé (réel) :
- DHCPOFFER reçu depuis le serveur `192.168.10.1` sur `vboxnet0`
- IP offerte : `192.168.10.100`
- Masque : `255.255.255.0`
- Routeur : `192.168.10.1`
- DNS : `1.1.1.1, 8.8.8.8`
- Domaine : `lab.local`
- Bail : 1h (renew 15m, rebind 30m)

Preuve : `captures/cmd_vnc_dhcp_tests_kali.txt`.

### 4.3 Test d’attribution réelle (dhcpcd sur vboxnet0) — exécuté
Commande (Kali) :
```bash
sudo dhcpcd -B -t 15 -4 vboxnet0
ip -br a show vboxnet0
ip route show dev vboxnet0
```
Résultat observé (réel) :
- `vboxnet0` a reçu le bail `192.168.10.101/24` depuis `192.168.10.1`
- Route ajoutée : `192.168.10.0/24` et route par défaut via `192.168.10.1` (métrique 1005, interface vboxnet0)
- Les adresses statiques locales du labo (`192.168.56.1/24`, `192.168.10.254/24`) sont restées présentes ; la route par défaut principale Kali vers Internet est restée via `wlan0` (métrique 600).

### 4.4 Côté serveur (logs/bail) — observé
Logs Kea (extraits réels) :
- `DHCPDISCOVER` reçu sur `enp0s8`
- `DHCPOFFER` (lease 192.168.10.101) envoyé depuis `192.168.10.1:67`
- `DHCPREQUEST` reçu sur `enp0s8`
- `DHCP4_LEASE_ALLOC` : lease `192.168.10.101` allouée 3600s
- `DHCPACK` envoyé

Fichier de baux `/var/lib/kea/kea-leases4.csv` (extrait réel) :
- `192.168.10.101,0a:00:27:00:00:00,...,3600,...,subnet_id 1,...,hostname 192`

Preuves : `captures/cmd_dhcp_logs.txt`, `captures/cmd_dhcp_kea.txt`.

### Captures / preuves (intégrées)

**Preuve visuelle (session Ubuntu) — Kea actif, écoute enp0s8 uniquement, bail/logs :**

![Preuve DHCP Kea](../captures/dhcp_02_preuve_bail.png)

**Preuves commandes (détail complet) :** `captures/cmd_vnc_dhcp_tests_kali.txt` (contient `nmap --script broadcast-dhcp-discover -e vboxnet0` avec DHCPOFFER 192.168.10.100 + attribution 192.168.10.101), `captures/cmd_dhcp_kea.txt`, `captures/cmd_dhcp_logs.txt`.

## 5. Nettoyage après test (exécuté)

Après le test, le bail DHCP sur `vboxnet0` a été libéré/supprimé côté Kali pour éviter d’altérer le routage :
```bash
sudo dhcpcd -k vboxnet0
sudo ip addr del 192.168.10.101/24 dev vboxnet0
sudo ip route del default via 192.168.10.1 dev vboxnet0
```
Résultat : `vboxnet0` revenu à `192.168.56.1/24` + `192.168.10.254/24` (sans bail DHCP actif).

## 6. Problèmes / remarques

- Kea était déjà installé/configuré sur la VM (état préexistant) ; j’ai vérifié la config et réalisé les tests sans exposer le LAN 192.168.1.x.
- Pour tester depuis Kali (hôte) sur host-only, il a fallu aligner l’IP hôte sur le sous-réseau 192.168.10.0/24 (`192.168.10.254/24` ajouté temporairement). La VM utilisait déjà 192.168.10.1/24.
- `dhclient` n’était pas installé sur Kali ; `dhcpcd` a été utilisé pour le test de bail réel (équivalent fonctionnel pour la preuve d’attribution).
- La route par défaut reçue par DHCP sur vboxnet0 peut entrer en concurrence ; elle a été nettoyée après test.

## 7. Conclusion

**TP DHCP Kea validé sur réseau isolé** : Kea actif uniquement sur `enp0s8` (192.168.10.1), syntaxe OK, offre DHCP observée (nmap) et bail réellement attribué à Kali (`192.168.10.101`) avec options (routeur/DNS/domaine), confirmé par logs Kea et fichier de baux. Aucune action DHCP sur le réseau 192.168.1.x.
