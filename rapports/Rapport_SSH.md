# Rapport TP — Service SSH (OpenSSH)

**Établissement :** École Supérieure Polytechnique de Dakar  
**Département :** Génie Informatique — Licence 3 GLSI  
**Matière / domaine :** Administration Systèmes & Réseaux — Service OpenSSH  
**Environnement :** Serveur Debian GNU/Linux 13 (trixie) & poste client macOS  
**Date :** Novembre 2026

> *Document converti en Markdown à partir du rapport PDF fourni (`Rapport de TP - Service SSH (2).pdf`).*

---

## 1. Introduction et objectifs

SSH (Secure Shell) est un protocole qui permet d'ouvrir une session à distance sur une machine et d'échanger des données à travers un canal chiffré. Il remplace les anciens protocoles non sécurisés comme Telnet. Dans ce TP, on installe le serveur OpenSSH sur une machine Debian, on s'y connecte depuis une autre machine, on génère une paire de clés, puis on utilise la redirection de port pour atteindre un serveur web à travers un tunnel SSH.

**Objectifs :**
- installer et activer le serveur SSH sur Debian et vérifier qu'il fonctionne ;
- se connecter au serveur depuis une machine distante et accepter son empreinte (fingerprint) ;
- générer une paire de clés SSH (publique / privée) ;
- établir une connexion dans l'autre sens, de la machine Debian vers le poste client ;
- mettre en place un tunnel SSH (redirection de port locale) et le tester avec Apache.

## 2. Environnement de travail

| Élément | Valeur observée |
|---|---|
| Serveur SSH | Machine Debian GNU/Linux 13 (trixie), hôte « 10 », utilisateur `bassirou`, IP `192.168.1.206` |
| Noyau | Linux 6.12.117+deb13-amd64 |
| Client distant | Poste macOS (invite `air@192 ~ %`), IP `192.168.1.33`, utilisateur `air` |
| Paquets | `ssh` / `openssh-server` 1:10.0p1-7+deb13u4, `apache2`, `mariadb-server` |
| Port SSH | 22 (TCP) |

## 3. Installation et vérification du serveur SSH

### Étape 1 : Installation du paquet ssh

On commence par installer le paquet `ssh` avec le gestionnaire de paquets `apt`. La commande demande les droits administrateur (`sudo`). Apt résout les dépendances et prévoit l'installation de 4 paquets : `ssh`, `openssh-server`, `openssh-sftp-server` et `runit-helper`.

```bash
sudo apt install ssh
```

```text
bassirou@10:~$ sudo apt install ssh
[sudo] password for bassirou:
Installing:
  ssh
Installing dependencies:
  openssh-server  openssh-sftp-server  runit-helper
Suggested packages:
  molly-guard  monkeysphere  ssh-askpass  ufw
Summary:
  Upgrading: 0, Installing: 4, Removing: 0, Not Upgrading: 0
  Download size: 820 kB
  Space needed: 3,868 kB / 13.6 GB available
```

### Étape 2 : Vérification du paquet openssh-server

On demande explicitement l'installation du serveur OpenSSH. Apt répond que `openssh-server` est déjà à la version la plus récente (déjà installé comme dépendance à l'étape précédente).

```bash
sudo apt install openssh-server
```

```text
bassirou@10:~$ sudo apt install openssh-server
openssh-server is already the newest version (1:10.0p1-7+deb13u4).
openssh-server set to manually installed.
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 0
```

### Étape 3 : Activation du service au démarrage

La commande `systemctl enable` configure le service pour qu'il démarre automatiquement à chaque démarrage de la machine.

```bash
sudo systemctl enable ssh
```

```text
bassirou@10:~$ sudo systemctl enable ssh
Synchronizing state of ssh.service with SysV service script with 
/usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable ssh
```

### Étape 4 : Contrôle de la version et de la source du paquet

`apt policy` affiche la version installée, la version candidate et les dépôts d'origine.

```bash
apt policy openssh-server
```

```text
bassirou@10:~$ apt policy openssh-server
openssh-server:
  Installed: 1:10.0p1-7+deb13u4
  Candidate: 1:10.0p1-7+deb13u4
  Version table:
 *** 1:10.0p1-7+deb13u4 500
        500 http://deb.debian.org/debian trixie/main amd64 Packages
        100 /var/lib/dpkg/status
     1:10.0p1-7+deb13u2 500
        500 http://security.debian.org/debian-security trixie-security/main amd64 Packages
```

### Étape 5 : Vérification de l'état du service

On vérifie que le serveur tourne réellement.

```bash
sudo systemctl status ssh
```

```text
bassirou@10:~$ sudo systemctl status ssh
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-11-15 15:44:58 GMT; 7min ago
   Main PID: 805 (sshd)
      Tasks: 1 (limit: 3809)
     CGroup: /system.slice/ssh.service
             └─805 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Nov 15 15:44:57 10 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Nov 15 15:44:58 10 sshd[805]: Server listening on 0.0.0.0 port 22.
Nov 15 15:44:58 10 sshd[805]: Server listening on :: port 22.
Nov 15 15:44:58 10 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
```

Le service est bien `active (running)` et écoute sur le port 22 en IPv4 et IPv6.

### Étape 6 : Vérification du port d'écoute

```bash
netstat -anp | grep -w 22
```

```text
bassirou@10:~$ netstat -anp | grep -w 22
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      -
tcp6       0      0 :::22                   :::*                    LISTEN      -
```

Le serveur SSH attend bien des connexions entrantes sur le port 22.

## 4. Connexion depuis une machine distante

### Étape 7 : Première connexion SSH vers le serveur Debian

Depuis le poste client (macOS), on tente une connexion vers une mauvaise adresse (`192.168.1.126`, interrompue), puis on se connecte à la bonne adresse `192.168.1.206`.

À la première connexion, SSH affiche l'empreinte de la clé du serveur (ED25519) et demande confirmation. Il faut taper `yes` en entier. Le premier mot de passe est refusé, le second est accepté.

```bash
ssh bassirou@192.168.1.206
```

```text
air@192 ~ % ssh bassirou@192.168.1.126
^C
air@192 ~ % ssh bassirou@192.168.1.206
The authenticity of host '192.168.1.206 (192.168.1.206)' can't be established.
ED25519 key fingerprint is SHA256:zNsXACPSAtKNNy9tDqokX5ZHeyRZq1/ocJ0RzWzAqwA.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.1.206' (ED25519) to the list of known hosts.
bassirou@192.168.1.206's password:
Permission denied, please try again.
bassirou@192.168.1.206's password:
Linux 10 6.12.117+deb13-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.117-1 (2026-11-12) x86_64

The programs included with the Debian GNU/Linux system are free software;
...
Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
bassirou@10:~$
```

La session distante est bien ouverte sur la machine Debian.

## 5. Génération d'une paire de clés SSH

### Étape 8 : Création de la clé RSA

```bash
ssh-keygen -t rsa
```

On accepte l'emplacement par défaut (`/home/bassirou/.ssh/id_rsa`) et on laisse la passphrase vide. SSH génère une clé privée (`id_rsa`) et une clé publique (`id_rsa.pub`).

```text
bassirou@10:~$ ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/bassirou/.ssh/id_rsa):
Enter passphrase for "/home/bassirou/.ssh/id_rsa" (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/bassirou/.ssh/id_rsa
Your public key has been saved in /home/bassirou/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:V/dHeA8TBQhG65zUJ8cPi2WRZ0jrgopyBdw879ofTpY bassirou@10
```

La clé privée ne doit jamais être partagée ; seule la clé publique peut être copiée sur d'autres machines.

### Étape 9 : Vérification des fichiers créés

```bash
ls
```

```text
bassirou@10:~/.ssh$ ls
id_rsa  id_rsa.pub
```

Les deux fichiers sont bien présents.

## 6. Connexion dans l'autre sens : Debian vers le poste client

### Étape 10 : Connexion SSH de Debian vers le Mac

Depuis la machine Debian, on se connecte au poste client.

```bash
ssh air@192.168.1.33
```

```text
bassirou@10:~$ ssh air@192.168.1.33
Last login: Sun Nov 15 16:54:56 2026 from 192.168.1.206
air@192 ~ %
```

La connexion fonctionne dans les deux sens.

## 7. Redirection de port (tunnel SSH)

Le tunnel SSH (redirection de port locale) permet d'accéder à un service distant à travers la connexion chiffrée. Avec l'option `-L`, on associe un port local à une adresse et un port distants.

### Étape 11 : Ouverture du tunnel local 1024 vers le port 80

```bash
ssh -L 1024:127.0.0.1:80 bassirou@192.168.1.206
```

```text
bassirou@10:~$ ssh -L 1024:127.0.0.1:80 bassirou@192.168.1.206
bassirou@192.168.1.206's password:
Linux 10 6.12.117+deb13-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.117-1 (2026-11-12) x86_64
...
Last login: Sun Nov 15 17:00:52 2026 from 192.168.1.206
bassirou@10:~$
```

Pendant que cette session reste ouverte, le port local 1024 est transféré vers le port 80 du serveur.

### Étape 12 : Installation d'Apache et de MariaDB

Pour avoir un service à atteindre sur le port 80, on installe Apache2 et MariaDB.

```bash
sudo apt install apache2 mariadb-server -y
```

```text
bassirou@10:~$ sudo apt install apache2 mariadb-server -y
Installing:
  apache2  mariadb-server
...
Summary:
  Upgrading: 0, Installing: 34, Removing: 0, Not Upgrading: 0
  Download size: 21.1 MB
  Space needed: 203 MB / 13.5 GB available
```

### Étape 13 : Nouvelle tentative (port déjà utilisé)

On relance la même commande de tunnel.

```text
bassirou@10:~$ ssh -L 1024:127.0.0.1:80 bassirou@192.168.1.206
bassirou@192.168.1.206's password:
bind [127.0.0.1]:1024: Address already in use
channel_setup_fwd_listener_tcpip: cannot listen to port: 1024
Could not request local forwarding.
...
bassirou@10:~$
```

Le port 1024 est déjà occupé par le tunnel ouvert à l'étape 11, qui est toujours actif. La session SSH s'ouvre quand même, mais sans nouvelle redirection.

### Étape 14 : Test du port et accès à MariaDB

```bash
nc -zv localhost 1024 && sudo mysql
```

```text
bassirou@10:~$ nc -zv localhost 1024
localhost [127.0.0.1] 1024 (?) open
bassirou@10:~$ sudo mysql
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 32
Server version: 11.8.6-MariaDB-0+deb13u1 from Debian
...
MariaDB [(none)]>
```

Le port 1024 est bien ouvert et le service MariaDB fonctionne.

### Étape 15 : Test du tunnel avec une requête HTTP

```bash
curl -I http://127.0.0.1:1024
```

```text
bassirou@10:~$ curl -I http://127.0.0.1:1024
HTTP/1.1 200 OK
Date: Sun, 15 Nov 2026 17:22:54 GMT
Server: Apache/2.4.71 (Debian)
Last-Modified: Sun, 15 Nov 2026 17:06:47 GMT
ETag: "29cf-66053afc472f4"
Accept-Ranges: bytes
Content-Length: 10703
Vary: Accept-Encoding
Content-Type: text/html
```

La requête envoyée au port 1024 local a bien été acheminée par le tunnel SSH jusqu'au serveur Apache du port 80. Le tunnel fonctionne.

## 8. Récapitulatif des commandes

| Commande | Rôle |
|---|---|
| `sudo apt install ssh` | Installer le client et le serveur SSH |
| `sudo systemctl enable ssh` | Démarrer SSH automatiquement au boot |
| `sudo systemctl status ssh` | Voir l'état du service |
| `netstat -anp \| grep -w 22` | Vérifier l'écoute sur le port 22 |
| `ssh utilisateur@adresse_ip` | Se connecter à une machine distante |
| `ssh-keygen -t rsa` | Générer une paire de clés RSA |
| `ssh -L 1024:127.0.0.1:80 utilisateur@ip` | Créer un tunnel (redirection de port locale) |
| `sudo apt install apache2 mariadb-server -y` | Installer un serveur web et une base de données |
| `nc -zv localhost 1024` | Tester si un port est ouvert |
| `curl -I http://127.0.0.1:1024` | Tester l'accès HTTP via le tunnel |

## 9. Difficultés rencontrées

- **Mauvaise adresse IP :** la première tentative vers `192.168.1.126` n'a pas abouti ; la connexion a fonctionné avec `192.168.1.206`.
- **Confirmation de l'empreinte :** SSH exige de taper `yes` en toutes lettres ; `y` n'est pas accepté.
- **Mot de passe refusé :** une première saisie erronée a produit « Permission denied, please try again » ; la seconde a réussi.
- **Avertissement de locale :** `setlocale: LC_CTYPE: cannot change locale (UTF-8)` apparaît à chaque connexion (bénin).
- **Port 1024 déjà utilisé :** le tunnel de l'étape 11 occupait encore le port, d'où l'erreur « Address already in use ».

## 10. Conclusion

Ce TP a permis d'installer et d'activer le serveur OpenSSH sur Debian, de vérifier son bon fonctionnement (service actif, port 22 en écoute), puis de s'y connecter à distance en validant l'empreinte du serveur. Une paire de clés RSA 3072 bits a été générée, une connexion a été établie dans les deux sens entre la machine Debian et le poste client, et un tunnel SSH a été mis en place puis validé par une requête HTTP réussie vers Apache.
