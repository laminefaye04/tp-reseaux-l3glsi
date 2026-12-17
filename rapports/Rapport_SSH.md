# Rapport TP — Service SSH (OpenSSH)

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Matière :** Administration Systèmes & Réseaux — Service OpenSSH  
**Environnement :** Serveur Debian GNU/Linux 13 (trixie) + poste client macOS

**Configuration versionnée :** voir le [catalogue des configurations](../configs/README.md). Le fichier exact `sshd_config` utilisé n’est pas encore archivé ; je ne prétends donc pas qu’il a été remis dans le dépôt.

---

## 1. Objectif

Le but de ce TP était de mettre en place le service SSH pour administrer une machine à distance de façon sécurisée.  
J’ai fait l’installation du serveur OpenSSH sur Debian, puis les tests de connexion depuis un poste client, la génération d’une paire de clés, et enfin un tunnel SSH (redirection de port) vers un service web.

## 2. Environnement utilisé

| Élément | Valeur |
|---|---|
| Serveur SSH | Debian GNU/Linux 13 (trixie), hôte `10`, utilisateur `bassirou`, IP `192.168.1.206` |
| Noyau | Linux 6.12.117+deb13-amd64 |
| Client distant | macOS (`air@192`), IP `192.168.1.33`, utilisateur `air` |
| Paquets utilisés | `openssh-server`, `apache2`, `mariadb-server` |
| Port SSH | 22/TCP |

## 3. Installation et vérification du serveur SSH

### 3.1 Installation du paquet SSH

Commande :

```bash
sudo apt install ssh
```

![Installation du paquet ssh](../captures/ssh_01_install.png)

**Observation :** l’installation se passe bien, avec les dépendances nécessaires (`openssh-server`, `openssh-sftp-server`, `runit-helper`).

### 3.2 Vérification d’OpenSSH server

Commande :

```bash
sudo apt install openssh-server
```

![Vérification openssh-server](../captures/ssh_02_version.png)

**Observation :** `openssh-server` est déjà installé et à jour.

### 3.3 Activation du service au démarrage

Commande :

```bash
sudo systemctl enable ssh
```

![Activation du service ssh](../captures/ssh_03_enable.png)

**Observation :** le service SSH est bien activé pour démarrer automatiquement.

### 3.4 Vérification de la version / dépôt

Commande :

```bash
apt policy openssh-server
```

![Version openssh-server](../captures/ssh_04_policy.png)

**Observation :** la version installée correspond bien à la version disponible dans les dépôts Debian.

### 3.5 Vérification du statut du service

Commande :

```bash
sudo systemctl status ssh
```

![Statut du service ssh](../captures/ssh_05_status.png)

**Observation :** le service est `active (running)` et écoute sur le port 22.

### 3.6 Vérification du port d’écoute

Commande :

```bash
netstat -anp | grep -w 22
```

![Port 22 en écoute](../captures/ssh_06_port.png)

**Observation :** le port 22 est bien en écoute en IPv4 et IPv6.

## 4. Connexion à distance

### 4.1 Première connexion depuis le client

Depuis le poste macOS, j’ai d’abord tenté une mauvaise IP (`192.168.1.126`), puis je me suis connecté à la bonne adresse (`192.168.1.206`).

Commande :

```bash
ssh bassirou@192.168.1.206
```

![Connexion SSH depuis le client](../captures/ssh_07_connexion_client.png)

**Observation :** lors de la première connexion, SSH affiche l’empreinte du serveur et demande confirmation (`yes`). Après un mot de passe saisi incorrectement une première fois, la connexion fonctionne et la session s’ouvre sur Debian.

## 5. Authentification par clé SSH

### 5.1 Génération de la paire de clés

Commande :

```bash
ssh-keygen -t rsa
```

![Génération de clé RSA](../captures/ssh_08_keygen.png)

**Observation :** la paire de clés est générée (clé privée `id_rsa` + clé publique `id_rsa.pub`).

### 5.2 Vérification des fichiers

Commande :

```bash
ls
```

![Fichiers dans ~/.ssh](../captures/ssh_09_ls_ssh.png)

**Observation :** les deux fichiers sont bien présents dans `~/.ssh`.

## 6. Connexion dans l’autre sens

J’ai aussi testé la connexion depuis Debian vers le poste client.

Commande :

```bash
ssh air@192.168.1.33
```

![Connexion Debian vers macOS](../captures/ssh_10_connexion_inverse.png)

**Observation :** la connexion fonctionne aussi dans l’autre sens.

## 7. Tunnel SSH (redirection de port)

### 7.1 Création du tunnel

Commande :

```bash
ssh -L 1024:127.0.0.1:80 bassirou@192.168.1.206
```

![Tunnel SSH](../captures/ssh_11_tunnel.png)

**Observation :** la session SSH s’ouvre avec la redirection du port local 1024 vers le port 80 du serveur.

### 7.2 Installation d’Apache et MariaDB

Commande :

```bash
sudo apt install apache2 mariadb-server -y
```

![Installation Apache MariaDB](../captures/ssh_12_install_apache.png)

**Observation :** les services web/base de données sont installés pour les tests.

### 7.3 Cas du port déjà utilisé

En relançant la même commande de tunnel, j’ai eu une erreur normale car le port local 1024 était déjà occupé par le tunnel déjà ouvert.

![Port 1024 déjà utilisé](../captures/ssh_13_port_used.png)

**Observation :** SSH indique `Address already in use` pour le port 1024, ce qui confirme que le premier tunnel était encore actif.

### 7.4 Test du port local et de MariaDB

Commandes :

```bash
nc -zv localhost 1024
sudo mysql
```

![Test port 1024 et MariaDB](../captures/ssh_14_nc_mysql.png)

**Observation :** le port 1024 répond bien en local et MariaDB est accessible.

### 7.5 Test HTTP via le tunnel

Commande :

```bash
curl -I http://127.0.0.1:1024
```

![Test HTTP via tunnel SSH](../captures/ssh_15_curl.png)

**Observation :** on reçoit une réponse `HTTP/1.1 200 OK` d’Apache. Le tunnel SSH fonctionne bien.

## 8. Difficultés rencontrées

- Mauvaise IP au premier essai (`192.168.1.126` au lieu de `192.168.1.206`).
- À la première connexion, il faut bien taper `yes` en entier pour accepter l’empreinte.
- Une erreur de mot de passe au début (puis connexion réussie).
- Erreur `Address already in use` sur le port 1024 quand le tunnel était déjà lancé.

## 9. Conclusion

Le TP SSH est fonctionnel : le serveur OpenSSH est installé et actif sur Debian, la connexion distante marche, la paire de clés a été générée, et le tunnel SSH a été testé avec succès (accès Apache via le port local redirigé).
