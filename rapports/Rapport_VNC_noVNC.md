# Rapport TP — VNC / noVNC (accès distant graphique sécurisé)

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Date :** 15/12/2026 (vérifications faites aussi le 16/12/2026)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Machine cliente :** Kali Linux (`cypher221`) — 192.168.1.220  
**Machine serveur :** Ubuntu `ubuntuu` (`vboxuser`) — 192.168.1.135 (enp0s3) / 192.168.10.1 (enp0s8)

**Configurations :** voir le [catalogue versionné](../configs/README.md). Le dépôt ne contient pas encore de copie vérifiée du `xstartup` et des fichiers système VNC/noVNC de cette ancienne VM.

---

## 1. Objectif

Dans ce TP, j’ai mis en place un accès distant graphique sur le serveur Ubuntu avec **TigerVNC**. J’ai aussi installé **noVNC/websockify** pour pouvoir accéder au bureau depuis un navigateur, et j’ai sécurisé l’accès avec un **tunnel SSH** depuis Kali.

---

## 2. Vérification de l’accès aux machines

Avant de commencer, j’ai vérifié que j’avais bien accès aux deux machines.

### 2.1 Connexion SSH vers Ubuntu depuis Kali

Commande utilisée :

```bash
ssh -o BatchMode=yes vboxuser@192.168.1.135 "hostname; whoami; id"
```

![Connexion SSH vers Ubuntu](../captures/vnc_01_ssh_proof.png)

La connexion SSH fonctionne bien. On voit que la machine répond bien (`ubuntuu`) avec l’utilisateur `vboxuser`.

### 2.2 Configuration réseau du serveur Ubuntu

Commande :

```bash
ip -br a
```

![Adresses IP Ubuntu](../captures/vnc_02_ubuntu_ip_a.png)

On voit deux interfaces principales :
- `enp0s3` : 192.168.1.135/24 (interface bridged, utilisée pour l’administration/SSH)
- `enp0s8` : 192.168.10.1/24 (réseau isolé du labo)

Commande :

```bash
ip route
```

![Routes Ubuntu](../captures/vnc_03_ubuntu_ip_route.png)

La route par défaut passe par `192.168.1.1` sur `enp0s3`. Les deux réseaux locaux sont bien routés.

### 2.3 Configuration réseau de Kali

Commande :

```bash
ip -br a
```

![Adresses IP Kali](../captures/vnc_04_kali_ip_a.png)

Sur Kali, `wlan0` est en 192.168.1.220/24 (pour joindre Ubuntu en SSH) et `vboxnet0` est sur le réseau isolé (192.168.10.254/24).

Commande :

```bash
ip route
```

![Routes Kali](../captures/vnc_05_kali_ip_route.png)

La route par défaut de Kali passe bien par le Wi-Fi (`192.168.1.1`).

---

## 3. Installation des paquets sur Ubuntu

J’ai installé TigerVNC, XFCE (bureau léger), noVNC et websockify :

```bash
sudo apt update
sudo apt install -y tigervnc-standalone-server xfce4 xfce4-goodies novnc websockify
```

Vérification :

```bash
dpkg -l tigervnc-standalone-server xfce4 xfce4-goodies novnc websockify | grep ^ii
```

![Paquets installés](../captures/vnc_06_install_paquets.png)

Les paquets sont bien installés (lignes `ii`).

---

## 4. Configuration de VNC sur Ubuntu

### 4.1 Mot de passe VNC

Commande :

```bash
vncpasswd
```

![Création du mot de passe VNC](../captures/vnc_07_vncpasswd.png)

J’ai défini le mot de passe VNC avec `vncpasswd`. Le mot de passe n’est pas affiché ici (normalement il ne doit pas apparaître dans le rapport). Le fichier `~/.vnc/passwd` est bien créé.

### 4.2 Fichier `xstartup`

J’ai configuré le script de démarrage de la session VNC pour lancer XFCE :

```bash
nano ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
ls -l ~/.vnc/xstartup
cat ~/.vnc/xstartup
```

![Fichier xstartup](../captures/vnc_08_xstartup.png)

Contenu du fichier :

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
```

Ce script enlève les variables de session qui peuvent poser problème puis lance XFCE.

### 4.3 Lancement du serveur VNC

Commande utilisée :

```bash
vncserver :2 -geometry 1280x800 -depth 24 -localhost yes
```

J’ai utilisé le display `:2` car j’avais un souci de verrouillage sur le `:1`.

Vérification :

```bash
vncserver -list
```

![Liste des sessions VNC](../captures/vnc_09_vncserver_list.png)

On voit bien la session `:2` active sur le port `5902`.

### 4.4 Vérification des ports en écoute

Commande :

```bash
sudo ss -ltnp | egrep ':5902|:6080|:22'
```

![Ports en écoute](../captures/vnc_10_ss_ports_vnc.png)

On remarque que :
- VNC écoute sur `127.0.0.1:5902` seulement (`-localhost yes`), donc il n’est pas exposé directement sur le réseau.
- Le port SSH `22` est ouvert.
- Le port `6080` est utilisé par websockify.

---

## 5. Mise en place de noVNC / websockify

Commande lancée sur Ubuntu :

```bash
websockify --web=/usr/share/novnc/ --wrap-mode=ignore 6080 localhost:5902
```

Vérification du processus :

```bash
ps aux | grep websockify | grep -v grep
```

![Processus websockify](../captures/vnc_11_websockify_ps.png)

websockify fait le lien entre la page web noVNC (port 6080) et le serveur VNC local (port 5902).

---

## 6. Tunnel SSH depuis Kali (sécurisation de l’accès)

Comme VNC n’est pas chiffré de base, j’ai utilisé un tunnel SSH.

### 6.1 Création du tunnel

Commande côté Kali :

```bash
ssh -N -L 5902:localhost:5902 -L 6080:localhost:6080 vboxuser@192.168.1.135
```

![Commande tunnel SSH](../captures/vnc_12_tunnel_ssh_cmd.png)

- `-L 5902:localhost:5902` : redirige le port VNC vers Ubuntu.
- `-L 6080:localhost:6080` : redirige le port noVNC vers Ubuntu.

### 6.2 Vérification du tunnel côté Kali

Commande :

```bash
ss -ltnp | egrep ':5902|:6080'
```

![Ports locaux tunnel Kali](../captures/vnc_13_tunnel_ss_kali.png)

On voit que Kali écoute bien en local sur les ports 5902 et 6080 via SSH.

### 6.3 Test d’accès à noVNC

Commande :

```bash
curl -I http://localhost:6080/vnc.html | head -8
```

![Test HTTP noVNC](../captures/vnc_14_curl_novnc.png)

Le serveur répond `HTTP/1.1 200 OK`, donc la page noVNC est accessible à travers le tunnel.

### 6.4 Page noVNC

![Page noVNC](../captures/vnc_05_novnc_page.png)

La page noVNC se charge bien. Pour ouvrir la session graphique il faut ensuite entrer le mot de passe VNC dans l’interface.

### 6.5 Connexion à la session graphique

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

![Connexion au bureau XFCE via noVNC (capture réelle)](../captures/vnc_16_novnc_connexion_reelle.png)

---

## 7. Résultats des tests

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

## 8. Problèmes rencontrés

- Au début `vncserver :1` ne démarrait pas correctement (problème de verrouillage X). J’ai réglé ça en lançant la session sur `:2`.
- Après connexion noVNC, j’avais un écran noir. La cause venait du démarrage de session XFCE ; j’ai corrigé `~/.vnc/xstartup` (variables X11) puis redémarré le serveur VNC.
- Pour la capture desktop sur Kali, certains outils donnaient un écran noir, donc j’ai pris des captures terminal lisibles pour montrer les commandes et résultats.

## 9. Conclusion

Le serveur VNC fonctionne sur Ubuntu, noVNC/websockify est en place, et l’accès depuis Kali passe bien par le tunnel SSH. Après correction du `xstartup`, la connexion avec mot de passe VNC fonctionne et le bureau XFCE est accessible depuis noVNC.
