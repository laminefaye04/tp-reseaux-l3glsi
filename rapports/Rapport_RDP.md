# Rapport TP — Remote Desktop Protocol (RDP)

**Cours :** Services Réseaux Avancés — L3 GLSI (DGI-ESP)  
**Année :** 2026-2027  
**Sujet :** Configuration et utilisation de RDP

> *Rapport rédigé en Markdown à partir du sujet de TP fourni (`TP RDP L3GLSI 2026 2027 (1).pdf`).*

---

## 1. Objectif

Configurer et utiliser RDP (Remote Desktop Protocol) pour accéder à un ordinateur Windows à distance de manière sécurisée.

## 2. Pré-requis (selon le sujet)

- Une machine Windows (version **Pro, Enterprise ou Education**) pour servir de serveur RDP.
- Une machine Windows ou Linux pour agir comme client RDP.
- Accès administrateur sur la machine serveur.

## 3. Environnement disponible (mon cas)

| Machine | Rôle possible | Remarque |
|---|---|---|
| Kali Linux | Client RDP | Disponible |
| Ubuntu (VirtualBox) | Serveur/client selon le scénario | Disponible (pas Windows) |
| Machine Windows Pro/Enterprise/Education | Serveur RDP (TP original) | **Non disponible** |

**Contrainte :** je n’ai pas de machine Windows. La partie “serveur RDP Windows” du TP ne peut donc pas être réalisée telle quelle dans cet environnement.

## 4. Procédure du TP (Windows serveur + client)

### Partie 1 — Activer le Bureau à distance sur le serveur Windows

1. **Vérifier la version de Windows**
   - `Paramètres > Système > Informations système`
   - Vérifier que la version est Pro/Enterprise/Education (Windows Home ne supporte pas RDP serveur).

2. **Activer le Bureau à distance**
   - `Paramètres > Système > Bureau à distance`
   - Activer **Activer le Bureau à distance** et confirmer.
   - Noter l’adresse IP / nom de l’ordinateur (ex. `192.168.1.167`).

3. **Configurer l’accès des utilisateurs**
   - Par défaut, les administrateurs peuvent se connecter.
   - `Sélectionner les utilisateurs pouvant utiliser le Bureau à distance` > `Ajouter` > saisir le nom d’utilisateur.

4. **Vérifier le pare-feu Windows Defender**
   - Ouvrir `Pare-feu Windows Defender avec sécurité avancée`.
   - Vérifier que les règles **Bureau à distance (TCP-In)** et **Bureau à distance (UDP-In)** sont activées.

### Partie 2 — Connexion au serveur RDP depuis un client Windows

1. Ouvrir **Connexion Bureau à distance** (`mstsc`).
2. Saisir l’IP/nom du serveur dans le champ **Ordinateur** puis **Se connecter**.
3. Entrer les identifiants d’un compte autorisé.
4. Options utiles :
   - **Affichage** : résolution / profondeur couleur.
   - **Ressources locales** : son, presse-papiers, lecteurs locaux (transfert de fichiers).
   - **Expérience** : qualité selon la bande passante.
5. Une fois connecté, prendre le contrôle du bureau distant et tester l’accès aux applications/fichiers.

### Partie 3 — Connexion au serveur RDP depuis un client Linux

1. **Installer un client RDP (Remmina/FreeRDP) sur Ubuntu/Debian :**
   ```bash
   sudo apt update
   sudo apt install remmina remmina-plugin-rdp
   ```
2. Ouvrir Remmina > **Nouvelle connexion**.
   - Protocole : **RDP – Remote Desktop Protocol**
   - Serveur : IP/nom de la machine Windows
   - Utilisateur / mot de passe : compte autorisé
   - Enregistrer et se connecter.
3. Tester la connexion et ajuster les options d’affichage/qualité.

### Partie 4 — RDP via VirtualBox (accès distant à une VM)

1. Dans VirtualBox, ouvrir les paramètres de la VM > **Affichage / Bureau à distance**.
2. Activer le serveur d’affichage à distance (VRDP/RDP selon version/extension pack) et renseigner le port/adresse.
3. Démarrer la VM.
4. Depuis une machine cliente Windows, utiliser `mstsc` avec l’adresse IP de la machine hôte et le port configuré.
5. Vérifier l’accès distant au bureau de la VM.

## 5. Solution alternative possible sans machine Windows (à réaliser si demandé)

Comme je n’ai pas de Windows, une alternative réaliste en labo est d’utiliser **xrdp** sur Ubuntu (serveur RDP) et de se connecter depuis Kali (client RDP).

### Option A — Ubuntu comme serveur RDP (xrdp), Kali comme client

**Sur Ubuntu :**
```bash
sudo apt update
sudo apt install -y xrdp xfce4
sudo systemctl enable --now xrdp
sudo systemctl status xrdp --no-pager
sudo ss -ltnp | grep 3389
```

**Sur Kali (client) :**
```bash
sudo apt install -y remmina remmina-plugin-rdp freerdp3-x11
# ou connexion directe :
xfreerdp /v:192.168.1.135 /u:vboxuser /dynamic-resolution
```

Puis tester l’ouverture de session graphique et faire des captures.

> Cette option permet de valider le protocole RDP de bout en bout avec les machines disponibles (Kali + Ubuntu), même sans Windows.

## 6. État de réalisation

- [x] Sujet RDP converti/structuré en Markdown.
- [ ] Partie Windows serveur (activation RDP, pare-feu, utilisateurs) — **non réalisée** (pas de machine Windows).
- [ ] Connexion client Windows -> Windows — **non réalisée**.
- [ ] Connexion client Linux -> Windows — **non réalisée**.
- [ ] Alternative xrdp Ubuntu <- Kali — **possible**, non exécutée tant que ce n’est pas confirmé.

## 7. Conclusion

Le TP RDP ne peut pas être réalisé complètement sans une machine Windows (Pro/Enterprise/Education) comme serveur. En revanche, la procédure peut être préparée et une alternative équivalente peut être faite avec **xrdp sur Ubuntu** et un client RDP sur Kali pour produire des preuves réelles de connexion RDP.
