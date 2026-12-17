# Configurations versionnées

Les fichiers ci-dessous sont des copies des configurations consignées dans les sorties de TP. Ils ne contiennent ni mot de passe ni clé privée.

- [`group56/`](group56/) : configurations Kea, BIND, TigerVNC et websockify de l’exercice de synthèse.
- [`ssh-srv-web/sshd_config`](ssh-srv-web/sshd_config) : snapshot du fichier SSH actif sur Ubuntu `srv-web` pendant le TP SSH Kali/Ubuntu ; aucun fichier de clé privée n’est inclus.
- [`dhcp-kea/kea-dhcp4.json`](dhcp-kea/kea-dhcp4.json) : configuration Kea du TP DHCP sur `192.168.10.0/24`.
- [`dns-polytech/`](dns-polytech/) : options et zones BIND du TP DNS `polytech.local`.

Le dossier `/etc/ssh/sshd_config.d/` de `srv-web` était vide lors de la vérification. Les fichiers VNC (`xstartup`) et xRDP (`startwm.sh`) des anciens TPs ne sont pas encore archivés : ne pas les reconstruire de mémoire ni prétendre qu’ils sont versionnés.

## Préparation à la présentation

Pouvoir expliquer les directives principales, montrer où chaque fichier est installé et refaire les commandes de validation pendant la démonstration. Un résultat indiqué « à refaire » ou « non concluant » ne doit pas être annoncé comme réussi.
