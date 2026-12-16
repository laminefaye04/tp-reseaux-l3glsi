# Compte rendu — Mise en place du protocole SSH

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Date de réalisation :** …  
**État :** procédure préparée ; manipulations à exécuter et résultats à relever sur les machines du TP.

> **Accès à la VM depuis cet environnement : non effectué.** La tentative SSH vers `192.168.1.135:22` a échoué avant l'authentification avec `socket: Operation not permitted`. Aucune configuration n'a été changée sur Ubuntu et aucune capture d'écran de la VM n'a pu être prise ici.

## 1. Objectif

Installer et démarrer un serveur SSH sur Ubuntu, s'y connecter depuis Kali, mettre en place l'authentification par clé et créer un tunnel SSH vers un service TCP (Web ou MariaDB).

## 2. Environnement

| Rôle | Machine | Adresse / compte |
|---|---|---|
| Serveur SSH | Ubuntu (VirtualBox) | `192.168.1.135`, utilisateur `vboxuser` |
| Client | Kali Linux | Adresse à relever avec `ip -brief address` |

Le mot de passe est omis de ce rapport. Le sujet donne des adresses et comptes d'exemple différents ; les commandes ci-dessous utilisent les informations de l'environnement fourni.

## 3. Installation du serveur SSH

Sur Ubuntu :

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
systemctl status ssh --no-pager
sudo ss -ltnp | grep ':22'
```

**Résultat attendu :** le service `ssh` est `active (running)` et un socket TCP écoute sur le port 22. Si UFW est actif, autoriser SSH avec `sudo ufw allow OpenSSH`, puis vérifier `sudo ufw status`.

**Résultat observé :** à compléter après exécution.  
**Preuve (capture ou sortie de commande) :** à insérer ici.

## 4. Connexion depuis Kali

Sur Kali :

```bash
ssh vboxuser@192.168.1.135
```

À la première connexion, vérifier l'empreinte de la clé d'hôte affichée puis répondre `yes` si elle correspond à la VM attendue. Saisir le mot de passe Ubuntu à l'invite (il ne s'affiche pas pendant la saisie). Dans la session distante, exécuter `hostname` et `whoami`, puis `exit`.

**Résultat attendu :** ouverture d'un shell sur Ubuntu ; `whoami` affiche `vboxuser`.  
**Résultat observé / preuve :** à compléter.

## 5. Authentification par clé publique

La clé doit être créée sur le **client Kali** et sa partie publique ajoutée au compte Ubuntu distant. Ne jamais copier la clé privée (`id_ed25519`) sur l'autre machine.

Sur Kali :

```bash
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/id_ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub vboxuser@192.168.1.135
ssh -i ~/.ssh/id_ed25519 vboxuser@192.168.1.135
```

On peut examiner la clé publique avec `cat ~/.ssh/id_ed25519.pub` ; elle n'est pas secrète. Une phrase secrète protège la clé privée au repos. Le sujet illustre un transfert de clé dans le sens serveur vers client ; pour une connexion sans mot de passe **du client vers le serveur**, c'est bien la clé publique du client qui doit se trouver dans `~/.ssh/authorized_keys` sur Ubuntu.

**Résultat attendu :** connexion réussie avec la clé (une phrase secrète peut être demandée si elle a été configurée).  
**Résultat observé / preuve :** à compléter.

## 6. Tunnel SSH vers un service Web

Un service Web doit d'abord écouter sur le port 80 d'Ubuntu. Si aucun serveur Web n'est installé, on peut utiliser Apache :

```bash
sudo apt install -y apache2
sudo systemctl enable --now apache2
curl -I http://127.0.0.1/
```

Depuis Kali, créer une redirection locale du port 1024 vers le port 80 local à Ubuntu :

```bash
ssh -N -L 1024:127.0.0.1:80 vboxuser@192.168.1.135
```

Laisser ce terminal ouvert et visiter `http://127.0.0.1:1024/` dans Kali. `-L` redirige le port local 1024 vers `127.0.0.1:80` vu depuis le serveur SSH ; `-N` n'ouvre pas de shell.

**Résultat attendu :** page par défaut d'Apache visible au travers du tunnel.  
**Résultat observé / preuve :** à compléter.

## 7. Tunnel SSH vers MariaDB (facultatif)

Sur Ubuntu :

```bash
sudo apt install -y mariadb-server
sudo systemctl enable --now mariadb
sudo ss -ltnp | grep ':3306'
```

Depuis Kali, dans un autre terminal :

```bash
ssh -N -L 3307:127.0.0.1:3306 vboxuser@192.168.1.135
```

Un client MariaDB sur Kali peut alors joindre `127.0.0.1:3307`, avec un compte MariaDB configuré séparément. Ne pas réutiliser le mot de passe de connexion Ubuntu comme mot de passe de base de données.

**Résultat attendu :** connexion au service via le port local 3307 tant que le tunnel reste ouvert.  
**Résultat observé / preuve :** à compléter.

## 8. Bilan

SSH fournit un canal chiffré pour l'administration distante et peut transporter d'autres connexions TCP au moyen d'une redirection de port. L'authentification par clé évite d'envoyer le mot de passe de compte à chaque connexion ; la clé privée reste sur Kali.

**Conclusion après réalisation :** à compléter avec les tests effectués, difficultés rencontrées et captures.