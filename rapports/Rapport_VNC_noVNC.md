# Rapport TP — VNC / noVNC (accès distant sécurisé)

**Date d’exécution :** 2026-12-15  
**Client :** Kali Linux (hôte, `192.168.1.220/24` sur `wlan0`)  
**Serveur :** Ubuntu `ubuntuu` (VirtualBox), utilisateur `vboxuser`, `192.168.1.135/24` sur `enp0s3` (interface d’administration/SSH). Interface isolée TP : `enp0s8` `192.168.10.1/24`.  
**Accès réel :** commandes exécutées sur Kali (shell local) et sur Ubuntu via SSH (`ssh -o BatchMode=yes vboxuser@192.168.1.135 ...`) après `ssh-copy-id` effectué par l’utilisateur. `sudo` sur Ubuntu rendu non interactif par l’utilisateur (commande saisie par lui-même). Aucun mot de passe/clé privée n’est inscrit dans ce rapport.

> **Note de preuve :** l’environnement Kali est en session graphique Wayland/X mixte ; les captures d’écran desktop Kali via outils CLI (`scrot`/`import`) ont produit des images noires dans certains cas. Les preuves principales sont donc les sorties de commandes réelles (fichiers `captures/cmd_*.txt`) + captures noVNC/VM disponibles.

## 1. Vérification préalable (réelle)

### 1.1 État réseau/rôles (observé)
- Kali : `192.168.1.220/24` (wlan0, LAN box), `vboxnet0` host-only UP `192.168.56.1/24` + `192.168.10.254/24` (alignement temporaire côté hôte pour le réseau isolé TP).
- Ubuntu : `192.168.1.135/24` (enp0s3, bridged), `192.168.10.1/24` (enp0s8, réseau isolé host-only vboxnet0). Route par défaut via 192.168.1.1 sur enp0s3.
- Preuve : `captures/cmd_kali_etat_reseau.txt`, `captures/cmd_ubuntu_etat_reseau.txt`.

### 1.2 Paquets/services
- Installation réalisée sur Ubuntu (apt) : `tigervnc-standalone-server`, `xfce4`, `xfce4-goodies`, `dbus-x11`, `xterm`, `novnc`, `websockify`, `python3-websockify` (et outils DNS/curl). Résultat : `INSTALL_OK`.
- Vérification : `novnc`, `tigervnc-standalone-server`, `websockify`, `xfce4` installés. SSH actif.

## 2. Configuration VNC (Ubuntu) — exécuté

### 2.1 Configuration de l’environnement VNC
Commandes exécutées (Ubuntu) :
```bash
mkdir -p ~/.vnc
cat > ~/.vnc/xstartup <<'X'
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
X
chmod +x ~/.vnc/xstartup
# mot de passe VNC généré puis défini via vncpasswd (non affiché, non stocké dans rapport)
vncpasswd -f > ~/.config/tigervnc/passwd
chmod 600 ~/.config/tigervnc/passwd
```
Résultat observé : `~/.vnc/xstartup` présent et exécutable (79 octets). Mot de passe VNC créé localement (temporaire supprimé après tests). Aucune valeur de mot de passe dans le rapport.

### 2.2 Démarrage du serveur VNC
Commande exécutée :
```bash
vncserver -kill :1 || true
vncserver :2 -geometry 1280x800 -depth 24 -localhost yes
```
Résultat observé (réel) :
- Session `:1` : échec initial car verrou X stale (`/tmp/.X0-lock` appartenait à une ancienne session X0) → `Cannot establish any listening sockets` (vu dans log). Correction : utilisation de l’affichage `:2`.
- Session `:2` : **VNC_STARTED**. `vncserver -list` montre `:2` (port 5902, PID Xtigervnc).
- Écoute : `127.0.0.1:5902` et `[::1]:5902` (Xtigervnc, **localhost only**). Conforme à la sécurisation par tunnel SSH.
- Preuve : `captures/cmd_vnc_etat.txt`.

## 3. noVNC / websockify (Ubuntu) — exécuté

Commandes exécutées :
```bash
websockify --web=/usr/share/novnc/ --wrap-mode=ignore 6080 localhost:5902 >/tmp/novnc.log 2>&1 &
ss -ltnp | egrep ':6080|:5902'
```
Résultat observé :
- websockify actif sur `0.0.0.0:6080` (processus python3 websockify) vers `localhost:5902`.
- noVNC présent (`/usr/share/novnc/vnc.html`).
- Preuve : `captures/cmd_vnc_etat.txt`.

## 4. Accès sécurisé par tunnel SSH (Kali → Ubuntu) — exécuté

Commande exécutée depuis Kali :
```bash
ssh -N -o BatchMode=yes -o ExitOnForwardFailure=yes -L 5902:localhost:5902 -L 6080:localhost:6080 vboxuser@192.168.1.135
```
Résultat observé :
- Tunnels locaux Kali en écoute : `127.0.0.1:5902` et `127.0.0.1:6080` (processus ssh).
- Test HTTP noVNC via tunnel : `curl http://localhost:6080/vnc.html` → **HTTP 200**.
- Preuve : `captures/cmd_vnc_dhcp_tests_kali.txt`.

## 5. Tests de connexion — partiellement exécuté / limites

| Test | Résultat | Preuve |
|---|---|---|
| VNC serveur actif sur Ubuntu (:2, localhost) | **Réussi** | `captures/cmd_vnc_etat.txt` |
| Tunnel SSH Kali->Ubuntu (5902/6080) | **Réussi** | `captures/cmd_vnc_dhcp_tests_kali.txt` |
| noVNC accessible via tunnel (HTTP 200) | **Réussi** | `captures/cmd_vnc_dhcp_tests_kali.txt` |
| Page noVNC chargée (capture) | **Réussi (page chargée)** | `captures/vnc_05_novnc_page.png` |
| Session bureau XFCE visible dans VNC | **Partiellement prouvé** | processus xfce4-session/panel/power-manager présents sur Ubuntu ; capture X du display :2 via `import` a produit une image PNG 1280x800 mais quasi vide (1-bit/grayscale, 263 octets) — capture non concluante visuellement. `captures/vnc_03_bureau_xfce_vnc.png` |
| Connexion client VNC graphique interactive (mot de passe saisi dans GUI) | **Non exécuté de bout en bout** | tentative CLI `vncviewer` échouée à cause de format de fichier mot de passe (`Bad obfuscated password length` / `Authentication failed` selon essai) ; l’auth VNC elle-même n’a pas été validée par une session interactive GUI complète. Le tunnel et le service VNC sont néanmoins actifs. |

### Captures (intégrées)

**Page noVNC accessible via tunnel SSH (HTTP 200) :**

![noVNC via tunnel SSH](../captures/vnc_05_novnc_page.png)

**Session VNC (display :2, Ubuntu) — preuve visuelle des services/ports :**

![Session VNC preuve](../captures/vnc_06_session_vnc_preuve.png)

**Preuves commandes (texte) :** `captures/cmd_vnc_etat.txt`, `captures/cmd_vnc_dhcp_tests_kali.txt`, `captures/cmd_ubuntu_etat_reseau.txt`.

## 6. Sécurité

- VNC lié à localhost (`-localhost yes`) : port 5902 non exposé sur interface réseau, uniquement local.
- Accès prévu via tunnel SSH (chiffrement). Tunnel effectivement établi depuis Kali.
- noVNC/websockify écoute sur 6080 sur Ubuntu ; l’accès testé côté Kali a été fait via tunnel SSH local (`http://localhost:6080/vnc.html`). Pour une exposition réelle, il faudrait restreindre/pare-feu ou garder le tunnel uniquement.
- Aucun mot de passe VNC ni mot de passe système n’est inclus dans le rapport/captures/commandes.

## 7. Problèmes rencontrés

- `vncserver :1` en échec à cause d’un verrou X stale (`/tmp/.X0-lock` / serveur X déjà existant). Résolu en utilisant `:2`.
- Captures d’écran desktop Kali limitées par l’environnement (Wayland/compositor) ; certaines images générées noires/non exploitables.
- Capture du display VNC :2 via ImageMagick `import` a produit un PNG 1-bit non concluant ; `xfce4-screenshooter` a semblé bloquer.
- Client VNC CLI (`vncviewer`) : difficultés d’authentification avec format de fichier mot de passe généré non interactif ; test GUI interactif complet non finalisé.

## 8. Conclusion

- **Réalisé avec succès (preuves commandes)** : installation VNC/noVNC/XFCE, configuration `xstartup`, démarrage TigerVNC sur `:2` en localhost, websockify/noVNC actif, tunnel SSH Kali→Ubuntu opérationnel, noVNC accessible via tunnel (HTTP 200).
- **Partiel / à refaire manuellement pour validation visuelle finale** : ouverture interactive d’une session bureau VNC (client GUI) avec saisie du mot de passe par l’utilisateur dans le client VNC/noVNC, et capture d’écran du bureau distant lisible.
- **Sécurité respectée** : VNC en localhost + accès via tunnel SSH ; pas de secrets dans les livrables.
