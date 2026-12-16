# Rapport TP — Remote Desktop Protocol (RDP)

**Cours :** Services Réseaux Avancés — L3 GLSI (DGI-ESP)  
**Année :** 2026-2027  
**Sujet :** Configuration et utilisation de RDP

> *Le sujet initial prévoit un serveur Windows. N’ayant pas de machine Windows dans mon environnement, j’ai réalisé la partie pratique avec une alternative Linux : **xRDP sur Ubuntu** (serveur) et **FreeRDP/Remmina** sur Kali (client).*

---

## 1. Objectif

Mettre en place et tester un accès distant graphique avec le protocole RDP.

## 2. Environnement utilisé

| Machine | Rôle | IP |
|---|---|---|
| Ubuntu `ubuntuu` (`vboxuser`) | Serveur RDP (xRDP) | 192.168.1.135 |
| Kali Linux (`cypher221`) | Client RDP | 192.168.1.220 |

Contrainte : pas de machine Windows Pro/Enterprise/Education disponible, donc pas de test du serveur RDP Windows natif.

## 3. Rappel de la procédure demandée (Windows)

Le sujet demandait normalement :
- activer le Bureau à distance sur Windows (Pro/Enterprise/Education) ;
- autoriser les utilisateurs et vérifier le pare-feu (règles RDP TCP/UDP-In) ;
- se connecter avec `mstsc` (client Windows) ;
- tester aussi depuis un client Linux (Remmina) ;
- option VirtualBox : activer l’affichage distant de la VM.

Cette procédure a été lue et adaptée à l’environnement disponible.

## 4. Mise en place de xRDP sur Ubuntu (serveur)

### 4.1 Installation des paquets

Commandes utilisées :

```bash
sudo apt update
sudo apt install -y xrdp xorgxrdp xfce4
```

Vérification :

```bash
dpkg -l xrdp xorgxrdp | grep ^ii
```

### 4.2 Configuration de la session

Pour lancer XFCE lors de la connexion RDP :

```bash
echo 'xfce4-session' > ~/.xsession
chmod +x ~/.xsession
cat ~/.xsession
```

### 4.3 Activation du service xRDP

```bash
sudo systemctl enable --now xrdp
sudo systemctl status xrdp --no-pager
sudo ss -ltnp | grep 3389
```

![Installation et service xRDP sur Ubuntu](../captures/rdp_01_ubuntu_xrdp.png)

**Explication :**
- `xrdp` et `xorgxrdp` sont installés.
- Le fichier `~/.xsession` contient `xfce4-session`.
- Le service `xrdp` est `active (running)`.
- Le serveur écoute sur le port **3389** (port RDP).

## 5. Test depuis Kali (client)

### 5.1 Vérification réseau et port RDP

Commandes :

```bash
ip -br a | head -5
nc -zv -w 2 192.168.1.135 3389
```

### 5.2 Commande de connexion RDP

Client utilisé : `xfreerdp` (FreeRDP).

```bash
xfreerdp /v:192.168.1.135 /u:vboxuser /cert:ignore +dynamic-resolution
```

Le mot de passe est saisi dans la fenêtre/invite du client (il n’est pas affiché dans le rapport).

![Test de connexion RDP depuis Kali](../captures/rdp_02_kali_test_connexion.png)

**Explication :**
- Kali peut joindre Ubuntu sur le réseau local.
- Le port 3389 est accessible (`ms-wbt-server` / RDP ouvert).
- La commande `xfreerdp` permet de lancer la connexion RDP vers le serveur Ubuntu.

### 5.3 Connexion réussie (session graphique)

La connexion RDP a bien été établie depuis Kali vers Ubuntu. Au premier essai j’ai eu un écran noir (session XFCE mal démarrée côté xRDP), puis j’ai corrigé le script `/etc/xrdp/startwm.sh` pour forcer une session X11/XFCE propre. Après reconnexion, la session s’ouvre.

![Session RDP réelle Kali vers Ubuntu](../captures/rdp_03_session_reelle.png)

## 6. Résultats

| Test | Résultat |
|---|---|
| Installation xRDP sur Ubuntu | OK |
| Service `xrdp` actif | OK |
| Port 3389 en écoute sur Ubuntu | OK |
| Port 3389 accessible depuis Kali | OK |
| Client RDP disponible sur Kali (`xfreerdp`) | OK |
| Connexion RDP avec authentification utilisateur | OK |
| Session graphique XFCE affichée via RDP | OK (après correction startwm) |

## 7. Limites / remarques

- Pas de machine Windows disponible, donc la partie Windows (RDP serveur natif, `mstsc` vers Windows, règles pare-feu Windows) n’a pas été exécutée pratiquement.
- L’alternative xRDP sur Ubuntu permet quand même de tester le protocole RDP avec les machines disponibles.
- Le mot de passe de session n’est pas stocké dans le rapport.

## 8. Conclusion

Le service RDP a été mis en place sur Ubuntu avec xRDP et vérifié côté serveur (service actif, port 3389) et côté client Kali (port joignable, client FreeRDP prêt). Sans machine Windows, cette solution permet de valider le fonctionnement de base d’un accès distant RDP.
