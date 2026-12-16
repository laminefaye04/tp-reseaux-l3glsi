# Compte rendu — Mise en place d'un accès noVNC

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Date de réalisation :** …  
**État :** procédure préparée ; manipulations à exécuter et résultats à relever sur les machines du TP.

> **Accès à la VM depuis cet environnement : non effectué.** La tentative SSH vers `192.168.1.135:22` a échoué avant l'authentification avec `socket: Operation not permitted`. Aucun service noVNC/VNC n'a été installé ou configuré et aucune capture d'écran de la VM n'a pu être prise ici.

## 1. Objectif

Publier une session VNC dans un navigateur à l'aide de noVNC et Websockify, puis protéger l'accès Web par un tunnel SSH.

## 2. Environnement

| Rôle | Machine | Adresse / compte |
|---|---|---|
| Serveur VNC/noVNC et SSH | Ubuntu (VirtualBox) | `192.168.1.135`, utilisateur `vboxuser` |
| Client navigateur | Kali Linux | Adresse à relever avec `ip -brief address` |

## 3. Installation

Sur Ubuntu :

```bash
sudo apt update
sudo apt install -y openssh-server tigervnc-standalone-server xfce4 xfce4-goodies git
sudo systemctl enable --now ssh
```

Le sujet clone noVNC dans `/opt`. Pour éviter les problèmes de dépendances Python gérées par le système, utiliser le Websockify fourni avec le dépôt noVNC au lieu d'un `sudo pip install` global :

```bash
sudo git clone --depth 1 https://github.com/novnc/noVNC.git /opt/noVNC
```

Si `/opt/noVNC` existe déjà, vérifier son contenu avant de cloner. Aucun mot de passe de compte ne doit être inscrit dans le dépôt ou dans ce rapport.

**Résultat attendu :** paquets disponibles et dépôt présent sous `/opt/noVNC`.  
**Résultat observé / preuve :** à compléter.

## 4. Préparation de VNC

Sous le compte Ubuntu `vboxuser`, initialiser le mot de passe VNC, puis configurer XFCE :

```bash
vncserver :1
vncserver -kill :1
mkdir -p ~/.vnc
cat > ~/.vnc/xstartup <<'EOF'
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
EOF
chmod +x ~/.vnc/xstartup
vncserver :1
vncserver -list
```

Le display `:1` correspond généralement au port 5901. Si possible, limiter le serveur VNC à `localhost` : l'accès distant se fera via SSH.

**Résultat attendu :** session VNC `:1` active avec XFCE.  
**Résultat observé / preuve :** à compléter.

## 5. Lancement de noVNC et Websockify

Sur Ubuntu, lancer le proxy en liant le port Web à l'interface locale :

```bash
cd /opt/noVNC
./utils/novnc_proxy --listen 127.0.0.1:6080 --vnc localhost:5901
```

Garder ce terminal ouvert. L'option `--vnc` indique le serveur VNC cible ; `--listen` limite l'interface d'écoute à la machine locale. Cela permet de publier l'accès dans un tunnel SSH sans exposer le port 6080 au réseau.

**Résultat attendu :** Websockify démarre et annonce son écoute sur le port 6080.  
**Résultat observé / preuve :** à compléter.

## 6. Accès par navigateur au travers de SSH

Depuis Kali, ouvrir un tunnel vers le port Web local d'Ubuntu :

```bash
ssh -N -L 6080:127.0.0.1:6080 vboxuser@192.168.1.135
```

Garder la session SSH ouverte puis visiter dans le navigateur Kali :

```text
http://127.0.0.1:6080/vnc.html
```

Dans la page noVNC, se connecter à la session et entrer le mot de passe VNC. Même si l'interface Web utilise HTTP, la connexion entre Kali et le serveur est transportée dans le tunnel SSH.

**Résultat attendu :** interface noVNC chargée dans le navigateur et bureau XFCE visible après authentification.  
**Résultat observé / preuve :** à compléter.

## 7. Tests

1. Ouvrir une application dans XFCE depuis le navigateur et vérifier que l'affichage répond.
2. Vérifier sur Ubuntu que les services écoutent sur les ports attendus :

   ```bash
   ss -ltn | grep -E ':(5901|6080)'
   vncserver -list
   ```

3. Fermer le navigateur puis le tunnel SSH (`Ctrl+C`) et noter le comportement.
4. Le redémarrage automatique n'est pas configuré par les commandes ci-dessus : ne conclure à une persistance après redémarrage qu'après avoir créé et vérifié des unités de service adaptées.

**Résultats et captures :** à compléter.

## 8. Questions de réflexion

### Quel est le rôle de Websockify ?

Les navigateurs utilisent WebSocket pour maintenir une communication bidirectionnelle avec une application Web. Websockify sert de passerelle entre cette connexion WebSocket et le protocole TCP utilisé par le serveur VNC. noVNC fournit l'interface cliente dans le navigateur ; Websockify relaie ses échanges vers VNC.

### En quoi noVNC diffère-t-il d'un client VNC natif ?

noVNC fonctionne dans un navigateur et ne demande pas l'installation d'un client VNC dédié sur le poste. Un client natif est une application installée localement et se connecte directement au serveur VNC selon sa prise en charge du protocole.

### Quels sont les avantages et les limites de noVNC ?

noVNC est accessible depuis différents systèmes disposant d'un navigateur et simplifie le déploiement côté client. Il ajoute une passerelle WebSocket et un service Web à maintenir ; l'accès doit être protégé, par exemple en limitant les ports à localhost et en passant par SSH ou HTTPS.

## 9. Bilan

noVNC présente une session VNC dans un navigateur, tandis que Websockify relaie les échanges vers le serveur VNC. Le tunnel SSH chiffre le trajet entre Kali et Ubuntu.

**Conclusion après réalisation :** à compléter avec les résultats des tests et les captures.