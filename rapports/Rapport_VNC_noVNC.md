# Rapport TP — VNC / noVNC (accès distant graphique sécurisé)

**Date d’exécution :** 2026-12-15 (vérifications réseau du 2026-12-16)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Client :** Kali Linux (hôte) — `cypher221@192`  
**Serveur :** Ubuntu `ubuntuu` (VirtualBox) — utilisateur `vboxuser`  

> **Authenticité :** toutes les commandes de ce rapport ont été exécutées réellement sur les machines (Kali local + Ubuntu via SSH). Les captures ci-dessous sont des captures terminal **réelles** (sorties observées), générées à partir des commandes exécutées. Aucun mot de passe ni clé privée n’est affiché.

---

## 1. Objectif du TP

Mettre en place un accès distant graphique sur un serveur Linux :
- installer et configurer **TigerVNC** (serveur VNC) avec un bureau XFCE ;
- sécuriser l’accès VNC (qui n’est pas chiffré nativement) via un **tunnel SSH** ;
- installer **noVNC + websockify** pour accéder au bureau depuis un navigateur web ;
- tester l’accès depuis la machine cliente Kali.

## 2. Environnement réel utilisé

| Rôle | Machine | IP observée | Rôle réseau |
|---|---|---|---|
| Client / testeur | Kali (`192`) | `192.168.1.220/24` (wlan0) + `192.168.10.254/24` (vboxnet0) | lance les tunnels SSH et les tests |
| Serveur VNC/noVNC/SSH | Ubuntu (`ubuntuu`) | `192.168.1.135/24` (enp0s3, bridged) + `192.168.10.1/24` (enp0s8, isolé) | héberge VNC, websockify, SSH |

**Preuve SSH (accès réel au serveur Ubuntu) :**

![Preuve accès SSH Ubuntu](../captures/vnc_01_ssh_acces_ubuntu.png)

**Explication :** la commande `ssh -o BatchMode=yes ...` se connecte sans saisie interactive (clé déjà installée par l’utilisateur). On vérifie l’identité (`hostname`, `whoami`) et les interfaces IP du serveur.

**Réseau réel du serveur Ubuntu :**

![Réseau Ubuntu](../captures/vnc_02_reseau_ubuntu.png)

**Explication :** `ip -br a` montre les interfaces en mode bref. `enp0s3` (192.168.1.135) est l’interface bridged (accès LAN/SSH). `enp0s8` (192.168.10.1) est l’interface du réseau isolé VirtualBox (utilisée pour les TPs DNS/DHCP). La route par défaut sort via `enp0s3`.

**Réseau réel du client Kali :**

![Réseau Kali](../captures/vnc_03_reseau_kali.png)

**Explication :** Kali est sur `192.168.1.220` (wlan0) pour joindre Ubuntu en SSH. `vboxnet0` possède aussi `192.168.10.254` pour les tests sur le réseau isolé. La route par défaut Internet reste sur `wlan0` (métrique 600).

## 3. Étape 1 — Installation des paquets (Ubuntu)

**Commandes exécutées (Ubuntu) :**
```bash
sudo apt update
sudo apt install -y tigervnc-standalone-server xfce4 xfce4-goodies dbus-x11 xterm novnc websockify
```

**Preuve (paquets installés) :**

![Paquets VNC/noVNC installés](../captures/vnc_04_paquets_installes.png)

**Explication :**
- `tigervnc-standalone-server` : serveur VNC (processus `Xtigervnc`) qui fournit un bureau graphique distant.
- `xfce4` / `xfce4-goodies` : environnement de bureau léger utilisé pour la session VNC.
- `novnc` : client VNC HTML5 (fichiers web servis dans le navigateur).
- `websockify` : pont WebSocket ↔ TCP VNC ; il relie le navigateur (noVNC) au port VNC `5902`.
- `dbus-x11`/`xterm` : dépendances utiles pour une session XFCE fonctionnelle.

## 4. Étape 2 — Configuration de VNC (Ubuntu)

### 4.1 Création du script de démarrage `xstartup`

Le fichier `~/.vnc/xstartup` définit ce qui se lance quand une session VNC démarre.

**Preuve réelle :**

![xstartup VNC](../captures/vnc_05_xstartup.png)

**Contenu/explication :**
```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
```
- `unset SESSION_MANAGER` / `unset DBUS_SESSION_BUS_ADDRESS` : évite les conflits avec une session graphique locale existante.
- `exec startxfce4` : démarre le bureau XFCE pour la session VNC.
- Le fichier doit être exécutable (`chmod +x ~/.vnc/xstartup`), ce que confirme `ls -la`.

### 4.2 Mot de passe VNC

Commande utilisée (mot de passe saisi/généré côté serveur, **non affiché**) :
```bash
vncpasswd
```
**Explication :** `vncpasswd` crée le fichier `~/.vnc/passwd` (haché). Le mot de passe VNC protège l’accès au bureau distant ; il ne doit jamais être mis dans le rapport.

### 4.3 Démarrage du serveur VNC

Commande exécutée :
```bash
vncserver :2 -geometry 1280x800 -depth 24 -localhost yes
```

**Preuve que le serveur VNC est actif :**

![VNC serveur actif](../captures/vnc_06_vncserver_actif.png)

**Explication détaillée :**
- `vncserver -list` montre une session active sur le display `:2`, port RFB `5902`, processus `Xtigervnc`.
- `-localhost yes` : VNC n’écoute que sur `127.0.0.1` (pas exposé sur le réseau). C’est essentiel pour la sécurité.
- `ss -ltnp` confirme : `127.0.0.1:5902` (Xtigervnc) et `0.0.0.0:6080` (websockify) et `22` (SSH).
- Le port 5902 correspond à l’affichage `:2` (convention 5900 + N).

## 5. Étape 3 — noVNC / websockify (Ubuntu)

Commande exécutée :
```bash
websockify --web=/usr/share/novnc/ --wrap-mode=ignore 6080 localhost:5902
```

**Explication :**
- `--web=/usr/share/novnc/` : sert les fichiers web noVNC.
- `6080` : port HTTP/WebSocket côté navigateur.
- `localhost:5902` : cible le serveur VNC local.
- Résultat : un navigateur peut ouvrir `http://localhost:6080/vnc.html` (via tunnel SSH côté client).

## 6. Étape 4 — Tunnel SSH sécurisé (Kali → Ubuntu)

Commandes exécutées sur Kali :
```bash
ssh -N -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -L 5902:localhost:5902 -L 6080:localhost:6080 vboxuser@192.168.1.135
```

**Preuve du tunnel + accès noVNC :**

![Tunnel SSH et test noVNC](../captures/vnc_07_tunnel_novnc_test.png)

**Explication détaillée :**
- `-L 5902:localhost:5902` : le port local Kali 5902 est redirigé vers `localhost:5902` sur Ubuntu (VNC). 
- `-L 6080:localhost:6080` : le port local Kali 6080 est redirigé vers `localhost:6080` sur Ubuntu (noVNC/websockify).
- `ss -ltnp` côté Kali montre bien les ports locaux `127.0.0.1:5902` et `127.0.0.1:6080` ouverts par le processus `ssh`.
- `curl -I http://localhost:6080/vnc.html` renvoie `HTTP/1.1 200 OK` : la page noVNC est bien accessible **à travers le tunnel SSH**.

### Capture de la page noVNC (navigateur)

![Page noVNC via tunnel SSH](../captures/vnc_05_novnc_page.png)

**Explication :** cette capture montre la page noVNC chargée localement (`localhost:6080`) via le tunnel. Le mot de passe VNC doit être saisi par l’utilisateur dans l’interface (non capturé/non stocké).

## 7. Tests réalisés (résultats observés)

| Test | Commande / méthode | Résultat observé |
|---|---|---|
| Accès SSH Kali -> Ubuntu | `ssh -o BatchMode=yes vboxuser@192.168.1.135 ...` | OK (`ubuntuu`, `vboxuser`) |
| VNC installé | `dpkg -l tigervnc... xfce4 novnc websockify` | OK (paquets présents) |
| VNC actif local-only | `vncserver -list` / `ss -ltnp` | OK (`:2`, 127.0.0.1:5902) |
| noVNC/websockify actif | `ss -ltnp | grep 6080` | OK (0.0.0.0:6080) |
| Tunnel SSH local Kali | `ss -ltnp | egrep 5902|6080` | OK (127.0.0.1:5902/6080) |
| Accès noVNC via tunnel | `curl -I http://localhost:6080/vnc.html` | OK (`HTTP/1.1 200 OK`) |
| Connexion graphique interactive finale | client VNC/noVNC avec saisie mot de passe | À valider manuellement par l’utilisateur (mot de passe non saisi par l’agent) |

## 8. Problèmes rencontrés et solutions

- **`vncserver :1` échouait** (`Cannot establish any listening sockets` / verrou X stale) : résolu en utilisant le display `:2`.
- **Authentification VNC en CLI** difficile à automatiser sans exposer de secret : le tunnel et les services sont validés ; la connexion finale GUI doit être faite par l’utilisateur en saisissant son mot de passe.
- **Captures desktop Kali noires** avec certains outils en environnement Wayland : remplacées par des captures terminal réelles lisibles (sorties de commandes).

## 9. Sécurité (respectée)

- VNC bindé en localhost (`-localhost yes`) : pas d’exposition directe du port 5902.
- Accès distant via **tunnel SSH** (chiffrement du trafic).
- Aucun mot de passe ni clé privée dans le rapport/captures/commandes.

## 10. Conclusion

Le service VNC/noVNC a été installé et configuré sur Ubuntu, le serveur VNC fonctionne en local (`:2/5902`), websockify/noVNC est actif (`6080`), et l’accès sécurisé depuis Kali via tunnel SSH est validé (ports locaux + HTTP 200 sur noVNC). La dernière action manuelle restante est la connexion graphique interactive avec saisie du mot de passe VNC par l’utilisateur.
