# Configurations versionnées

Les fichiers ci-dessous sont des copies des configurations consignées dans les sorties de TP. Ils ne contiennent ni mot de passe ni clé privée.

- [`group56/`](group56/) : configurations Kea, BIND, TigerVNC et websockify de l’exercice de synthèse.
- [`dhcp-kea/kea-dhcp4.json`](dhcp-kea/kea-dhcp4.json) : configuration Kea du TP DHCP sur `192.168.10.0/24`.
- [`dns-polytech/`](dns-polytech/) : options et zones BIND du TP DNS `polytech.local`.

Ne pas présenter une configuration comme celle réellement utilisée si elle n’est pas confirmée sur la VM. Pour les TPs SSH, VNC et RDP, les rapports décrivent les changements effectués, mais le dépôt ne contient pas encore une copie vérifiée de chaque fichier système (`sshd_config`, `xstartup`, configuration xRDP). Il faut les relever sur la VM et les versionner avant de prétendre qu’ils sont archivés ; ne pas les reconstruire de mémoire.

## Préparation à la présentation

Pouvoir expliquer les directives principales, montrer où chaque fichier est installé et refaire les commandes de validation pendant la démonstration. Un résultat indiqué « à refaire » ou « non concluant » ne doit pas être annoncé comme réussi.
