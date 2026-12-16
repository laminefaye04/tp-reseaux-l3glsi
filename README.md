# TP Services Réseaux Avancés — L3 GLSI

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B

Ce dépôt regroupe les rapports des TPs réseaux (avec captures/preuves) réalisés sur Kali (client) et Ubuntu VirtualBox (serveur).

## Sommaire (ordre demandé)
1. [SSH](#1-ssh)
2. [RDP](#2-rdp)
3. [VNC/noVNC](#3-vncnovnc)
4. [DHCP](#4-dhcp)
5. [DNS](#5-dns)

---

## 1. SSH
**Rapport :** [`rapports/Rapport_SSH.md`](rapports/Rapport_SSH.md)

- **Objectif :** installer/configurer OpenSSH, se connecter à distance, utiliser une clé SSH et créer un tunnel SSH.
- **Environnement :** serveur Debian GNU/Linux 13 (`bassirou@192.168.1.206`) et client macOS (`air@192.168.1.33`).
- **Travail réalisé :**
  - Installation/vérification d’OpenSSH (`apt`, service `ssh` actif, port 22 en écoute).
  - Connexion SSH distante avec validation de l’empreinte du serveur.
  - Génération d’une paire de clés RSA (`ssh-keygen`) et vérification des fichiers `id_rsa` / `id_rsa.pub`.
  - Connexion SSH testée dans les deux sens.
  - Mise en place d’un tunnel SSH (`ssh -L 1024:127.0.0.1:80 ...`) et test via Apache/MariaDB (`nc`, `curl` HTTP 200).
- **Résultat :** service SSH opérationnel, accès distant validé, tunnel SSH fonctionnel.

## 2. RDP
**Rapport :** [`rapports/Rapport_RDP.md`](rapports/Rapport_RDP.md)

- **Objectif :** tester un accès distant graphique via RDP.
- **Environnement :** Ubuntu (`192.168.1.135`) comme serveur `xrdp` et Kali (`192.168.1.220`) comme client `xfreerdp`.
- **Contrainte :** pas de machine Windows disponible, donc alternative Linux réalisée (au lieu du serveur RDP Windows du sujet).
- **Travail réalisé :**
  - Installation de `xrdp`/`xorgxrdp` sur Ubuntu et configuration de session XFCE.
  - Service `xrdp` activé et port **3389** en écoute.
  - Vérification depuis Kali : port 3389 accessible + connexion RDP lancée avec `xfreerdp`.
  - Correction d’un écran noir au premier essai (ajustement du démarrage de session xRDP/XFCE), puis session graphique fonctionnelle.
- **Résultat :** connexion RDP Ubuntu ↔ Kali validée (preuve par capture de session réelle).

## 3. VNC/noVNC
**Rapport :** [`rapports/Rapport_VNC_noVNC.md`](rapports/Rapport_VNC_noVNC.md)

- **Objectif :** mettre en place un accès distant graphique VNC/noVNC sécurisé par tunnel SSH.
- **Environnement :** Ubuntu serveur (`vboxuser@192.168.1.135`) et Kali client.
- **Travail réalisé :**
  - Installation de TigerVNC + XFCE + noVNC/websockify sur Ubuntu.
  - Configuration VNC (mot de passe VNC, `xstartup`, lancement `vncserver :2` en localhost uniquement, port 5902).
  - Lancement de websockify/noVNC (port 6080 vers 5902).
  - Tunnel SSH depuis Kali (`-L 5902:localhost:5902 -L 6080:localhost:6080`).
  - Tests : ports en écoute OK, page `vnc.html` accessible (`HTTP 200`) via tunnel.
  - Correction d’un écran noir initial (xstartup X11/XFCE), puis session graphique affichée.
- **Résultat :** accès VNC/noVNC opérationnel et sécurisé via SSH (preuve de session connectée).

## 4. DHCP
**Rapport :** [`rapports/Rapport_DHCP_Kea.md`](rapports/Rapport_DHCP_Kea.md)

- **Objectif :** configurer Kea DHCPv4 pour attribuer automatiquement des adresses IP sur un réseau isolé.
- **Environnement :** Ubuntu serveur DHCP `192.168.10.1/24` (interface `enp0s8`, réseau isolé `vboxnet0`) ; Kali client sur `vboxnet0`. Aucun DHCP activé sur le LAN `192.168.1.x`.
- **Travail réalisé :**
  - Vérification de l’isolation réseau (réseau VirtualBox host-only, interface labo séparée).
  - Installation/vérification Kea et configuration (`kea-dhcp4.conf`) : interface `enp0s8`, subnet `192.168.10.0/24`, pool `192.168.10.100-200`, options (routeur/DNS/domaine), bail.
  - Validation : test de syntaxe Kea OK, service actif, écoute uniquement sur `192.168.10.1:67`.
  - Tests client Kali (sur `vboxnet0`) : découverte DHCP (offre reçue) puis bail réel obtenu `192.168.10.101`.
  - Vérification côté serveur : bail présent dans `kea-leases4.csv` et logs DORA (`DISCOVER/OFFER/REQUEST/ACK/LEASE_ALLOC`).
  - Nettoyage du bail/route de test côté Kali après validation.
- **Résultat :** DHCP Kea fonctionnel sur réseau isolé, attribution IP confirmée.

## 5. DNS
**Rapport :** [`rapports/Rapport_DNS_BIND9.md`](rapports/Rapport_DNS_BIND9.md)

- **Objectif :** installer/configurer BIND9 avec une zone directe et une zone inverse, puis tester la résolution.
- **Environnement :** Ubuntu DNS `192.168.10.1` (réseau isolé) ; Kali client `192.168.10.254`.
- **Travail réalisé :**
  - Installation de BIND9 (`bind9`, `bind9-utils`, `dnsutils`).
  - Configuration des fichiers BIND (`named.conf.options`, `named.conf.local`).
  - Création des zones :
    - directe : `polytech.local` (`ns1`, `www`, `srv-dhcp` → `192.168.10.1`)
    - inverse : `10.168.192.in-addr.arpa` (PTR vers `ns1.polytech.local`, `www.polytech.local`)
  - Vérifications : `named-checkconf` OK, `named-checkzone` OK (directe/inverse), service `bind9` actif.
  - Tests depuis Kali avec `dig @192.168.10.1` :
    - résolution directe `ns1` et `www` → `192.168.10.1` (NOERROR)
    - résolution inverse `-x 192.168.10.1` → PTR corrects.
- **Résultat :** résolution DNS directe et inverse validée.

---

## Contenu du dépôt
- `rapports/` : rapports détaillés (Markdown)
- `captures/` : captures d’écran/preuves des commandes et résultats
