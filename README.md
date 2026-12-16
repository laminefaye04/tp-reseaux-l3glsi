# TP Services Réseaux Avancés — L3 GLSI

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B

Ce document regroupe tous les rapports des TPs (fusionnés en un seul fichier) dans l'ordre : SSH, RDP, VNC/noVNC, DHCP, DNS.

**Contexte du labo :** Kali Linux (machine cliente) et Ubuntu sous VirtualBox (machine serveur, utilisateur `vboxuser`), administration à distance via SSH.  
Réseau principal : `192.168.1.0/24` (accès/admin). Réseau isolé VirtualBox (`192.168.10.0/24`) utilisé pour les tests DHCP/DNS sans impacter le LAN.

## Sommaire
- [1. SSH](#1-ssh)
- [2. RDP](#2-rdp)
- [3. VNC/noVNC](#3-vncnovnc)
- [4. DHCP](#4-dhcp)
- [5. DNS](#5-dns)
- [Conclusion générale](#conclusion-générale)

---


## 1. SSH

**Matière :** Administration Systèmes & Réseaux — Service OpenSSH  
**Environnement :** Serveur Debian GNU/Linux 13 (trixie) + poste client macOS  

---

### 1. Objectif

Le but de ce TP était de mettre en place le service SSH pour administrer une machine à distance de façon sécurisée.  
J’ai fait l’installation du serveur OpenSSH sur Debian, puis les tests de connexion depuis un poste client, la génération d’une paire de clés, et enfin un tunnel SSH (redirection de port) vers un service web.

### 2. Environnement utilisé

| Élément | Valeur |
|---|---|
| Serveur SSH | Debian GNU/Linux 13 (trixie), hôte `10`, utilisateur `bassirou`, IP `192.168.1.206` |
| Noyau | Linux 6.12.117+deb13-amd64 |
| Client distant | macOS (`air@192`), IP `192.168.1.33`, utilisateur `air` |
| Paquets utilisés | `openssh-server`, `apache2`, `mariadb-server` |
| Port SSH | 22/TCP |

### 3. Installation et vérification du serveur SSH

#### 3.1 Installation du paquet SSH

Commande :

```bash
sudo apt install ssh
```

![Installation du paquet ssh](captures/ssh_01_install.png)

**Observation :** l’installation se passe bien, avec les dépendances nécessaires (`openssh-server`, `openssh-sftp-server`, `runit-helper`).

#### 3.2 Vérification d’OpenSSH server

Commande :

```bash
sudo apt install openssh-server
```

![Vérification openssh-server](captures/ssh_02_version.png)

**Observation :** `openssh-server` est déjà installé et à jour.

#### 3.3 Activation du service au démarrage

Commande :

```bash
sudo systemctl enable ssh
```

![Activation du service ssh](captures/ssh_03_enable.png)

**Observation :** le service SSH est bien activé pour démarrer automatiquement.

#### 3.4 Vérification de la version / dépôt

Commande :

```bash
apt policy openssh-server
```

![Version openssh-server](captures/ssh_04_policy.png)

**Observation :** la version installée correspond bien à la version disponible dans les dépôts Debian.

#### 3.5 Vérification du statut du service

Commande :

```bash
sudo systemctl status ssh
```

![Statut du service ssh](captures/ssh_05_status.png)

**Observation :** le service est `active (running)` et écoute sur le port 22.

#### 3.6 Vérification du port d’écoute

Commande :

```bash
netstat -anp | grep -w 22
```

![Port 22 en écoute](captures/ssh_06_port.png)

**Observation :** le port 22 est bien en écoute en IPv4 et IPv6.

### 4. Connexion à distance

#### 4.1 Première connexion depuis le client

Depuis le poste macOS, j’ai d’abord tenté une mauvaise IP (`192.168.1.126`), puis je me suis connecté à la bonne adresse (`192.168.1.206`).

Commande :

```bash
ssh bassirou@192.168.1.206
```

![Connexion SSH depuis le client](captures/ssh_07_connexion_client.png)

**Observation :** lors de la première connexion, SSH affiche l’empreinte du serveur et demande confirmation (`yes`). Après un mot de passe saisi incorrectement une première fois, la connexion fonctionne et la session s’ouvre sur Debian.

### 5. Authentification par clé SSH

#### 5.1 Génération de la paire de clés

Commande :

```bash
ssh-keygen -t rsa
```

![Génération de clé RSA](captures/ssh_08_keygen.png)

**Observation :** la paire de clés est générée (clé privée `id_rsa` + clé publique `id_rsa.pub`).

#### 5.2 Vérification des fichiers

Commande :

```bash
ls
```

![Fichiers dans ~/.ssh](captures/ssh_09_ls_ssh.png)

**Observation :** les deux fichiers sont bien présents dans `~/.ssh`.

### 6. Connexion dans l’autre sens

J’ai aussi testé la connexion depuis Debian vers le poste client.

Commande :

```bash
ssh air@192.168.1.33
```

![Connexion Debian vers macOS](captures/ssh_10_connexion_inverse.png)

**Observation :** la connexion fonctionne aussi dans l’autre sens.

### 7. Tunnel SSH (redirection de port)

#### 7.1 Création du tunnel

Commande :

```bash
ssh -L 1024:127.0.0.1:80 bassirou@192.168.1.206
```

![Tunnel SSH](captures/ssh_11_tunnel.png)

**Observation :** la session SSH s’ouvre avec la redirection du port local 1024 vers le port 80 du serveur.

#### 7.2 Installation d’Apache et MariaDB

Commande :

```bash
sudo apt install apache2 mariadb-server -y
```

![Installation Apache MariaDB](captures/ssh_12_install_apache.png)

**Observation :** les services web/base de données sont installés pour les tests.

#### 7.3 Cas du port déjà utilisé

En relançant la même commande de tunnel, j’ai eu une erreur normale car le port local 1024 était déjà occupé par le tunnel déjà ouvert.

![Port 1024 déjà utilisé](captures/ssh_13_port_used.png)

**Observation :** SSH indique `Address already in use` pour le port 1024, ce qui confirme que le premier tunnel était encore actif.

#### 7.4 Test du port local et de MariaDB

Commandes :

```bash
nc -zv localhost 1024
sudo mysql
```

![Test port 1024 et MariaDB](captures/ssh_14_nc_mysql.png)

**Observation :** le port 1024 répond bien en local et MariaDB est accessible.

#### 7.5 Test HTTP via le tunnel

Commande :

```bash
curl -I http://127.0.0.1:1024
```

![Test HTTP via tunnel SSH](captures/ssh_15_curl.png)

**Observation :** on reçoit une réponse `HTTP/1.1 200 OK` d’Apache. Le tunnel SSH fonctionne bien.

### 8. Difficultés rencontrées

- Mauvaise IP au premier essai (`192.168.1.126` au lieu de `192.168.1.206`).
- À la première connexion, il faut bien taper `yes` en entier pour accepter l’empreinte.
- Une erreur de mot de passe au début (puis connexion réussie).
- Erreur `Address already in use` sur le port 1024 quand le tunnel était déjà lancé.

### 9. Conclusion

Le TP SSH est fonctionnel : le serveur OpenSSH est installé et actif sur Debian, la connexion distante marche, la paire de clés a été générée, et le tunnel SSH a été testé avec succès (accès Apache via le port local redirigé).

---


## 2. RDP

**Cours :** Services Réseaux Avancés — L3 GLSI (DGI-ESP)  
**Année :** 2026-2027

### 1. Objectif

L’objectif du TP était de configurer et tester un accès distant graphique avec RDP.

### 2. Mon environnement

Le sujet demande normalement une machine Windows (Pro/Enterprise/Education) comme serveur RDP.  
Comme je n’ai pas de machine Windows sous la main, j’ai fait le TP avec une alternative sur Linux :

| Machine | Rôle | IP |
|---|---|---|
| Ubuntu (`ubuntuu`, utilisateur `vboxuser`) | Serveur RDP (`xrdp`) | 192.168.1.135 |
| Kali Linux (`cypher221`) | Client RDP (`xfreerdp`) | 192.168.1.220 |

### 3. Ce que demandait le sujet (rappel)

Le sujet prévoyait surtout :
- activer le Bureau à distance sur Windows ;
- vérifier les utilisateurs autorisés et le pare-feu Windows ;
- tester la connexion avec `mstsc` ;
- tester aussi depuis un client Linux (Remmina).

J’ai gardé la même logique, mais côté Linux avec xRDP.

### 4. Mise en place du serveur RDP sur Ubuntu (xRDP)

#### 4.1 Installation

```bash
sudo apt update
sudo apt install -y xrdp xorgxrdp xfce4
```

Vérification :

```bash
dpkg -l xrdp xorgxrdp | grep ^ii
```

#### 4.2 Configuration de la session

```bash
echo 'xfce4-session' > ~/.xsession
chmod +x ~/.xsession
cat ~/.xsession
```

#### 4.3 Activation du service

```bash
sudo systemctl enable --now xrdp
sudo systemctl status xrdp --no-pager
sudo ss -ltnp | grep 3389
```

![Installation et service xRDP sur Ubuntu](captures/rdp_01_ubuntu_xrdp.png)

**Ce qu’on voit :** les paquets sont installés, le service `xrdp` est actif, et le serveur écoute bien sur le port 3389.

### 5. Test depuis Kali

#### 5.1 Vérification réseau / port

```bash
ip -br a | head -5
nc -zv -w 2 192.168.1.135 3389
```

#### 5.2 Connexion avec FreeRDP

```bash
xfreerdp /v:192.168.1.135 /u:vboxuser /cert:ignore +dynamic-resolution
```

(Le mot de passe est saisi au moment de la connexion.)

![Test de connexion RDP depuis Kali](captures/rdp_02_kali_test_connexion.png)

**Ce qu’on voit :** Kali atteint bien l’IP du serveur Ubuntu et le port 3389 est ouvert.

#### 5.3 Session graphique

La connexion RDP s’établit bien. Au premier essai j’ai eu un écran noir (problème de lancement de session XFCE côté xRDP). J’ai corrigé le démarrage de session (`/etc/xrdp/startwm.sh`) pour forcer une session X11/XFCE propre, puis la reconnexion a fonctionné.

![Session RDP réelle Kali vers Ubuntu](captures/rdp_03_session_reelle.png)

### 6. Résultats

| Test | Résultat |
|---|---|
| Installation xRDP sur Ubuntu | OK |
| Service `xrdp` actif | OK |
| Port 3389 en écoute | OK |
| Port 3389 accessible depuis Kali | OK |
| Client `xfreerdp` fonctionnel | OK |
| Connexion avec authentification | OK |
| Session graphique XFCE affichée | OK (après correction du démarrage de session) |

### 7. Remarques

- Je n’ai pas pu faire la partie Windows serveur (`mstsc` vers Windows, pare-feu Windows) car je n’avais pas de machine Windows.
- L’alternative xRDP sur Ubuntu/Kali permet quand même de valider le principe du protocole RDP.
- Les mots de passe ne sont pas affichés dans le rapport.

### 8. Conclusion

Le TP RDP a été réalisé en version Linux : xRDP est installé et actif sur Ubuntu, la connexion depuis Kali fonctionne, et la session graphique distante est accessible.

---


## 3. VNC/noVNC

**Date :** 15/12/2026 (vérifications faites aussi le 16/12/2026)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Machine cliente :** Kali Linux (`cypher221`) — 192.168.1.220  
**Machine serveur :** Ubuntu `ubuntuu` (`vboxuser`) — 192.168.1.135 (enp0s3) / 192.168.10.1 (enp0s8)

---

### 1. Objectif

Dans ce TP, j’ai mis en place un accès distant graphique sur le serveur Ubuntu avec **TigerVNC**. J’ai aussi installé **noVNC/websockify** pour pouvoir accéder au bureau depuis un navigateur, et j’ai sécurisé l’accès avec un **tunnel SSH** depuis Kali.

---

### 2. Vérification de l’accès aux machines

Avant de commencer, j’ai vérifié que j’avais bien accès aux deux machines.

#### 2.1 Connexion SSH vers Ubuntu depuis Kali

Commande utilisée :

```bash
ssh -o BatchMode=yes vboxuser@192.168.1.135 "hostname; whoami; id"
```

![Connexion SSH vers Ubuntu](captures/vnc_01_ssh_proof.png)

La connexion SSH fonctionne bien. On voit que la machine répond bien (`ubuntuu`) avec l’utilisateur `vboxuser`.

#### 2.2 Configuration réseau du serveur Ubuntu

Commande :

```bash
ip -br a
```

![Adresses IP Ubuntu](captures/vnc_02_ubuntu_ip_a.png)

On voit deux interfaces principales :
- `enp0s3` : 192.168.1.135/24 (interface bridged, utilisée pour l’administration/SSH)
- `enp0s8` : 192.168.10.1/24 (réseau isolé du labo)

Commande :

```bash
ip route
```

![Routes Ubuntu](captures/vnc_03_ubuntu_ip_route.png)

La route par défaut passe par `192.168.1.1` sur `enp0s3`. Les deux réseaux locaux sont bien routés.

#### 2.3 Configuration réseau de Kali

Commande :

```bash
ip -br a
```

![Adresses IP Kali](captures/vnc_04_kali_ip_a.png)

Sur Kali, `wlan0` est en 192.168.1.220/24 (pour joindre Ubuntu en SSH) et `vboxnet0` est sur le réseau isolé (192.168.10.254/24).

Commande :

```bash
ip route
```

![Routes Kali](captures/vnc_05_kali_ip_route.png)

La route par défaut de Kali passe bien par le Wi-Fi (`192.168.1.1`).

---

### 3. Installation des paquets sur Ubuntu

J’ai installé TigerVNC, XFCE (bureau léger), noVNC et websockify :

```bash
sudo apt update
sudo apt install -y tigervnc-standalone-server xfce4 xfce4-goodies novnc websockify
```

Vérification :

```bash
dpkg -l tigervnc-standalone-server xfce4 xfce4-goodies novnc websockify | grep ^ii
```

![Paquets installés](captures/vnc_06_install_paquets.png)

Les paquets sont bien installés (lignes `ii`).

---

### 4. Configuration de VNC sur Ubuntu

#### 4.1 Mot de passe VNC

Commande :

```bash
vncpasswd
```

![Création du mot de passe VNC](captures/vnc_07_vncpasswd.png)

J’ai défini le mot de passe VNC avec `vncpasswd`. Le mot de passe n’est pas affiché ici (normalement il ne doit pas apparaître dans le rapport). Le fichier `~/.vnc/passwd` est bien créé.

#### 4.2 Fichier `xstartup`

J’ai configuré le script de démarrage de la session VNC pour lancer XFCE :

```bash
nano ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
ls -l ~/.vnc/xstartup
cat ~/.vnc/xstartup
```

![Fichier xstartup](captures/vnc_08_xstartup.png)

Contenu du fichier :

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
```

Ce script enlève les variables de session qui peuvent poser problème puis lance XFCE.

#### 4.3 Lancement du serveur VNC

Commande utilisée :

```bash
vncserver :2 -geometry 1280x800 -depth 24 -localhost yes
```

J’ai utilisé le display `:2` car j’avais un souci de verrouillage sur le `:1`.

Vérification :

```bash
vncserver -list
```

![Liste des sessions VNC](captures/vnc_09_vncserver_list.png)

On voit bien la session `:2` active sur le port `5902`.

#### 4.4 Vérification des ports en écoute

Commande :

```bash
sudo ss -ltnp | egrep ':5902|:6080|:22'
```

![Ports en écoute](captures/vnc_10_ss_ports_vnc.png)

On remarque que :
- VNC écoute sur `127.0.0.1:5902` seulement (`-localhost yes`), donc il n’est pas exposé directement sur le réseau.
- Le port SSH `22` est ouvert.
- Le port `6080` est utilisé par websockify.

---

### 5. Mise en place de noVNC / websockify

Commande lancée sur Ubuntu :

```bash
websockify --web=/usr/share/novnc/ --wrap-mode=ignore 6080 localhost:5902
```

Vérification du processus :

```bash
ps aux | grep websockify | grep -v grep
```

![Processus websockify](captures/vnc_11_websockify_ps.png)

websockify fait le lien entre la page web noVNC (port 6080) et le serveur VNC local (port 5902).

---

### 6. Tunnel SSH depuis Kali (sécurisation de l’accès)

Comme VNC n’est pas chiffré de base, j’ai utilisé un tunnel SSH.

#### 6.1 Création du tunnel

Commande côté Kali :

```bash
ssh -N -L 5902:localhost:5902 -L 6080:localhost:6080 vboxuser@192.168.1.135
```

![Commande tunnel SSH](captures/vnc_12_tunnel_ssh_cmd.png)

- `-L 5902:localhost:5902` : redirige le port VNC vers Ubuntu.
- `-L 6080:localhost:6080` : redirige le port noVNC vers Ubuntu.

#### 6.2 Vérification du tunnel côté Kali

Commande :

```bash
ss -ltnp | egrep ':5902|:6080'
```

![Ports locaux tunnel Kali](captures/vnc_13_tunnel_ss_kali.png)

On voit que Kali écoute bien en local sur les ports 5902 et 6080 via SSH.

#### 6.3 Test d’accès à noVNC

Commande :

```bash
curl -I http://localhost:6080/vnc.html | head -8
```

![Test HTTP noVNC](captures/vnc_14_curl_novnc.png)

Le serveur répond `HTTP/1.1 200 OK`, donc la page noVNC est accessible à travers le tunnel.

#### 6.4 Page noVNC

![Page noVNC](captures/vnc_05_novnc_page.png)

La page noVNC se charge bien. Pour ouvrir la session graphique il faut ensuite entrer le mot de passe VNC dans l’interface.

#### 6.5 Connexion à la session graphique

Après saisie du mot de passe VNC dans noVNC, la connexion s’établit. Au premier essai j’ai eu un écran noir (session XFCE mal lancée). J’ai corrigé en forçant les variables X11 dans `~/.vnc/xstartup` puis en redémarrant VNC (`vncserver -kill :2` puis relance).

Contenu final utilisé pour `~/.vnc/xstartup` :

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
export DESKTOP_SESSION=xfce
export XDG_CURRENT_DESKTOP=XFCE
exec startxfce4
```

Après reconnexion, le bureau XFCE s’affiche correctement.

![Connexion au bureau XFCE via noVNC (capture réelle)](captures/vnc_16_novnc_connexion_reelle.png)

---

### 7. Résultats des tests

| Test | Résultat |
|---|---|
| Connexion SSH Kali -> Ubuntu | OK |
| Paquets VNC/XFCE/noVNC installés | OK |
| Fichier `xstartup` configuré | OK |
| Session VNC `:2` active (5902 en localhost) | OK |
| websockify/noVNC actif (6080) | OK |
| Tunnel SSH depuis Kali | OK |
| Accès à la page noVNC via tunnel (`HTTP 200`) | OK |
| Connexion graphique avec mot de passe VNC | OK |
| Affichage du bureau XFCE via noVNC | OK (après correction xstartup) |

---

### 8. Problèmes rencontrés

- Au début `vncserver :1` ne démarrait pas correctement (problème de verrouillage X). J’ai réglé ça en lançant la session sur `:2`.
- Après connexion noVNC, j’avais un écran noir. La cause venait du démarrage de session XFCE ; j’ai corrigé `~/.vnc/xstartup` (variables X11) puis redémarré le serveur VNC.
- Pour la capture desktop sur Kali, certains outils donnaient un écran noir, donc j’ai pris des captures terminal lisibles pour montrer les commandes et résultats.

### 9. Conclusion

Le serveur VNC fonctionne sur Ubuntu, noVNC/websockify est en place, et l’accès depuis Kali passe bien par le tunnel SSH. Après correction du `xstartup`, la connexion avec mot de passe VNC fonctionne et le bureau XFCE est accessible depuis noVNC.

---


## 4. DHCP

**Date :** 15/12/2026 (vérifications 16/12/2026)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Serveur DHCP :** Ubuntu `ubuntuu` (`vboxuser`) — 192.168.10.1/24 (enp0s8)  
**Client de test :** Kali (`cypher221`) — interface `vboxnet0` (réseau isolé)

---

### 1. Objectif

Dans ce TP, j’ai installé et configuré **Kea DHCPv4** sur Ubuntu pour distribuer automatiquement des adresses IP aux clients du réseau de labo.  
J’ai aussi fait le test depuis Kali sur un **réseau VirtualBox isolé** pour éviter tout problème sur le réseau 192.168.1.x.

---

### 2. Préparation du réseau (important)

Avant d’activer/tester le DHCP, j’ai vérifié que le test se faisait bien sur un réseau isolé.

#### 2.1 Côté Ubuntu

```bash
ip -br a
```

![Adresses IP Ubuntu](captures/vnc_02_ubuntu_ip_a.png)

- `enp0s8` : 192.168.10.1/24 (réseau isolé, utilisé pour Kea)
- `enp0s3` : 192.168.1.135/24 (réseau de la box/SSH, **non utilisé pour DHCP**)

```bash
ip route
```

![Routes Ubuntu](captures/vnc_03_ubuntu_ip_route.png)

Les routes montrent bien la séparation entre le réseau 192.168.10.0/24 et le réseau 192.168.1.0/24.

#### 2.2 Côté Kali

```bash
ip -br a
```

![Adresses IP Kali](captures/vnc_04_kali_ip_a.png)

Kali utilise `vboxnet0` sur le réseau isolé (`192.168.10.254/24`) pour les tests DHCP. Le Wi-Fi (`192.168.1.220`) reste séparé.

---

### 3. Installation de Kea

Commandes sur Ubuntu :

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server
```

Vérification :

```bash
dpkg -l kea-dhcp4-server | grep ^ii
```

![Installation Kea](captures/dhcp_01_install_kea.png)

Le paquet `kea-dhcp4-server` est bien installé.

---

### 4. Configuration de Kea

Commande :

```bash
sudo cat /etc/kea/kea-dhcp4.conf
```

![Configuration Kea](captures/dhcp_02_conf_kea.png)

Les points importants de la configuration :

- Kea écoute seulement sur `enp0s8` (réseau isolé).
- Le subnet configuré est `192.168.10.0/24`.
- Le pool d’adresses est `192.168.10.100 - 192.168.10.200`.
- La passerelle (router) envoyée aux clients est `192.168.10.1`.
- Les DNS envoyés sont `1.1.1.1` et `8.8.8.8`.
- Le bail est configuré à 3600 secondes (1h).
- Les baux sont enregistrés dans `/var/lib/kea/kea-leases4.csv`.

---

### 5. Vérification de la configuration

Commande :

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

![Test syntaxe Kea](captures/dhcp_03_kea_test.png)

Le test de configuration passe correctement (`CONFIG_COMPLETE`), donc le fichier de configuration est valide.

---

### 6. Démarrage et vérification du service

#### 6.1 Statut du service

Commande :

```bash
sudo systemctl status kea-dhcp4-server --no-pager | head -15
```

![Statut Kea](captures/dhcp_04_kea_status.png)

Le service Kea est actif (`active (running)`).

#### 6.2 Vérification du port 67 (écoute DHCP)

Commande :

```bash
sudo ss -lunp | grep ':67'
```

![Port 67 Kea](captures/dhcp_05_ss_port67.png)

On voit que Kea écoute sur `192.168.10.1:67` seulement.  
Ça confirme qu’il n’écoute pas sur l’interface du réseau 192.168.1.x.

---

### 7. Test DHCP depuis Kali

#### 7.1 Test de découverte (DHCP Discover / Offer)

Commande (sur Kali, interface isolée uniquement) :

```bash
sudo nmap --script broadcast-dhcp-discover -e vboxnet0
```

![Découverte DHCP depuis Kali](captures/dhcp_06_nmap_discover.png)

Le serveur DHCP `192.168.10.1` répond bien. On voit une offre avec :
- IP proposée : `192.168.10.100`
- passerelle : `192.168.10.1`
- DNS : `1.1.1.1`, `8.8.8.8`
- domaine : `lab.local`
- durée de bail : 1h

#### 7.2 Attribution réelle d’un bail

Commande utilisée sur Kali (car `dhclient` n’était pas installé) :

```bash
sudo dhcpcd -B -t 15 -4 vboxnet0
ip -br a show vboxnet0
```

![Bail DHCP obtenu par Kali](captures/dhcp_07_dhcpcd_bail_kali.png)

Kali obtient bien un bail depuis `192.168.10.1` avec l’adresse `192.168.10.101/24`.

---

### 8. Vérification côté serveur Ubuntu

#### 8.1 Fichier des baux

Commande :

```bash
sudo cat /var/lib/kea/kea-leases4.csv
```

![Fichier des baux Kea](captures/dhcp_08_leases_csv.png)

On retrouve bien le bail `192.168.10.101` dans le fichier des baux Kea.

#### 8.2 Logs Kea (DORA)

Commande :

```bash
sudo journalctl -u kea-dhcp4-server --no-pager | grep -E 'DHCP4_LEASE_ALLOC|DHCPOFFER|DHCPACK|DHCPDISCOVER|DHCPREQUEST' | tail -15
```

![Logs DORA Kea](captures/dhcp_09_logs_dora.png)

Dans les logs on voit bien le cycle DHCP :
- `DHCPDISCOVER`
- `DHCPOFFER`
- `DHCPREQUEST`
- `DHCPACK` / `DHCP4_LEASE_ALLOC`

Ça confirme que le serveur a bien attribué l’adresse.

---

### 9. Nettoyage après le test

Après le test, j’ai libéré le bail sur Kali pour éviter de laisser une route par défaut inutile sur `vboxnet0` :

```bash
sudo dhcpcd -k vboxnet0
sudo ip addr del 192.168.10.101/24 dev vboxnet0
sudo ip route del default via 192.168.10.1 dev vboxnet0
```

---

### 10. Résultats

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

### 11. Problèmes rencontrés

- `dhclient` n’était pas installé sur Kali, donc j’ai utilisé `dhcpcd` pour faire le test de bail.
- Il fallait faire attention à ne pas toucher au réseau 192.168.1.x, donc j’ai limité Kea à `enp0s8` et fait les tests sur `vboxnet0`.

### 12. Conclusion

Le service Kea DHCP fonctionne correctement sur le réseau isolé. Le serveur attribue bien une adresse IP au client Kali, les options DHCP sont correctes, et les logs confirment le déroulement normal du bail.

---


## 5. DNS

**Date :** 15/12/2026 (vérifications 16/12/2026)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Serveur DNS :** Ubuntu `ubuntuu` (`vboxuser`) — 192.168.10.1 (enp0s8)  
**Client de test :** Kali (`cypher221`) — 192.168.10.254 (vboxnet0)

---

### 1. Objectif

L’objectif de ce TP était d’installer et configurer **BIND9** sur Ubuntu pour mettre en place :
- une **zone directe** (résolution nom -> IP)
- une **zone inverse** (résolution IP -> nom)

Puis de tester la résolution depuis la machine Kali.

---

### 2. Vérification du réseau

J’ai d’abord vérifié les adresses IP des deux machines sur le réseau isolé du labo.

#### 2.1 Côté Ubuntu (serveur DNS)

```bash
ip -br a
```

![Adresses IP Ubuntu](captures/vnc_02_ubuntu_ip_a.png)

Ubuntu a l’adresse `192.168.10.1/24` sur `enp0s8` (réseau isolé), c’est cette IP qui est utilisée pour le DNS du TP.

#### 2.2 Côté Kali (client)

```bash
ip -br a
```

![Adresses IP Kali](captures/vnc_04_kali_ip_a.png)

Kali a l’adresse `192.168.10.254/24` sur `vboxnet0`, donc il peut interroger le serveur DNS en `192.168.10.1`.

---

### 3. Installation de BIND9

Commandes utilisées sur Ubuntu :

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils
```

Vérification :

```bash
dpkg -l bind9 bind9-utils dnsutils | grep ^ii
```

![Installation BIND9](captures/dns_01_install_bind.png)

Les paquets BIND9 et les outils nécessaires sont bien installés.

---

### 4. Configuration de BIND9

#### 4.1 Fichier `named.conf.options`

Commande :

```bash
sudo cat /etc/bind/named.conf.options
```

![named.conf.options](captures/dns_02_named_options.png)

Dans ce fichier j’ai configuré :
- le répertoire de travail (`/var/cache/bind`)
- les adresses d’écoute (`127.0.0.1`, `192.168.10.1`, `192.168.1.135`)
- `allow-query { any; };` pour autoriser les requêtes
- la récursion limitée aux réseaux locaux
- des forwarders (`1.1.1.1`, `8.8.8.8`)

#### 4.2 Fichier `named.conf.local`

Commande :

```bash
sudo cat /etc/bind/named.conf.local
```

![named.conf.local](captures/dns_03_named_local.png)

J’ai déclaré les deux zones :
- `polytech.local` (zone directe)
- `10.168.192.in-addr.arpa` (zone inverse pour le réseau 192.168.10.0/24)

#### 4.3 Zone directe

Commande :

```bash
sudo cat /etc/bind/zones/db.polytech.local
```

![Zone directe](captures/dns_04_zone_directe.png)

Dans la zone directe :
- le serveur DNS est `ns1.polytech.local.`
- le serial est `2026121501`
- `ns1` pointe vers `192.168.10.1`
- `www` pointe vers `192.168.10.1`
- `srv-dhcp` pointe vers `192.168.10.1`

#### 4.4 Zone inverse

Commande :

```bash
sudo cat /etc/bind/zones/db.192.168.10
```

![Zone inverse](captures/dns_05_zone_inverse.png)

Dans la zone inverse, j’ai ajouté les enregistrements PTR pour que `192.168.10.1` renvoie vers les noms (`ns1` et `www`).

---

### 5. Vérification de la configuration

#### 5.1 Vérification de la syntaxe

Commande :

```bash
sudo named-checkconf && echo OK
```

![named-checkconf](captures/dns_06_named_checkconf.png)

La commande ne renvoie pas d’erreur (`OK`), donc la syntaxe est bonne.

#### 5.2 Vérification de la zone directe

Commande :

```bash
sudo named-checkzone polytech.local /etc/bind/zones/db.polytech.local
```

![checkzone directe](captures/dns_07_checkzone_directe.png)

La zone directe est bien chargée (serial 2026121501) et validée.

#### 5.3 Vérification de la zone inverse

Commande :

```bash
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/zones/db.192.168.10
```

![checkzone inverse](captures/dns_08_checkzone_inverse.png)

La zone inverse est aussi valide.

#### 5.4 Statut du service BIND9

Commandes :

```bash
sudo systemctl restart bind9
sudo systemctl is-active bind9
sudo ss -tulnp | grep ':53'
```

![Statut bind9](captures/dns_09_bind_status_ss.png)

Le service est actif et BIND écoute bien sur le port 53.

---

### 6. Tests depuis Kali

#### 6.1 Résolution directe de `ns1.polytech.local`

Commande :

```bash
dig @192.168.10.1 ns1.polytech.local A +noall +answer +comments
```

![dig ns1](captures/dns_10_dig_ns1.png)

Le serveur répond bien (`NOERROR`) et donne l’IP `192.168.10.1`. Le flag `aa` montre que le serveur est autoritaire pour la zone.

#### 6.2 Résolution directe de `www.polytech.local`

Commande :

```bash
dig @192.168.10.1 www.polytech.local A +short
```

![dig www](captures/dns_11_dig_www.png)

La résolution renvoie bien `192.168.10.1`.

#### 6.3 Résolution inverse de `192.168.10.1`

Commande :

```bash
dig @192.168.10.1 -x 192.168.10.1 +noall +answer +comments
```

![dig reverse](captures/dns_12_dig_reverse.png)

La résolution inverse fonctionne aussi : on récupère les noms `ns1.polytech.local.` et `www.polytech.local.`.

---

### 7. Résultats

| Test | Résultat |
|---|---|
| Installation BIND9 | OK |
| Syntaxe `named-checkconf` | OK |
| Zone directe valide | OK |
| Zone inverse valide | OK |
| Service `bind9` actif | OK |
| Résolution directe `ns1` | OK (192.168.10.1) |
| Résolution directe `www` | OK (192.168.10.1) |
| Résolution inverse `192.168.10.1` | OK (PTR vers ns1/www) |

### 8. Remarques

- J’ai eu l’avertissement de `dig` sur `.local` (réservé à mDNS), mais ça n’a pas empêché la résolution dans notre TP.
- La zone inverse est faite pour le réseau du labo `192.168.10.0/24`.

### 9. Conclusion

Le serveur DNS BIND9 est bien installé et configuré sur Ubuntu. Les zones directe et inverse sont valides, et les tests depuis Kali montrent que la résolution fonctionne correctement.

## Conclusion générale

Ces TPs m’ont permis de mettre en pratique plusieurs services réseaux importants : administration distante sécurisée avec **SSH** (accès + tunnel), accès graphique distant avec **RDP** et **VNC/noVNC**, puis configuration des services d’infrastructure **DHCP (Kea)** et **DNS (BIND9)**. Les tests ont été faits avec des vérifications de commandes et des captures/preuves, en séparant bien le réseau isolé du LAN pour éviter les conflits DHCP.
