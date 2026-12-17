# Rapport TP — RDP (Remote Desktop Protocol)

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Cours :** Services Réseaux Avancés — L3 GLSI (DGI-ESP)  
**Année :** 2026-2027

**Configuration versionnée :** voir le [catalogue des configurations](../configs/README.md). La copie exacte de `/etc/xrdp/startwm.sh` utilisée pour corriger le démarrage n’est pas encore archivée.

## 1. Objectif

L’objectif du TP était de configurer et tester un accès distant graphique avec RDP.

## 2. Mon environnement

Le sujet demande normalement une machine Windows (Pro/Enterprise/Education) comme serveur RDP.  
Comme je n’ai pas de machine Windows sous la main, j’ai fait le TP avec une alternative sur Linux :

| Machine | Rôle | IP |
|---|---|---|
| Ubuntu (`ubuntuu`, utilisateur `vboxuser`) | Serveur RDP (`xrdp`) | 192.168.1.135 |
| Kali Linux (`cypher221`) | Client RDP (`xfreerdp`) | 192.168.1.220 |

## 3. Ce que demandait le sujet (rappel)

Le sujet prévoyait surtout :
- activer le Bureau à distance sur Windows ;
- vérifier les utilisateurs autorisés et le pare-feu Windows ;
- tester la connexion avec `mstsc` ;
- tester aussi depuis un client Linux (Remmina).

J’ai gardé la même logique, mais côté Linux avec xRDP.

## 4. Mise en place du serveur RDP sur Ubuntu (xRDP)

### 4.1 Installation

```bash
sudo apt update
sudo apt install -y xrdp xorgxrdp xfce4
```

Vérification :

```bash
dpkg -l xrdp xorgxrdp | grep ^ii
```

### 4.2 Configuration de la session

```bash
echo 'xfce4-session' > ~/.xsession
chmod +x ~/.xsession
cat ~/.xsession
```

### 4.3 Activation du service

```bash
sudo systemctl enable --now xrdp
sudo systemctl status xrdp --no-pager
sudo ss -ltnp | grep 3389
```

![Installation et service xRDP sur Ubuntu](../captures/rdp_01_ubuntu_xrdp.png)

**Ce qu’on voit :** les paquets sont installés, le service `xrdp` est actif, et le serveur écoute bien sur le port 3389.

## 5. Test depuis Kali

### 5.1 Vérification réseau / port

```bash
ip -br a | head -5
nc -zv -w 2 192.168.1.135 3389
```

### 5.2 Connexion avec FreeRDP

```bash
xfreerdp /v:192.168.1.135 /u:vboxuser /cert:ignore +dynamic-resolution
```

(Le mot de passe est saisi au moment de la connexion.)

![Test de connexion RDP depuis Kali](../captures/rdp_02_kali_test_connexion.png)

**Ce qu’on voit :** Kali atteint bien l’IP du serveur Ubuntu et le port 3389 est ouvert.

### 5.3 Session graphique

La connexion RDP s’établit bien. Au premier essai j’ai eu un écran noir (problème de lancement de session XFCE côté xRDP). J’ai corrigé le démarrage de session (`/etc/xrdp/startwm.sh`) pour forcer une session X11/XFCE propre, puis la reconnexion a fonctionné.

![Session RDP réelle Kali vers Ubuntu](../captures/rdp_03_session_reelle.png)

## 6. Résultats

| Test | Résultat |
|---|---|
| Installation xRDP sur Ubuntu | OK |
| Service `xrdp` actif | OK |
| Port 3389 en écoute | OK |
| Port 3389 accessible depuis Kali | OK |
| Client `xfreerdp` fonctionnel | OK |
| Connexion avec authentification | OK |
| Session graphique XFCE affichée | OK (après correction du démarrage de session) |

## 7. Remarques

- Je n’ai pas pu faire la partie Windows serveur (`mstsc` vers Windows, pare-feu Windows) car je n’avais pas de machine Windows.
- L’alternative xRDP sur Ubuntu/Kali permet quand même de valider le principe du protocole RDP.
- Les mots de passe ne sont pas affichés dans le rapport.

## 8. Conclusion

Le TP RDP a été réalisé en version Linux : xRDP est installé et actif sur Ubuntu, la connexion depuis Kali fonctionne, et la session graphique distante est accessible.
