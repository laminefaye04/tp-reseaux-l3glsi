# Rapport TP — Service SSH (OpenSSH)

**Nom :** Mamadou Lamine Faye<br>
**Classe :** GLSI3B<br>
**Matière :** Administration Systèmes & Réseaux — Service OpenSSH<br>
**Client :** Kali Linux (`cypher221`)<br>
**Serveur :** Ubuntu 26.04.1 LTS (`srv-web`, utilisateur `vboxuser`, `192.168.56.20`)<br>
**Port SSH :** TCP 22

> Le déroulement reste celui du TP SSH initial : installation/vérification d’OpenSSH, connexion, clés, connexion inverse et tunnel local vers Apache. Seuls les machines et les terminaux sont adaptés à mon labo Kali/Ubuntu. Les captures SSH Debian/macOS précédentes ne sont pas réutilisées. Les captures Kali/Ubuntu sont des rendus de sorties réellement enregistrées, pas des photos du bureau. Les preuves brutes sont dans [`captures/ssh_kali_ubuntu_preuves.txt`](../captures/ssh_kali_ubuntu_preuves.txt).

## 1. Objectif

SSH permet d’administrer un ordinateur distant au moyen d’une connexion chiffrée. Dans ce TP, Kali est le client et Ubuntu héberge le serveur SSH. Le travail suit les étapes du TP initial : vérifier OpenSSH, se connecter, utiliser une authentification par clé, tenter une connexion dans l’autre sens et mettre en place un tunnel vers le serveur web Apache.

## 2. Environnement

| Machine | Rôle | Adresse du labo |
|---|---|---:|
| Kali Linux (`cypher221`) | Client SSH | `192.168.56.100` sur `vboxnet0` lors des tests |
| Ubuntu (`srv-web`, `vboxuser`) | Serveur SSH et cible du tunnel | `192.168.56.20` |

Le port TCP `22` est le port SSH par défaut. Le tunnel prévu dans le TP utilise le port local `1024` sur Kali et le port HTTP `80` sur Ubuntu.

## 3. Installation et vérification du serveur SSH

Les commandes de cette section se lancent **sur Ubuntu**.

### 3.1 Installer OpenSSH

```bash
sudo apt install ssh
```

`apt install` installe le méta-paquet SSH et ses dépendances, notamment `openssh-server`. Lors du contrôle live, OpenSSH était déjà installé ; cette commande d’installation n’a donc pas été rejouée.

### 3.2 Vérifier le paquet serveur

```bash
dpkg-query -W openssh-server
```

La commande affiche le nom et la version du paquet. La sortie enregistrée identifie `openssh-server` sur `srv-web`.

![Vérification du paquet OpenSSH](../captures/ssh_kali_ubuntu_02_ubuntu_package.png)

### 3.3 Activer SSH au démarrage

```bash
sudo systemctl enable ssh
systemctl is-enabled ssh
```

`enable` configure le démarrage automatique ; `is-enabled` affiche `enabled` lorsque ce réglage est en place. Sur cette VM, SSH était actif mais désactivé au démarrage : je l’ai activé et vérifié. `-n` dans la preuve automatisée évite uniquement l’attente d’un mot de passe sudo dans un terminal non interactif.

![Activation du démarrage automatique SSH](../captures/ssh_kali_ubuntu_04a_enable_action.png)

![État enabled confirmé](../captures/ssh_kali_ubuntu_04_ubuntu_enable.png)

### 3.4 Vérifier la version installée

```bash
apt policy openssh-server
```

Cette commande compare la version installée aux versions disponibles dans les dépôts configurés. La sortie complète `apt policy` n’a pas été recueillie pendant les tests live ; seule la version installée a été confirmée par `dpkg-query`. Cette étape est donc **à refaire pour la capture**.

### 3.5 Vérifier l’état du service

```bash
systemctl is-active ssh
```

`active` signifie que le serveur SSH fonctionne actuellement.

![Service SSH actif sur Ubuntu](../captures/ssh_kali_ubuntu_03_ubuntu_service.png)

### 3.6 Vérifier le port d’écoute

```bash
ss -lnt | grep ':22 '
```

`ss` affiche les sockets TCP en écoute ; les lignes `:22` montrent que le service accepte des connexions SSH. Cette commande remplace `netstat`, qui n’est pas nécessairement installé.

![Port 22 en écoute sur Ubuntu](../captures/ssh_kali_ubuntu_05_ubuntu_port.png)

## 4. Connexion de Kali vers Ubuntu

### 4.1 Vérifier le réseau et joindre SSH

Sur Kali, vérifier d’abord l’adresse de l’interface du labo :

```bash
ip -4 -br a show vboxnet0
```

Lors des tests, Kali avait `192.168.56.100/24`. Puis tester le port SSH du serveur :

![Adresse du client Kali sur le réseau du labo](../captures/ssh_kali_ubuntu_01_kali_network.png)

```bash
nc -zv -w 2 192.168.56.20 22
```

`nc` teste uniquement la joignabilité du port ; il ne vérifie pas l’authentification.

![Port SSH joignable depuis Kali](../captures/ssh_kali_ubuntu_06_kali_port.png)

### 4.2 Ouvrir une session distante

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

![Connexion Kali vers Ubuntu](../captures/ssh_kali_ubuntu_07_ssh_login.png)

## 5. Authentification par clé SSH

Le TP initial présentait la création d’une paire de clés. La commande habituelle est :

```bash
ssh-keygen -t rsa
```

`ssh-keygen` crée une clé privée et une clé publique. Dans cet environnement, Kali dispose déjà d’une clé Ed25519 fonctionnelle ; je ne génère pas une nouvelle paire par-dessus et ne publie pas la clé privée. J’ai vérifié la présence des deux fichiers sans afficher leur contenu :

```bash
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

![Fichiers de clé présents sur Kali](../captures/ssh_kali_ubuntu_09_key_files.png)

La preuve de connexion suivante confirme que le serveur a accepté la méthode `publickey`.

```bash
ssh -v -o HostKeyAlias=ssh.group56.lab -o BatchMode=yes \
  vboxuser@192.168.56.20 true 2>&1 | grep 'Authenticated to'
```

`-v` active les informations de diagnostic, `BatchMode=yes` empêche une demande interactive de mot de passe et `grep` ne conserve que la confirmation de la méthode d’authentification. La commande utilise l’alias d’hôte déjà approuvé ; elle ne désactive pas la vérification de la clé du serveur.

![Authentification SSH par clé publique](../captures/ssh_kali_ubuntu_08_publickey.png)

Aucun secret ni contenu de clé n’est joint au rapport.

## 6. Connexion dans l’autre sens

Le TP initial prévoit également une connexion du serveur vers le client :

```bash
ssh cypher221@192.168.56.100
```

Cette étape doit être lancée depuis Ubuntu. Elle suppose que le serveur SSH de Kali est joignable et qu’une méthode d’authentification autorisée est disponible. Après le redémarrage de l’environnement, l’interface `vboxnet0` et la résolution du labo n’étaient plus disponibles ; cette connexion inverse n’a donc pas été retestée ni annoncée comme réussie. Ne pas accepter une empreinte inconnue sans la vérifier.

## 7. Tunnel SSH vers Apache

Le TP initial redirige le port local `1024` vers le serveur HTTP Apache du serveur SSH (`127.0.0.1:80`). Le tunnel SSH lui-même fonctionne sans exposer directement le port HTTP au réseau.

### 7.1 Créer le tunnel

Depuis Kali :

```bash
ssh -L 1024:127.0.0.1:80 vboxuser@ssh.group56.lab
```

`-L port_local:hôte_distant:port_distant` crée une redirection locale : les connexions à `127.0.0.1:1024` sont relayées par SSH vers `127.0.0.1:80` sur Ubuntu. Garder cette session ouverte pendant les tests. La création du tunnel vers Apache reste **à tester** après le rétablissement du réseau du labo.

### 7.2 Installer Apache et MariaDB sur Ubuntu

Avec une autre session d’administration sur Ubuntu :

```bash
sudo apt install apache2 mariadb-server -y
```

Apache fournit le service HTTP du tunnel et MariaDB est le service de base de données utilisé dans le TP. L’installation a été autorisée, mais la commande a été interrompue par le redémarrage de l’environnement avant de confirmer son résultat. L’installation et les états des services restent **à vérifier**.

### 7.3 Vérifier le conflit de port attendu

Avec le premier tunnel encore actif, tenter une seconde fois la même redirection :

```bash
ssh -L 1024:127.0.0.1:80 vboxuser@ssh.group56.lab
```

Le second client doit signaler `Address already in use`, car le port local `1024` est déjà occupé par le premier tunnel. Ce test n’a pas encore été rejoué dans le nouvel environnement.

### 7.4 Tester le port local et MariaDB

Sur Kali, pendant que le tunnel est ouvert :

```bash
nc -zv localhost 1024
```

`open` confirme que le port local du tunnel accepte une connexion. Pour vérifier MariaDB, ouvrir une session SSH Ubuntu séparée et lancer :

```bash
sudo mariadb
```

La commande locale `sudo mariadb` doit être exécutée sur le serveur Ubuntu, pas sur Kali ; elle ne teste pas le tunnel HTTP. Ces deux tests restent à refaire après l’installation des services et le rétablissement du réseau.

### 7.5 Tester HTTP à travers le tunnel

Sur Kali, dans un second terminal et pendant que le tunnel reste actif :

```bash
curl -I http://127.0.0.1:1024
```

Une réponse `HTTP/1.1 200 OK` d’Apache prouvera que la redirection de port fonctionne. Ce test n’a pas été réalisé après le redémarrage ; le résultat est **à confirmer**, pas annoncé comme réussi.

## 8. Difficultés et état de démonstration

- Les preuves Debian/macOS et les captures d’un autre étudiant ont été écartées ; le présent rapport concerne Kali et Ubuntu.
- La connexion Kali → Ubuntu par clé, l’état actif de SSH, le démarrage automatique et le port 22 ont été vérifiés avant le redémarrage.
- Après le redémarrage de l’environnement d’exécution, l’interface `vboxnet0` n’apparaissait plus ici et `ssh.group56.lab` ne se résolvait plus. Les tests dépendant de cette liaison sont laissés en attente.
- L’installation Apache/MariaDB a été lancée mais interrompue par ce redémarrage ; son état doit être contrôlé avant de continuer.
- La première connexion SSH exige de vérifier l’empreinte du serveur ; ne pas désactiver la vérification de clé d’hôte.

## 9. Conclusion

Le TP reprend bien le déroulement original et ses terminaux sont adaptés à Kali/Ubuntu. Les vérifications live déjà faites confirment OpenSSH actif, activé au démarrage, joignable sur le port 22 et accessible par clé. La connexion inverse et la partie tunnel vers Apache/MariaDB restent à rejouer après le retour du réseau du labo ; aucune réussite n’est revendiquée pour ces étapes.
