# TP SSH — Client Kali et serveur Ubuntu

**Étudiant :** Mamadou Lamine Faye<br>
**Classe :** GLSI3B<br>
**Client :** Kali Linux, `cypher221`, `192.168.56.100`<br>
**Serveur :** Ubuntu 26.04.1 LTS, `srv-web`, `192.168.56.20`<br>
**Date des tests repris dans ce rapport :** 17/12/2026

> Cette version reprend le TP SSH avec mon Kali et l’Ubuntu du labo. Elle remplace les anciens essais faits sur Debian/macOS et n’utilise pas les preuves de mon ami. Les commandes ont été exécutées dans cet environnement et leurs sorties sont conservées dans [`captures/ssh_kali_ubuntu_preuves.txt`](../captures/ssh_kali_ubuntu_preuves.txt). Les images de terminal sont des rendus lisibles de ces sorties, pas des captures photographiques du bureau.

## 1. SSH, en quelques mots

SSH permet à un **client** d’ouvrir une connexion chiffrée vers un **serveur**. Kali est le client ; Ubuntu lance le service serveur `sshd`. Par défaut, SSH utilise le port TCP `22`.

Dans ce TP, je vérifie successivement le réseau, le service sur Ubuntu, la connexion depuis Kali, l’authentification par clé et un tunnel SSH vers la page noVNC du serveur.

## 2. Vérifier le réseau de Kali

**Machine : Kali.**

```bash
ip -4 -br a show vboxnet0
```

Cette commande affiche brièvement l’adresse IPv4 de l’interface du labo. Kali doit être sur `192.168.56.0/24` ; l’adresse observée est `192.168.56.100/24`.

![Réseau de Kali](../captures/ssh_kali_ubuntu_01_kali_network.png)

## 3. Vérifier OpenSSH sur Ubuntu

### 3.1 Le paquet est installé

**Machine : Ubuntu `srv-web`.**

```bash
dpkg-query -W openssh-server
```

Cette commande affiche le paquet serveur OpenSSH et sa version. Elle vérifie l’installation ; elle ne l’installe pas. OpenSSH était déjà présent sur cette Ubuntu, donc je n’ai pas relancé une installation inutile.

![Paquet OpenSSH sur Ubuntu](../captures/ssh_kali_ubuntu_02_ubuntu_package.png)

### 3.2 Le service fonctionne

**Machine : Ubuntu `srv-web`.**

```bash
systemctl is-active ssh
```

`active` signifie que le serveur SSH est actuellement en marche.

![État actif du service SSH](../captures/ssh_kali_ubuntu_03_ubuntu_service.png)

### 3.3 Le service démarre après un redémarrage

**Machine : Ubuntu `srv-web`.**

```bash
sudo systemctl enable ssh
systemctl is-enabled ssh
```

`enable` configure le démarrage automatique ; `enabled` confirme ce réglage. Pendant la vérification, le service était actif mais pas encore activé au démarrage : je l’ai donc activé, puis contrôlé de nouveau. L’option `-n` visible dans la capture évite seulement qu’une commande automatisée attende un mot de passe ; dans un terminal normal, utilise la commande ci-dessus.

![Commande d’activation du service SSH](../captures/ssh_kali_ubuntu_04a_enable_action.png)

![Vérification du démarrage automatique](../captures/ssh_kali_ubuntu_04_ubuntu_enable.png)

### 3.4 Ubuntu écoute sur le port 22

**Machine : Ubuntu `srv-web`.**

```bash
ss -lnt | grep ':22 '
```

`ss` affiche les ports TCP en écoute. Les lignes `:22` confirment que le serveur attend des connexions SSH en IPv4 et en IPv6.

![Port 22 en écoute sur Ubuntu](../captures/ssh_kali_ubuntu_05_ubuntu_port.png)

La configuration SSH versionnée est [`configs/ssh-srv-web/sshd_config`](../configs/ssh-srv-web/sshd_config). La ligne `Include` peut charger des compléments dans `sshd_config.d` (ce dossier était vide pendant le contrôle). Les directives commentées gardent leur valeur par défaut ; le port par défaut d’OpenSSH est 22. Aucune clé privée ni aucun mot de passe n’est publié.

## 4. Vérifier l’accès depuis Kali

### 4.1 Tester seulement le port

**Machine : Kali.**

```bash
nc -zv -w 2 192.168.56.20 22
```

`nc` essaie d’ouvrir une connexion au port 22 pendant deux secondes au maximum. `open` signifie que le port est joignable. Ce test ne vérifie pas encore le nom d’utilisateur ni l’authentification.

![Port 22 joignable depuis Kali](../captures/ssh_kali_ubuntu_06_kali_port.png)

### 4.2 Ouvrir une connexion SSH et lancer une commande distante

**Machine : Kali.**

```bash
ssh -o BatchMode=yes vboxuser@ssh.group56.lab hostname
```

- `ssh` lance le client SSH ;
- `vboxuser` est le compte Ubuntu ;
- `ssh.group56.lab` est le nom DNS du serveur ;
- `hostname` est la commande exécutée sur Ubuntu ;
- `BatchMode=yes` empêche l’apparition d’une demande interactive de mot de passe.

La réponse `srv-web` montre que Kali s’est connecté et que la commande a bien été exécutée sur le serveur.

![Connexion SSH de Kali vers Ubuntu](../captures/ssh_kali_ubuntu_07_ssh_login.png)

### 4.3 Comprendre l’authentification par clé

Kali possédait déjà une clé Ed25519 et le serveur acceptait sa clé publique. Je n’ai donc pas généré une nouvelle paire pour ce test. La commande de diagnostic ci-dessous confirme la méthode utilisée : `publickey`.

```bash
ssh -v -o HostKeyAlias=ssh.group56.lab -o BatchMode=yes \
  vboxuser@192.168.56.20 true 2>&1 | grep 'Authenticated to'
```

La clé **privée** reste sur Kali ; seule la clé publique est autorisée sur Ubuntu. La capture ne montre ni le contenu de la clé ni son empreinte.

![Confirmation de l’authentification par clé publique](../captures/ssh_kali_ubuntu_08_publickey.png)

## 5. Créer un tunnel SSH vers noVNC

Le serveur websockify/noVNC est déjà installé sur Ubuntu et écoute sur `127.0.0.1:6080`. Le tunnel rend ce service accessible localement sur Kali, sans exposer directement le port noVNC au réseau.

**Machine : Kali.**

```bash
ssh -o HostKeyAlias=ssh.group56.lab -N \
  -L 16080:127.0.0.1:6080 vboxuser@192.168.56.20
```

- `-L` crée une redirection : le port `16080` de Kali mène au port `6080` sur Ubuntu ;
- `-N` garde le tunnel ouvert sans lancer de terminal distant ;
- `HostKeyAlias` demande à SSH de vérifier l’identité du serveur avec le nom déjà approuvé `ssh.group56.lab`. Cela conserve la vérification de clé d’hôte ; ce n’est pas une désactivation de sécurité.

La commande ne produit normalement pas de texte et le terminal reste occupé : c’est attendu. Il faut laisser ce terminal ouvert et faire le test suivant dans un second terminal.

![Ouverture du tunnel SSH](../captures/ssh_kali_ubuntu_09_tunnel.png)

## 6. Vérifier la page à travers le tunnel

**Machine : un second terminal Kali, pendant que le tunnel reste ouvert.**

```bash
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' \
  http://127.0.0.1:16080/vnc.html
```

`curl` demande la page à travers le port local `16080`. `HTTP 200` confirme que la page web noVNC répond au travers du tunnel SSH. Cela ne prouve pas encore la saisie du mot de passe VNC ni l’affichage de la session : ces deux points doivent être montrés dans le navigateur pendant la démonstration.

![Réponse HTTP de noVNC dans le tunnel](../captures/ssh_kali_ubuntu_10_http.png)

Après le test, fermer le tunnel avec **Ctrl+C** dans le premier terminal.

## 7. Résumé des résultats constatés

| Vérification | Résultat | Ce que cela prouve |
|---|---|---|
| Kali sur `vboxnet0` | `.100/24` | Le client est sur le réseau du labo |
| Paquet `openssh-server` sur Ubuntu | Installé | Le programme serveur est présent |
| Service SSH | `active` et `enabled` | Il tourne maintenant et démarrera au prochain démarrage |
| Port TCP 22 | À l’écoute et joignable | Le réseau permet de contacter SSH |
| Connexion Kali → Ubuntu | `srv-web` | L’authentification et la commande distante fonctionnent |
| Méthode d’authentification | `publickey` | Le serveur accepte la clé publique associée au client Kali |
| Tunnel vers noVNC | `HTTP 200` | La page répond à travers SSH ; l’ouverture graphique reste à démontrer dans le navigateur |

## 8. Présentation orale en une phrase

« Kali, à l’adresse `.100`, se connecte en SSH à l’Ubuntu `srv-web`, à l’adresse `.20`, sur le port 22. L’authentification se fait par clé publique. J’ai ensuite redirigé le port local `16080` vers le service noVNC `6080` d’Ubuntu au travers du tunnel SSH ; `curl` reçoit HTTP 200. »

Ce TP ne prétend plus tester la connexion Debian-vers-macOS de l’ancien document, ni l’installation d’Apache/MariaDB sur la machine d’un autre étudiant. Le test de tunnel retenu ici utilise le service noVNC déjà présent sur mon Ubuntu.
