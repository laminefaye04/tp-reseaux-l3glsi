# Compte rendu — Configuration et utilisation de VNC

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Date de réalisation :** …  
**État :** procédure préparée ; manipulations à exécuter et résultats à relever sur les machines du TP.

> **Accès à la VM depuis cet environnement : non effectué.** La tentative SSH vers `192.168.1.135:22` a échoué avant l'authentification avec `socket: Operation not permitted`. Aucune configuration VNC n'a été changée et aucune capture d'écran de la VM n'a pu être prise ici.

## 1. Objectif

Installer TigerVNC sur Ubuntu, lancer un bureau distant et s'y connecter depuis Kali. La connexion VNC directe n'étant pas chiffrée, ce rapport utilise le tunnel SSH pour protéger le trafic.

## 2. Environnement

| Rôle | Machine | Adresse / compte |
|---|---|---|
| Serveur VNC et SSH | Ubuntu (VirtualBox) | `192.168.1.135`, utilisateur `vboxuser` |
| Client | Kali Linux | Adresse à relever avec `ip -brief address` |

## 3. Installation des paquets

Sur Ubuntu :

```bash
sudo apt update
sudo apt install -y openssh-server tigervnc-standalone-server xfce4 xfce4-goodies
sudo systemctl enable --now ssh
```

L'installation de XFCE est utile si la VM ne dispose pas déjà d'un bureau adapté aux sessions VNC. Vérifier les noms de commandes installés avec `command -v tigervncserver vncserver`.

**Résultat attendu :** paquets installés sans erreur et service SSH actif.  
**Résultat observé / preuve :** à compléter.

## 4. Configuration de la session VNC

Sur Ubuntu, ouvrir une session sous `vboxuser`, puis initialiser le mot de passe VNC (distinct du mot de passe Ubuntu) :

```bash
vncserver :1
```

Arrêter la session initiale :

```bash
vncserver -kill :1
```

Configurer le démarrage de XFCE dans `~/.vnc/xstartup` :

```bash
mkdir -p ~/.vnc
cat > ~/.vnc/xstartup <<'EOF'
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
EOF
chmod +x ~/.vnc/xstartup
```

Relancer la session :

```bash
vncserver :1
vncserver -list
```

Le display `:1` utilise habituellement le port TCP 5901. Vérifier l'adresse d'écoute avec `ss -ltn | grep 5901`. Les versions récentes peuvent offrir une option de liaison locale ; privilégier une écoute sur `localhost` lorsqu'on utilise le tunnel SSH.

**Résultat attendu :** display `:1` actif et session XFCE démarrée.  
**Résultat observé / preuve :** à compléter.

## 5. Connexion sécurisée depuis Kali

Depuis Kali, ouvrir le tunnel :

```bash
ssh -N -L 5901:127.0.0.1:5901 vboxuser@192.168.1.135
```

Laisser le terminal ouvert. Dans un client VNC sur Kali (par exemple TigerVNC Viewer ou Remmina), se connecter à `127.0.0.1:5901` et saisir le mot de passe VNC choisi à l'étape précédente. Le trafic entre Kali et Ubuntu passe dans SSH.

Si le client graphique n'est pas installé sur Kali, installer `tigervnc-viewer` ou `remmina` depuis les dépôts de Kali.

**Résultat attendu :** affichage du bureau XFCE distant et possibilité d'interagir avec lui.  
**Résultat observé / preuve :** à compléter.

> Le sujet propose également un accès direct à `IP:5901`. Celui-ci expose VNC sur le réseau et n'apporte pas le chiffrement de SSH ; le tunnel ci-dessus est recommandé. Ne pas ouvrir le port 5901 sur un réseau non maîtrisé.

## 6. Vérification et arrêt

Pendant que le client est connecté, vérifier les processus et ports sur Ubuntu :

```bash
vncserver -list
sudo journalctl -u ssh --since '10 minutes ago' --no-pager
```

À la fin du TP, arrêter le client, fermer le tunnel avec `Ctrl+C`, puis arrêter VNC si nécessaire :

```bash
vncserver -kill :1
```

**Résultat observé / preuve :** à compléter.

## 7. Bilan

VNC transmet l'affichage et les entrées utilisateur entre client et serveur. Le tunnel SSH chiffre ce trafic sur le réseau entre Kali et Ubuntu et permet au serveur VNC de rester accessible seulement localement.

**Conclusion après réalisation :** à compléter avec la qualité de l'affichage, les tests d'interaction et les éventuelles difficultés.