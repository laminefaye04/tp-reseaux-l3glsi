# Compte rendu — Serveur DHCP Kea

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  

**Nom :** Mamadou Lamine Faye  
**Classe :** GLSI3B  
**Cours :** Services Réseaux Avancés — L3 GLSI  
**Date :** …  
**État :** procédure du support adaptée ; résultats et captures à relever pendant l'exécution.

> **Précaution réseau :** le pool DHCP du support (`192.168.10.100–192.168.10.200`) doit être utilisé dans un réseau VirtualBox isolé partagé uniquement par Ubuntu et Kali. Ne pas activer Kea sur l'interface reliée au réseau de la maison (`192.168.1.0/24`) : deux serveurs DHCP sur le même réseau peuvent distribuer des configurations contradictoires.

## 1. Objectif et topologie

Mettre en place Kea DHCPv4, configurer un pool et vérifier l'attribution automatique d'une adresse au client Kali.

| Machine | Interface de laboratoire | Adresse prévue |
|---|---|---|
| Ubuntu / Kea | interface VirtualBox isolée (à identifier) | `192.168.10.1/24` |
| Kali / client | même réseau isolé | adresse obtenue par DHCP (`192.168.10.100–200`) |

Dans VirtualBox, connecter une interface réseau dédiée de chaque VM au même réseau interne (par exemple `labnet`). Conserver l'interface existante pour la connexion normale. Sur Ubuntu, configurer `192.168.10.1/24` statiquement sur l'interface dédiée, puis relever son nom avec `ip -brief address`. **Ne pas recopier `enp0s3` aveuglément** : le nom du support peut différer.

## 2. Installation et identification de l'interface

Sur Ubuntu :

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server
kea-dhcp4 -V
ip -brief address
```

Noter l'interface connectée à `labnet` : `________________`. Vérifier que cette interface porte bien `192.168.10.1/24` avant de démarrer le service.

**Sortie observée / capture :** à compléter.

## 3. Sauvegarde et configuration

Sauvegarder le fichier fourni avant modification :

```bash
sudo cp -a /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
```

Dans `/etc/kea/kea-dhcp4.conf`, remplacer `INTERFACE_LAB` par le nom réel relevé à l'étape 2 :

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "INTERFACE_LAB" ] },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "192.168.10.1" },
          { "name": "domain-name", "data": "lab.local" }
        ]
      }
    ]
  }
}
```

Le DNS annoncé est l'Ubuntu du laboratoire (`192.168.10.1`), qui sera configuré dans le TP DNS. Le serveur n'annonce pas de passerelle par défaut, car un réseau interne isolé n'en possède pas.

## 4. Validation et démarrage

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl enable --now kea-dhcp4-server
sudo systemctl status kea-dhcp4-server --no-pager
sudo journalctl -u kea-dhcp4-server -n 30 --no-pager
```

**Résultat attendu :** test de configuration réussi et unité active. Si le service échoue, vérifier le nom d'interface, l'adresse de sous-réseau, la syntaxe JSON et les journaux avant toute autre action.

**Sortie observée / capture :** à compléter.

## 5. Test client et bail

Sur Kali, sélectionner l'interface connectée à `labnet` et demander une adresse par DHCP (adapter `IFACE_KALI`) :

```bash
ip -brief address
sudo dhclient -v IFACE_KALI
ip -brief address show dev IFACE_KALI
```

Vérifier côté Ubuntu :

```bash
sudo cat /var/lib/kea/kea-leases4.csv
```

**Résultat attendu :** Kali reçoit une adresse du pool `192.168.10.100–192.168.10.200` ; un bail correspondant apparaît dans le fichier CSV.  
**Adresse obtenue / capture :** à compléter.

## 6. Bilan

Kea attribue dynamiquement une adresse IP et fournit des options réseau au client via DHCPv4. Le cycle DORA est Discover, Offer, Request, Acknowledge. La base memfile persiste les baux dans un fichier CSV.

**Conclusion après réalisation :** à compléter avec l'adresse obtenue et les difficultés rencontrées.