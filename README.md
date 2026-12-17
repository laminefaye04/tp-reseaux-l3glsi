# TP Services Réseaux Avancés — L3 GLSI

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B

Ce document regroupe les rapports SSH, RDP, VNC/noVNC, DHCP et DNS, puis l’exercice de synthèse. Le TP SSH a été repris avec Kali et Ubuntu ; les preuves nouvelles sont issues des tests exécutés le 17/12/2026.

**Contexte :** les anciens TPs utilisent parfois le réseau isolé `192.168.10.0/24`. Le TP SSH repris et l’exercice de synthèse utilisent le labo VirtualBox `192.168.56.0/24`, avec Kali comme client et Ubuntu comme serveur.

## Sommaire
- [1. SSH](#1-ssh)
- [2. RDP](#2-rdp)
- [3. VNC/noVNC](#3-vncnovnc)
- [4. DHCP](#4-dhcp)
- [5. DNS](#5-dns)
- [6. Exercice de synthèse](#6-exercice-de-synthèse)
- [Conclusion générale](#conclusion-générale)

---


## 1. SSH

**TP SSH initial — terminaux Kali et Ubuntu**

**Nom :** Mamadou Lamine Faye<br>
**Classe :** GLSI3B<br>
**Matière :** Administration Systèmes & Réseaux — Service OpenSSH<br>
**Client :** Kali Linux (`cypher221`)<br>
**Serveur :** Ubuntu 26.04.1 LTS (`srv-web`, utilisateur `vboxuser`, `192.168.56.20`)<br>
**Port SSH :** TCP 22

> Le déroulement reste celui du TP SSH initial : installation/vérification d’OpenSSH, connexion, clés, connexion inverse et tunnel local vers Apache. Seuls les machines et les terminaux sont adaptés à mon labo Kali/Ubuntu. Les captures SSH Debian/macOS précédentes ne sont pas réutilisées. Les captures Kali/Ubuntu sont des rendus de sorties réellement enregistrées, pas des photos du bureau. Les preuves brutes sont dans [`captures/ssh_kali_ubuntu_preuves.txt`](captures/ssh_kali_ubuntu_preuves.txt).

### 1. Objectif

SSH permet d’administrer un ordinateur distant au moyen d’une connexion chiffrée. Dans ce TP, Kali est le client et Ubuntu héberge le serveur SSH. Le travail suit les étapes du TP initial : vérifier OpenSSH, se connecter, utiliser une authentification par clé, tenter une connexion dans l’autre sens et mettre en place un tunnel vers le serveur web Apache.

### 2. Environnement

| Machine | Rôle | Adresse du labo |
|---|---|---:|
| Kali Linux (`cypher221`) | Client SSH | `192.168.56.100` sur `vboxnet0` lors des tests |
| Ubuntu (`srv-web`, `vboxuser`) | Serveur SSH et cible du tunnel | `192.168.56.20` |

Le port TCP `22` est le port SSH par défaut. Le tunnel prévu dans le TP utilise le port local `1024` sur Kali et le port HTTP `80` sur Ubuntu.

### 3. Installation et vérification du serveur SSH

Les commandes de cette section se lancent **sur Ubuntu**.

#### 3.1 Installer OpenSSH

```bash
sudo apt install ssh
```

`apt install` installe le méta-paquet SSH et ses dépendances, notamment `openssh-server`. Lors du contrôle live, OpenSSH était déjà installé ; cette commande d’installation n’a donc pas été rejouée.

#### 3.2 Vérifier le paquet serveur

```bash
dpkg-query -W openssh-server
```

La commande affiche le nom et la version du paquet. La sortie enregistrée identifie `openssh-server` sur `srv-web`.

![Vérification du paquet OpenSSH](captures/ssh_kali_ubuntu_02_ubuntu_package.png)

#### 3.3 Activer SSH au démarrage

```bash
sudo systemctl enable ssh
systemctl is-enabled ssh
```

`enable` configure le démarrage automatique ; `is-enabled` affiche `enabled` lorsque ce réglage est en place. Sur cette VM, SSH était actif mais désactivé au démarrage : je l’ai activé et vérifié. `-n` dans la preuve automatisée évite uniquement l’attente d’un mot de passe sudo dans un terminal non interactif.

![Activation du démarrage automatique SSH](captures/ssh_kali_ubuntu_04a_enable_action.png)

![État enabled confirmé](captures/ssh_kali_ubuntu_04_ubuntu_enable.png)

#### 3.4 Vérifier la version installée

```bash
apt policy openssh-server
```

Cette commande compare la version installée aux versions disponibles dans les dépôts configurés. La sortie complète `apt policy` n’a pas été recueillie pendant les tests live ; seule la version installée a été confirmée par `dpkg-query`. Cette étape est donc **à refaire pour la capture**.

#### 3.5 Vérifier l’état du service

```bash
systemctl is-active ssh
```

`active` signifie que le serveur SSH fonctionne actuellement.

![Service SSH actif sur Ubuntu](captures/ssh_kali_ubuntu_03_ubuntu_service.png)

#### 3.6 Vérifier le port d’écoute

```bash
ss -lnt | grep ':22 '
```

`ss` affiche les sockets TCP en écoute ; les lignes `:22` montrent que le service accepte des connexions SSH. Cette commande remplace `netstat`, qui n’est pas nécessairement installé.

![Port 22 en écoute sur Ubuntu](captures/ssh_kali_ubuntu_05_ubuntu_port.png)

### 4. Connexion de Kali vers Ubuntu

#### 4.1 Vérifier le réseau et joindre SSH

Sur Kali, vérifier d’abord l’adresse de l’interface du labo :

```bash
ip -4 -br a show vboxnet0
```

Lors des tests, Kali avait `192.168.56.100/24`. Puis tester le port SSH du serveur :

![Adresse du client Kali sur le réseau du labo](captures/ssh_kali_ubuntu_01_kali_network.png)

```bash
nc -zv -w 2 192.168.56.20 22
```

`nc` teste uniquement la joignabilité du port ; il ne vérifie pas l’authentification.

![Port SSH joignable depuis Kali](captures/ssh_kali_ubuntu_06_kali_port.png)

#### 4.2 Ouvrir une session distante

Depuis Kali :

```bash
ssh vboxuser@ssh.group56.lab
```

`ssh` lance le client, `vboxuser` désigne le compte Ubuntu et `ssh.group56.lab` le nom SSH approuvé du serveur. À la première connexion à un hôte inconnu, OpenSSH demande de vérifier et confirmer son empreinte. Ne pas contourner cette vérification.

La connexion a été validée avec une commande distante non interactive :

```bash
ssh -o BatchMode=yes vboxuser@ssh.group56.lab hostname
```

La réponse `srv-web` confirme que la commande s’exécute sur Ubuntu. La capture provient de cette connexion déjà approuvée ; elle ne prétend pas montrer une nouvelle demande d’empreinte.

![Connexion Kali vers Ubuntu](captures/ssh_kali_ubuntu_07_ssh_login.png)

### 5. Authentification par clé SSH

Le TP initial présentait la création d’une paire de clés. La commande habituelle est :

```bash
ssh-keygen -t rsa
```

`ssh-keygen` crée une clé privée et une clé publique. Dans cet environnement, Kali dispose déjà d’une clé Ed25519 fonctionnelle ; je ne génère pas une nouvelle paire par-dessus et ne publie pas la clé privée. J’ai vérifié la présence des deux fichiers sans afficher leur contenu :

```bash
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

![Fichiers de clé présents sur Kali](captures/ssh_kali_ubuntu_09_key_files.png)

La preuve de connexion suivante confirme que le serveur a accepté la méthode `publickey`.

```bash
ssh -v -o HostKeyAlias=ssh.group56.lab -o BatchMode=yes \
  vboxuser@192.168.56.20 true 2>&1 | grep 'Authenticated to'
```

`-v` active les informations de diagnostic, `BatchMode=yes` empêche une demande interactive de mot de passe et `grep` ne conserve que la confirmation de la méthode d’authentification. La commande utilise l’alias d’hôte déjà approuvé ; elle ne désactive pas la vérification de la clé du serveur.

![Authentification SSH par clé publique](captures/ssh_kali_ubuntu_08_publickey.png)

Aucun secret ni contenu de clé n’est joint au rapport.

### 6. Connexion dans l’autre sens

Le TP initial prévoit également une connexion du serveur vers le client :

```bash
ssh cypher221@192.168.56.100
```

Cette étape doit être lancée depuis Ubuntu. Elle suppose que le serveur SSH de Kali est joignable et qu’une méthode d’authentification autorisée est disponible. Après le redémarrage de l’environnement, l’interface `vboxnet0` et la résolution du labo n’étaient plus disponibles ; cette connexion inverse n’a donc pas été retestée ni annoncée comme réussie. Ne pas accepter une empreinte inconnue sans la vérifier.

### 7. Tunnel SSH vers Apache

Le TP initial redirige le port local `1024` vers le serveur HTTP Apache du serveur SSH (`127.0.0.1:80`). Le tunnel SSH lui-même fonctionne sans exposer directement le port HTTP au réseau.

#### 7.1 Créer le tunnel

Depuis Kali :

```bash
ssh -L 1024:127.0.0.1:80 vboxuser@ssh.group56.lab
```

`-L port_local:hôte_distant:port_distant` crée une redirection locale : les connexions à `127.0.0.1:1024` sont relayées par SSH vers `127.0.0.1:80` sur Ubuntu. Garder cette session ouverte pendant les tests. La création du tunnel vers Apache reste **à tester** après le rétablissement du réseau du labo.

#### 7.2 Installer Apache et MariaDB sur Ubuntu

Avec une autre session d’administration sur Ubuntu :

```bash
sudo apt install apache2 mariadb-server -y
```

Apache fournit le service HTTP du tunnel et MariaDB est le service de base de données utilisé dans le TP. L’installation a été autorisée, mais la commande a été interrompue par le redémarrage de l’environnement avant de confirmer son résultat. L’installation et les états des services restent **à vérifier**.

#### 7.3 Vérifier le conflit de port attendu

Avec le premier tunnel encore actif, tenter une seconde fois la même redirection :

```bash
ssh -L 1024:127.0.0.1:80 vboxuser@ssh.group56.lab
```

Le second client doit signaler `Address already in use`, car le port local `1024` est déjà occupé par le premier tunnel. Ce test n’a pas encore été rejoué dans le nouvel environnement.

#### 7.4 Tester le port local et MariaDB

Sur Kali, pendant que le tunnel est ouvert :

```bash
nc -zv localhost 1024
```

`open` confirme que le port local du tunnel accepte une connexion. Pour vérifier MariaDB, ouvrir une session SSH Ubuntu séparée et lancer :

```bash
sudo mariadb
```

La commande locale `sudo mariadb` doit être exécutée sur le serveur Ubuntu, pas sur Kali ; elle ne teste pas le tunnel HTTP. Ces deux tests restent à refaire après l’installation des services et le rétablissement du réseau.

#### 7.5 Tester HTTP à travers le tunnel

Sur Kali, dans un second terminal et pendant que le tunnel reste actif :

```bash
curl -I http://127.0.0.1:1024
```

Une réponse `HTTP/1.1 200 OK` d’Apache prouvera que la redirection de port fonctionne. Ce test n’a pas été réalisé après le redémarrage ; le résultat est **à confirmer**, pas annoncé comme réussi.

### 8. Difficultés et état de démonstration

- Les preuves Debian/macOS et les captures d’un autre étudiant ont été écartées ; le présent rapport concerne Kali et Ubuntu.
- La connexion Kali → Ubuntu par clé, l’état actif de SSH, le démarrage automatique et le port 22 ont été vérifiés avant le redémarrage.
- Après le redémarrage de l’environnement d’exécution, l’interface `vboxnet0` n’apparaissait plus ici et `ssh.group56.lab` ne se résolvait plus. Les tests dépendant de cette liaison sont laissés en attente.
- L’installation Apache/MariaDB a été lancée mais interrompue par ce redémarrage ; son état doit être contrôlé avant de continuer.
- La première connexion SSH exige de vérifier l’empreinte du serveur ; ne pas désactiver la vérification de clé d’hôte.

### 9. Conclusion

Le TP reprend bien le déroulement original et ses terminaux sont adaptés à Kali/Ubuntu. Les vérifications live déjà faites confirment OpenSSH actif, activé au démarrage, joignable sur le port 22 et accessible par clé. La connexion inverse et la partie tunnel vers Apache/MariaDB restent à rejouer après le retour du réseau du labo ; aucune réussite n’est revendiquée pour ces étapes.

---

## 2. RDP

**Nom :** Mamadou Lamine Faye<br>
**Classe :** GLSI3B<br>

**Cours :** Services Réseaux Avancés — L3 GLSI (DGI-ESP)  
**Année :** 2026-2027

**Configuration versionnée :** voir le [catalogue des configurations](configs/README.md). La copie exacte de `/etc/xrdp/startwm.sh` utilisée pour corriger le démarrage n’est pas encore archivée.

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

`apt update` actualise l’index des paquets ; `apt install` installe le service RDP, son module Xorg et le bureau XFCE qui sera ouvert à distance.

Vérification des paquets :

```bash
dpkg -l xrdp xorgxrdp | grep ^ii
```

`dpkg -l` liste les paquets et `grep ^ii` ne garde que ceux installés. La capture ci-dessous montre aussi la configuration de session et les contrôles du service/port ; elle prouve l’état constaté, pas l’exécution visible des commandes d’installation.

#### 4.2 Configuration de la session

```bash
echo 'xfce4-session' > ~/.xsession
chmod +x ~/.xsession
cat ~/.xsession
```

La première commande écrit la commande de session XFCE dans le fichier du compte `vboxuser`, `chmod +x` le rend exécutable, et `cat` vérifie son contenu. xRDP s’appuie sur ce fichier pour lancer la session graphique.

#### 4.3 Activation du service

```bash
sudo systemctl enable --now xrdp
sudo systemctl status xrdp --no-pager
sudo ss -ltnp | grep 3389
```

`enable --now` active le démarrage automatique et lance le service immédiatement. `status` vérifie qu’il tourne ; `ss` confirme que le port TCP 3389 est en écoute.

![Installation et service xRDP sur Ubuntu](captures/rdp_01_ubuntu_xrdp.png)

**Ce qu’on voit :** les paquets sont installés, le service `xrdp` est actif, et le serveur écoute bien sur le port 3389.

### 5. Test depuis Kali

#### 5.1 Vérification réseau / port

```bash
ip -br a | head -5
nc -zv -w 2 192.168.1.135 3389
```

La première commande affiche brièvement les interfaces/adresses de Kali ; `head -5` limite la sortie. `nc` teste la joignabilité du port 3389 sur Ubuntu, avec un délai de deux secondes. `open` valide le port, mais ne prouve pas à lui seul une authentification RDP réussie.

#### 5.2 Connexion avec FreeRDP

```bash
xfreerdp /v:192.168.1.135 /u:vboxuser /cert:ignore +dynamic-resolution
```

`/v` indique le serveur, `/u` le compte et `+dynamic-resolution` autorise l’adaptation de la résolution. Le mot de passe est saisi de façon interactive et n’est pas inscrit dans la commande. **Attention :** `/cert:ignore` ignore la vérification du certificat du serveur ; cette option n’est acceptable que dans ce labo isolé et ne doit pas être reprise pour un serveur réel.

![Test de connexion RDP depuis Kali](captures/rdp_02_kali_test_connexion.png)

**Ce qu’on voit :** Kali atteint l’IP du serveur Ubuntu, le port 3389 est ouvert, et FreeRDP indique l’ouverture d’une session RDP. Le mot de passe n’est pas visible.

#### 5.3 Session graphique

La connexion RDP s’établit bien. Au premier essai j’ai eu un écran noir (problème de lancement de session XFCE côté xRDP). J’ai corrigé le démarrage de session (`/etc/xrdp/startwm.sh`) pour forcer une session X11/XFCE propre, puis la reconnexion a fonctionné. La capture montre le bureau XFCE dans la fenêtre FreeRDP ; son fond est noir, mais le panneau et les icônes sont visibles.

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
**Configurations :** voir le [catalogue versionné](configs/README.md). Le dépôt ne contient pas encore de copie vérifiée du `xstartup` et des fichiers système VNC/noVNC de cette ancienne VM.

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
La configuration Kea consignée pour ce TP est versionnée dans [`configs/dhcp-kea/kea-dhcp4.json`](configs/dhcp-kea/kea-dhcp4.json). Elle n’inclut aucun identifiant secret.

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
- IP proposée dans cette réponse Nmap : `192.168.10.102` (ne pas confondre avec le bail réel `.101` obtenu ensuite par `dhcpcd`)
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
Les fichiers BIND et zones consignés pour ce TP sont versionnés dans [`configs/dns-polytech/`](configs/dns-polytech/). Ils ne contiennent aucun secret TSIG.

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

La sortie texte conservée indique `NOERROR` et l’adresse `192.168.10.1`. L’ancienne capture montrait des timeouts ; je l’ai remplacée par un rendu de cette sortie archivée. Ce rendu n’est pas une nouvelle exécution : le réseau `192.168.10.0/24` du TP n’est pas disponible dans l’environnement actuel. Il faut refaire ce test depuis Kali pendant la préparation de la démonstration.

#### 6.2 Résolution directe de `www.polytech.local`

Commande :

```bash
dig @192.168.10.1 www.polytech.local A +short
```

![dig www](captures/dns_11_dig_www.png)

La sortie texte conservée contient `www.polytech.local` associé à `192.168.10.1` ; la capture a été refaite à partir de cette sortie. Refaire la requête depuis Kali avant de la présenter comme résultat du jour.

#### 6.3 Résolution inverse de `192.168.10.1`

Commande :

```bash
dig @192.168.10.1 -x 192.168.10.1 +noall +answer +comments
```

![dig reverse](captures/dns_12_dig_reverse.png)

La sortie texte conservée contient les deux réponses PTR (`www` et `ns1`). La capture a été refaite à partir de cette sortie ; refaire le test inverse depuis Kali avant la démonstration.

---

### 7. Résultats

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

### 8. Remarques

- Le suffixe `.local` est réservé à mDNS et peut causer des avertissements. Les captures DNS sont des rendus des sorties textuelles conservées, pas des tests réexécutés ici.
- La zone inverse est faite pour le réseau du labo `192.168.10.0/24`.

### 9. Conclusion

Les fichiers de zone ont été validés côté serveur et les sorties textuelles archivées montrent des réponses DNS réussies. Les captures ont été réalignées sur ces sorties ; il reste à rejouer les trois requêtes depuis Kali sur le réseau du TP avant de les annoncer comme démontrées.

---

## 6. Exercice de synthèse

**Nom :** Mamadou Lamine Faye
**Classe :** GLSI3B
**Domaine :** `group56.lab`
**Réseau isolé :** `192.168.56.0/24`

> Le sujet indiquait `groupeX.lab`; pour ce labo, `X=56` a été retenu, d’où `group56.lab`. Les commandes et résultats ci-dessous proviennent des tests consignés sur les VMs. Les PNG sont des rendus visuels lisibles de ces sorties réelles, avec le style de terminal Kali ou Ubuntu — pas des photos du bureau. Les sorties brutes sont conservées dans [preuves texte](captures/) et les configurations, sans secret TSIG, dans [configurations](configs/group56/).

### 1. Architecture du labo

Le réseau de test est un réseau VirtualBox **Host-only** `vboxnet0`, avec le DHCP VirtualBox désactivé. Les VMs utilisent aussi une carte NAT pour les mises à jour et l’administration ; aucune VM DHCP n’est connectée en mode bridged au LAN de la box. Kea écoute seulement sur l’interface labo `enp0s8`.

| Hôte | Rôle | Adresse labo | Services principaux |
|---|---|---:|---|
| `ns1` | DNS primaire, cache récursif | `192.168.56.10` | BIND9, zones principale et inverse |
| `ns2` | DNS secondaire | `192.168.56.11` | BIND9, zones transférées avec TSIG |
| `dhcp` | DHCPv4 | `192.168.56.5` | Kea, UDP/67 sur `enp0s8` uniquement |
| `srv-web` | Serveur d’accès distant | `192.168.56.20` | SSH, TigerVNC, noVNC/websockify |
| `client1` | Client de test (Kali) | **`192.168.56.100` réservé par Kea** | DNS/DHCP, ping, SSH, navigateur |

Sur l’hôte Kali, le profil NetworkManager `group56-client1` utilise DHCP sur `vboxnet0`, ne crée pas de route par défaut et reçoit le domaine de recherche `group56.lab` ainsi que les DNS `.10` et `.11`. Les VMs utilisent une carte NAT pour l’accès sortant et des redirections SSH locales de l’hôte vers les ports 22 des VMs : `2221` (ns1), `2222` (ns2), `2223` (dhcp), `2224` (srv-web). Elles ne sont pas en mode bridged. Chaque clone a été limité à 1 Go de RAM et 1 vCPU.

L’ancienne VM `ubuntuu` a été laissée **éteinte** après clonage : elle contient l’ancien labo et son ancien Kea pourrait interférer si elle était reconnectée au même réseau host-only.

#### Vérifications du réseau et des services

La première capture vérifie l’adresse et la route du client Kali sur le réseau host-only. Les captures suivantes montrent, service par service, les adresses labo et l’état des services sur les quatre VMs.

**01 — Kali : interface host-only et route du labo**

`ip -4 -br a` affiche rapidement l’adresse IPv4 de Kali. La route confirme que le réseau labo est bien `192.168.56.0/24`.

![01 — Kali : interface host-only et route du labo](captures/exercice_g56_01_reseau_client.png)

**02 — ns1 : adresse labo et BIND actif**

Je vérifie par SSH que la machine répond comme `ns1`, porte l’adresse `.10` sur son interface labo et que BIND est actif.

![02 — ns1 : adresse labo et BIND actif](captures/exercice_g56_02_service_ns1.png)

**03 — ns2 : adresse labo et BIND actif**

Même contrôle pour le secondaire : `ns2` doit répondre sur `.11` et son service BIND doit être actif.

![03 — ns2 : adresse labo et BIND actif](captures/exercice_g56_03_service_ns2.png)

**04 — dhcp : Kea actif et écoute UDP/67 sur le réseau isolé**

Cette sortie confirme que Kea fonctionne et écoute sur UDP/67 à l’adresse labo `.5`, et non sur le LAN de la box.

![04 — dhcp : Kea actif et écoute UDP/67 sur le réseau isolé](captures/exercice_g56_04_service_kea.png)

**05 — srv-web : SSH/VNC/noVNC actifs et ports d’écoute**

Les états `active` confirment que SSH, TigerVNC et websockify tournent. Les ports VNC/noVNC sont liés à localhost pour passer par le tunnel SSH.

![05 — srv-web : SSH/VNC/noVNC actifs et ports d’écoute](captures/exercice_g56_05_services_srvweb.png)


#### Commandes simples à refaire et à expliquer

Les captures gardent les commandes de preuve consignées. Pour refaire les vérifications en classe, voici des versions courtes avec leur rôle ; les adresses correspondent au réseau de ce labo.

**Depuis Kali (client1) :**

- `ip -4 -br a show vboxnet0` — vérifier l’adresse du client sur le réseau isolé.
- `nmcli -f IP4.ADDRESS,IP4.DNS,IP4.DOMAIN device show vboxnet0` — afficher le bail, les DNS et le domaine reçus.
- `dig @192.168.56.10 srv-web.group56.lab A +short` — demander l’adresse de `srv-web` à ns1.
- `dig @192.168.56.10 -x 192.168.56.20 +short` — faire la résolution inverse de srv-web.
- `dig @192.168.56.11 group56.lab SOA +short` — lire le serial servi par le secondaire ns2.
- `getent hosts srv-web` puis `ping -c 2 srv-web` — vérifier la résolution courte et la connectivité.
- `dig @192.168.56.10 group56.lab AXFR +time=2 +tries=1` — vérifier qu’un transfert non autorisé est refusé.
- `dig @192.168.56.10 version.bind chaos txt +short` — vérifier que la version BIND est masquée.
- `ssh vboxuser@ssh.group56.lab hostname` — ouvrir SSH par le nom DNS et afficher le nom du serveur.

**Sur les serveurs Ubuntu concernés :**

- `sudo named-checkzone group56.lab /etc/bind/zones/db.group56.lab` — valider la zone directe.
- `sudo systemctl is-active bind9` — vérifier si BIND tourne.
- `sudo systemctl is-active kea-dhcp4-server` et `sudo ss -lunp | grep :67` — vérifier Kea et son port DHCP.
- `sudo grep '^192.168.56.100,' /var/lib/kea/kea-leases4.csv` — vérifier le bail réservé à client1.
- `sudo rndc flushname google.com`, puis `dig @127.0.0.1 google.com +stats` — vider une entrée et observer la requête DNS.

**Pour noVNC, depuis Kali :**

- `ssh -fN -L 16080:localhost:6080 vboxuser@novnc.group56.lab` — créer le tunnel SSH local.
- `curl -s http://localhost:16080/vnc.html | head -n 2` — vérifier que la page web répond dans le tunnel.

Ces commandes courtes servent de mémo pour refaire et expliquer les tests ; les sorties brutes et les captures de preuve restent conservées séparément.

### 2. DNS primaire : récursion, redirecteur et ACL

BIND9 est installé sur `ns1`. Le service écoute sur `127.0.0.1` et `192.168.56.10`; les requêtes et la récursion sont limitées à localhost et au LAN `192.168.56.0/24`. Le redirecteur est configuré sur `1.1.1.1` et `8.8.8.8`, avec `forward only`.

Après vidage ciblé du cache, deux requêtes identiques pour `google.com` ont donné des temps de **218 ms puis 0 ms** (mesure faite sur ns1). Les temps dépendent du réseau et peuvent varier d’un essai à l’autre.

**06 — Cache récursif : première requête et réponse répétée**

`rndc flushname` vide l’entrée de cache avant le test. La première requête prend 218 ms ; la seconde, servie depuis le cache, 0 ms.

![06 — Cache récursif : première requête et réponse répétée](captures/exercice_g56_06_cache_recursif.png)

### 3. Zones directe et inverse

La zone directe est `group56.lab`, serial actuel **`2026121604`**. Elle contient SOA, NS, A pour les machines fixes et `client1`, CNAME `ssh`/`novnc`, MX et TXT. Le PTR de `client1` correspond à sa réservation DHCP actuelle `.100`.

La zone inverse est `56.168.192.in-addr.arpa`. `named-checkconf` et `named-checkzone` ont validé les configurations. Les requêtes `dig` confirment les enregistrements directs et les PTR des adresses fixes.

#### Vérifications des zones et des réponses DNS

Chaque capture ci-dessous conserve la commande de contrôle ou le groupe de requêtes et sa sortie observée.

**07 — Vérification de la zone directe sur ns1**

`named-checkzone` vérifie que BIND peut charger la zone directe et que son serial est bien `2026121604`. `OK` indique que le contrôle passe.

![07 — Vérification de la zone directe sur ns1](captures/exercice_g56_07_zone_direct_check.png)

**08 — Vérification de la zone inverse sur ns1**

Même vérification pour la zone inverse, qui associe les adresses du réseau aux noms des machines.

![08 — Vérification de la zone inverse sur ns1](captures/exercice_g56_08_zone_reverse_check.png)

**09 — Interrogation des SOA, NS, A, MX, TXT et CNAME depuis Kali**

Chaque itération de `dig` demande un type d’enregistrement à ns1. Les réponses montrent les serveurs DNS, les adresses, le MX, le TXT et les alias.

![09 — Interrogation des SOA, NS, A, MX, TXT et CNAME depuis Kali](captures/exercice_g56_09_zone_direct_records.png)

**10 — Résolution inverse des cinq adresses du labo depuis Kali**

Les requêtes `dig -x` vérifient que les cinq adresses fixes et réservées retournent leur nom PTR attendu.

![10 — Résolution inverse des cinq adresses du labo depuis Kali](captures/exercice_g56_10_zone_reverse_records.png)

Les fichiers actifs sont disponibles dans `configs/` : `ns1_db.group56.lab`, `ns1_db.192.168.56`, et les configurations BIND de ns1/ns2. Le fichier secret TSIG n’est volontairement pas dans le dépôt.

### 4. Intégration Kea / client1

Kea distribue :
- une réservation DHCP pour Kali (`client1`) à `192.168.56.100` ;
- les DNS `192.168.56.10` et `192.168.56.11` ;
- `domain-name` et `domain-search` = `group56.lab`.

Le pool dynamique est `192.168.56.101–192.168.56.200`. La configuration est restreinte à `enp0s8`. NetworkManager affiche le bail `.100`, les deux DNS et le domaine de recherche. `getent hosts srv-web` et `ping srv-web` résolvent le nom court et atteignent `192.168.56.20`.

#### Vérifications DHCP côté client et serveur

Les captures distinguent les options reçues sur Kali, la réservation Kea, les événements du journal, puis la résolution du nom court et le ping.

**11 — Kali : adresse réservée, serveurs DNS et domaine de recherche**

`nmcli` montre les paramètres reçus par l’interface de Kali : bail `.100`, deux DNS et domaine de recherche `group56.lab`.

![11 — Kali : adresse réservée, serveurs DNS et domaine de recherche](captures/exercice_g56_11_client_dhcp_options.png)

**12 — dhcp : réservation de client1 dans le fichier des baux Kea**

La ligne du CSV Kea confirme que l’adresse `.100` est enregistrée pour `client1`.

![12 — dhcp : réservation de client1 dans le fichier des baux Kea](captures/exercice_g56_12_reservation_kea.png)

**13 — dhcp : événements d’allocation de baux consignés par Kea**

Le journal garde plusieurs allocations historiques. Les entrées `.101` ont un identifiant client différent ; le bail réservé actuel de Kali est `.100`.

![13 — dhcp : événements d’allocation de baux consignés par Kea](captures/exercice_g56_13_kea_lease_logs.png)

**14 — Kali : résolution de client1/srv-web et ping du nom court**

`getent` résout les noms courts, puis `ping` envoie deux paquets à `srv-web`. Les deux réponses confirment la connectivité.

![14 — Kali : résolution de client1/srv-web et ping du nom court](captures/exercice_g56_14_client_names_ping.png)

Le journal Kea conserve aussi des événements d’autres allocations du pool dynamique (`.101`) avec un identifiant client différent. La réservation courante de Kali est `.100`, confirmée par NetworkManager et le fichier de baux.

### 5. DNS secondaire, transfert et propagation

`ns2` sert les deux zones en secondaire. Une modification de zone accompagnée de l’incrément du serial a été notifiée et transférée depuis ns1 ; les journaux de ns2 montrent le transfert avec TSIG et le serial `2026121604`. La donnée de test est résolue sur ns2.

**15 — ns2 renvoie le serial propagé et les enregistrements de test**

Le SOA servi par ns2 porte le même serial que ns1 ; les réponses suivantes confirment que les données de zone sont présentes sur le secondaire.

![ns2 : serial et enregistrements](captures/exercice_g56_15_secondary_serial_records.png)

**16 — Le journal de ns2 confirme les transferts authentifiés par TSIG**

Le journal montre le transfert réussi des deux zones avec TSIG et le serial attendu. Seul le nom de la clé apparaît, jamais son secret.

![Journal de transfert TSIG](captures/exercice_g56_16_tsig_transfer_logs.png)

Un essai `dig @192.168.56.10 group56.lab AXFR` depuis Kali reçoit **REFUSED**, car le transfert est réservé à la clé TSIG utilisée par ns2.

**17 — AXFR non signé refusé par ns1**

La tentative de transfert complet sans clé est refusée (`REFUSED`), comme prévu par la configuration.

![AXFR refusé](captures/exercice_g56_17_axfr_refused.png)

### 6. Sécurisation et journaux

- La clé de transfert `transfer-group56` utilise HMAC-SHA256 ; sa valeur secrète reste locale sur ns1/ns2 et n’est pas publiée.
- `version.bind` renvoie `"none"`.
- UFW applique `deny incoming` par défaut. Les ports DNS TCP/UDP 53 sont autorisés depuis le réseau labo uniquement ; UDP/67 n’est autorisé sur le serveur DHCP que sur l’interface labo. SSH est autorisé pour l’administration.
- Les journaux systemd montrent l’allocation Kea et les transferts de zones authentifiés par TSIG.

`version.bind` est interrogé depuis Kali et renvoie `"none"`. Les captures UFW montrent les règles relevées sur les deux serveurs DNS.

**18 — La version BIND est masquée**

La requête CHAOS `version.bind` ne révèle pas la version du serveur : BIND renvoie `none`.

![version.bind renvoie none](captures/exercice_g56_18_version_hidden.png)

**19 — Règles UFW relevées sur ns1**

Je contrôle les règles UFW de ns1 : le DNS est autorisé depuis le réseau du labo, tandis que la politique entrante par défaut est restrictive.

![UFW ns1](captures/exercice_g56_19_firewall_ns1.png)

**20 — Règles UFW relevées sur ns2**

Même contrôle sur ns2 pour vérifier que le secondaire applique les règles prévues.

![UFW ns2](captures/exercice_g56_20_firewall_ns2.png)

### 7. Test de bascule DNS

Pour le test de bascule, le service BIND de ns1 a été arrêté. Pendant cet arrêt, ns2 a encore résolu `srv-web.group56.lab`, `securetest.group56.lab` et le PTR de srv-web. BIND a ensuite été redémarré sur ns1.

**21 — Arrêt de BIND sur ns1**

J’arrête BIND sur ns1 pour simuler sa panne. Le résultat `inactive` confirme que l’arrêt a bien eu lieu.

![BIND ns1 arrêté](captures/exercice_g56_21_failover_stop_ns1.png)

**22 — ns2 continue les résolutions pendant l’arrêt de ns1**

Pendant cette panne, les requêtes sont envoyées directement à ns2. Il répond pour les enregistrements directs, le nom de test et le PTR.

![Résolution par le secondaire pendant le failover](captures/exercice_g56_22_failover_dns_ns2.png)

**23 — Redémarrage de BIND sur ns1**

Après le test, je redémarre BIND sur ns1 ; `active` confirme le retour du service.

![BIND ns1 redémarré](captures/exercice_g56_23_failover_restart_ns1.png)

### 8. SSH et noVNC par nom

Depuis Kali, la connexion SSH par `ssh.group56.lab` aboutit à `srv-web`. Le serveur VNC TigerVNC est en session `:2`, limité à localhost (`127.0.0.1:5902`). Le service websockify sert noVNC sur `127.0.0.1:6080`; les deux services sont persistants via systemd. Un tunnel SSH vers le nom `novnc.group56.lab` donne une réponse HTTP **200** pour `vnc.html`.

**Limite à signaler :** les tests exécutés ici ont validé la résolution, SSH et l’accès HTTP noVNC à travers le tunnel. L’authentification interactive dans l’interface web noVNC avec le mot de passe VNC n’a pas été saisie/observée par l’agent ; cette dernière vérification visuelle reste à faire dans le navigateur si le professeur exige une capture de session graphique ouverte.

La capture 24 montre l’accès SSH par l’alias DNS. La capture 25 reprend, dans la même séquence de terminal, l’ouverture du tunnel SSH local et le test HTTP de `vnc.html` à travers ce tunnel.

**24 — Connexion SSH à srv-web par son alias DNS**

La connexion SSH utilise l’alias DNS `ssh.group56.lab`. Le nom d’hôte retourné est `srv-web`.

![24 — Connexion SSH à srv-web par son alias DNS](captures/exercice_g56_24_ssh_alias.png)

**25 — Page noVNC accessible dans le tunnel SSH : HTTP 200**

La première commande ouvre le tunnel local ; `curl` demande ensuite la page noVNC à travers ce tunnel et reçoit HTTP 200. Cela valide la page web, pas encore la saisie interactive du mot de passe VNC.

![Tunnel SSH puis réponse HTTP 200 de noVNC](captures/exercice_g56_25_novnc_tunnel_http.png)

### 9. Résultats et points restants

| Exigence | État observé |
|---|---|
| Cache récursif et redirecteur | Validé (218 ms puis 0 ms lors de la mesure consignée) |
| Zone directe : SOA, NS, A, CNAME, MX, TXT | Validée |
| Zone inverse et `dig -x` | Validée |
| DHCP : IP, DNS, domaine de recherche ; ping nom court | Validé avec NetworkManager sur Kali |
| SSH par nom | Validé |
| noVNC par nom via tunnel SSH | Page HTTP 200 validée ; authentification/affichage graphique final à confirmer manuellement |
| Secondaire, notify, propagation du serial | Validé |
| AXFR anonyme depuis client1 | Refusé comme attendu |
| Résolution quand ns1 est arrêté | Validée via ns2 |
| TSIG, version masquée, filtrage et journaux | Validés |

### 10. Sources des preuves

Les captures sont présentées au fil des étapes, avec une explication pour chaque commande ou test. Leurs sorties sources sont conservées dans [preuves texte](captures/) ; les configurations publiées dans [configurations](configs/group56/) ne contiennent pas le secret TSIG. La fermeture propre du tunnel, étape de nettoyage, est également consignée dans `captures/exercice_g56_preuve_06_failover_ssh_novnc.txt`.

---

## Conclusion générale

Ces travaux m’ont permis de pratiquer SSH, RDP, VNC/noVNC, DHCP et DNS, puis de les intégrer dans un même labo avec DNS primaire/secondaire, Kea, TSIG et filtrage réseau. Le scénario `group56.lab` est documenté dans `rapports/Rapport_Exercice_Groupe56.md`, avec ses fichiers versionnés dans `configs/group56/` et ses preuves dans `captures/`. La saisie interactive du mot de passe VNC pour ce scénario reste à confirmer manuellement ; aucun mot de passe ne doit être publié.
