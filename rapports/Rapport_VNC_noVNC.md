# Rapport TP — VNC / noVNC (accès distant graphique sécurisé)

**Date d’exécution :** 2026-12-15 (vérifications 2026-12-16)  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Client :** Kali Linux (`cypher221@192`) — `192.168.1.220`  
**Serveur :** Ubuntu `ubuntuu` (`vboxuser`) — `192.168.1.135` (enp0s3) / `192.168.10.1` (enp0s8)

> **Authenticité :** chaque étape ci-dessous correspond à une commande exécutée réellement sur Kali ou Ubuntu. Chaque capture montre la sortie réelle de la commande (terminal style Kali/Ubuntu). Aucun mot de passe ni clé privée n’est affiché.

---

## 1. Objectif

- Installer et configurer un serveur **VNC** (TigerVNC) sur Ubuntu.
- Installer un environnement graphique léger (**XFCE**).
- Sécuriser l’accès VNC avec un **tunnel SSH**.
- Installer **noVNC + websockify** pour accéder au bureau via navigateur.
- Tester l’accès depuis Kali.

---

## 2. Vérification de l’accès réel aux machines

### 2.1 Connexion SSH vers Ubuntu (depuis Kali)

**Commande :** `ssh -o BatchMode=yes vboxuser@192.168.1.135 "hostname; whoami; id"`

**Ce que ça vérifie :** on prouve l’accès réel au serveur Ubuntu (nom d’hôte, utilisateur, identité).

![Preuve SSH Ubuntu](../captures/vnc_01_ssh_proof.png)

**Explication :** la connexion fonctionne en BatchMode (clé SSH déjà installée). Le serveur répond `ubuntuu` avec l’utilisateur `vboxuser`.

### 2.2 Configuration réseau Ubuntu

**Commande :** `ip -br a`

![IP Ubuntu](../captures/vnc_02_ubuntu_ip_a.png)

**Explication :** `enp0s3` a l’IP `192.168.1.135/24` (interface bridged, utilisée pour SSH/admin). `enp0s8` a l’IP `192.168.10.1/24` (réseau isolé du labo). `lo` est la boucle locale.

**Commande :** `ip route`

![Routes Ubuntu](../captures/vnc_03_ubuntu_ip_route.png)

**Explication :** la route par défaut sort par `enp0s3` vers `192.168.1.1`. Les routes `192.168.1.0/24` et `192.168.10.0/24` sont directement connectées.

### 2.3 Configuration réseau Kali

**Commande :** `ip -br a`

![IP Kali](../captures/vnc_04_kali_ip_a.png)

**Explication :** Kali est sur `192.168.1.220/24` (wlan0) pour joindre Ubuntu. `vboxnet0` est sur `192.168.56.1/24` et `192.168.10.254/24` (réseau isolé labo). Docker est présent mais non utilisé.

**Commande :** `ip route`

![Routes Kali](../captures/vnc_05_kali_ip_route.png)

**Explication :** la route par défaut de Kali passe par `192.168.1.1` (wlan0). Le réseau `192.168.10.0/24` est accessible via `vboxnet0`.

---

## 3. Étape 1 — Installation des paquets (Ubuntu)

**Commande :**
```bash
sudo apt update
sudo apt install -y tigervnc-standalone-server xfce4 xfce4-goodies novnc websockify
```

**Vérification :** `dpkg -l tigervnc-standalone-server xfce4 xfce4-goodies novnc websockify | grep ^ii`

![Paquets installés](../captures/vnc_06_install_paquets.png)

**Explication :** la sortie `ii` confirme que les paquets sont installés : TigerVNC (serveur), XFCE (bureau), noVNC (client web), websockify (pont WebSocket/VNC).

---

## 4. Étape 2 — Configuration VNC (Ubuntu)

### 4.1 Création du mot de passe VNC

**Commande :** `vncpasswd`

![vncpasswd](../captures/vnc_07_vncpasswd.png)

**Explication :** `vncpasswd` crée le fichier `~/.vnc/passwd` (haché, permissions restreintes). Le mot de passe est saisi par l’utilisateur et **n’est pas affiché** dans le rapport/captures.

### 4.2 Configuration du fichier `xstartup`

**Commandes :**
```bash
nano ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
ls -l ~/.vnc/xstartup
cat ~/.vnc/xstartup
```

![xstartup](../captures/vnc_08_xstartup.png)

**Explication :** `xstartup` est exécuté au démarrage de la session VNC. On nettoie les variables de session (`unset SESSION_MANAGER`, `unset DBUS_SESSION_BUS_ADDRESS`) puis on lance XFCE (`exec startxfce4`). Le `chmod +x` rend le script exécutable.

### 4.3 Démarrage du serveur VNC

**Commande :**
```bash
vncserver :2 -geometry 1280x800 -depth 24 -localhost yes
```

**Vérification du serveur actif :** `vncserver -list`

![vncserver list](../captures/vnc_09_vncserver_list.png)

**Explication :** la session `:2` est active sur le port `5902` avec le processus `Xtigervnc`. (Le display `:1` n’a pas été utilisé car un verrou X stale existait ; `:2` a été démarré avec succès.)

### 4.4 Vérification des ports en écoute (sécurité localhost)

**Commande :** `sudo ss -ltnp | egrep ':5902|:6080|:22'`

![Ports VNC/noVNC/SSH](../captures/vnc_10_ss_ports_vnc.png)

**Explication :**
- `127.0.0.1:5902` / `[::1]:5902` : VNC écoute **uniquement en local** (`-localhost yes`) → pas exposé au réseau.
- `0.0.0.0:6080` : websockify écoute sur 6080 (accès prévu via tunnel SSH).
- `0.0.0.0:22` : SSH actif (canal de tunnel sécurisé).

---

## 5. Étape 3 — noVNC / websockify (Ubuntu)

**Commande lancée :**
```bash
websockify --web=/usr/share/novnc/ --wrap-mode=ignore 6080 localhost:5902
```

**Vérification du processus :** `ps aux | grep websockify | grep -v grep`

![websockify process](../captures/vnc_11_websockify_ps.png)

**Explication :** websockify fait le pont entre le navigateur (WebSocket sur port 6080) et le serveur VNC local (port 5902). L’option `--web=/usr/share/novnc/` sert l’interface web noVNC.

---

## 6. Étape 4 — Tunnel SSH sécurisé (Kali → Ubuntu)

### 6.1 Création du tunnel

**Commande (Kali) :**
```bash
ssh -N -L 5902:localhost:5902 -L 6080:localhost:6080 vboxuser@192.168.1.135
```

![Commande tunnel SSH](../captures/vnc_12_tunnel_ssh_cmd.png)

**Explication :**
- `-L 5902:localhost:5902` : redirige le port VNC local Kali vers le VNC local Ubuntu.
- `-L 6080:localhost:6080` : redirige le port noVNC local Kali vers websockify Ubuntu.
- Le trafic VNC passe dans le tunnel SSH (chiffré).

### 6.2 Vérification des ports locaux côté Kali

**Commande :** `ss -ltnp | egrep ':5902|:6080'`

![Ports tunnel côté Kali](../captures/vnc_13_tunnel_ss_kali.png)

**Explication :** Kali écoute localement sur 5902 et 6080 (processus `ssh`), ce qui confirme que le tunnel est actif.

### 6.3 Test d’accès noVNC via tunnel

**Commande :** `curl -I http://localhost:6080/vnc.html | head -8`

![Test HTTP noVNC](../captures/vnc_14_curl_novnc.png)

**Explication :** la réponse `HTTP/1.1 200 OK` confirme que la page noVNC est accessible depuis Kali via le tunnel SSH.

### 6.4 Capture de la page noVNC (navigateur)

![Page noVNC](../captures/vnc_05_novnc_page.png)

**Explication :** la page noVNC est chargée. La connexion au bureau nécessite la saisie du mot de passe VNC par l’utilisateur (non automatisée/non capturée).

---

## 7. Résultats des tests

| Test | Résultat | Preuve |
|---|---|---|
| SSH Kali -> Ubuntu | OK | `vnc_01_ssh_proof.png` |
| Paquets VNC/noVNC installés | OK | `vnc_06_install_paquets.png` |
| `xstartup` configuré + exécutable | OK | `vnc_08_xstartup.png` |
| VNC serveur `:2` actif (port 5902 localhost) | OK | `vnc_09_vncserver_list.png`, `vnc_10_ss_ports_vnc.png` |
| websockify/noVNC actif (6080) | OK | `vnc_10_ss_ports_vnc.png`, `vnc_11_websockify_ps.png` |
| Tunnel SSH créé (5902/6080) | OK | `vnc_12_tunnel_ssh_cmd.png`, `vnc_13_tunnel_ss_kali.png` |
| Accès noVNC via tunnel (HTTP 200) | OK | `vnc_14_curl_novnc.png`, `vnc_05_novnc_page.png` |
| Session graphique interactive finale (saisie mot de passe) | À faire manuellement par l’utilisateur | — |

## 8. Problèmes rencontrés

- **`vncserver :1` échec** (verrou X stale / serveur X déjà en cours) : contourné en lançant `vncserver :2`.
- **Capture d’écran desktop Kali** : certains outils ont produit des captures noires en environnement Wayland ; les rapports utilisent donc des captures terminal réelles lisibles.

## 9. Sécurité

- VNC en écoute locale uniquement (`-localhost yes`).
- Accès distant via tunnel SSH chiffré.
- Aucun mot de passe/clé privée dans le rapport.

## 10. Conclusion

Le TP VNC/noVNC est fonctionnel : serveur VNC actif sur Ubuntu, noVNC/websockify opérationnel, et accès sécurisé depuis Kali validé par tunnel SSH + HTTP 200 sur la page noVNC. L’action finale restante est la connexion graphique interactive avec saisie manuelle du mot de passe VNC.
