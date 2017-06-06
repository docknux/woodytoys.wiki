# Manipulation habituelles

- Pour voir l'état des conteneurs lancés ainsi que leur noms : `docker ps`
- Pour redémarrer un conteneur : `docker-compose restart <nom du conteneur>`
- Pour stopper ou démarrer un conteneur : `docker-compose [start,stop] <nom du conteneur>`
- Pour redémarrer tous les services : `docker-compose restart`
- Pour mettre à jour l'hôte (les paquets système sont mis à jour automatiquement, les autres non) : `sudo apt update && sudo apt upgrade`

Les logs des conteneurs sont accessible via `docker logs <nom du conteneur>`. Ils se trouvent également dans `/srv/docker/<nom du conteneur>` (ce sont des volumes docker).

# Mise à jour des conteneurs

## Différents moyens de configuration par image
- voip
  * volume docker (configuration asterisk)
  * recréer l'image
- squid
  * execution de commandes dans conteneur déjà lancé (création de comptes utilisateur)
  * recréer l'image
- bind
  * volume docker (fichiers de zone)
  * recréer l'image
- db
  * variables d'environnement (certains paramètres de la BDD)
  * volume docker (data de la bdd)
  * recréer l'image
- mail
  * variables d'environnement (activation/désactivation de sous services : anti-spam, anti-virus, etc.)
  * volume docker (data des mails)
  * execution de commandes dans un conteneur déjà lancé (création de comptes, etc.)
  * recréer l'image
- desktops
  * recréer l'image
- web
  * recréer l'image

### Volume Docker
Modifier les fichiers dans le dossier git voulu (voir le point 'Structure Git' plus bas). Ensuite, puller les changements dans le repertoire git `woodytoys/` de l'hôte.

Il ne reste plus qu'à redémarrer les conteneurs voulus.

### Exécution de commandes dans un conteneur déjà lancé
#### Squid
Depuis l'hôte, exécuter la commande `docker exec -it squid /bin/sh -c "htpasswd -b /etc/squid3/users <user> <password>"` afin de créer un nouvel utilisateur. (Depuis le LAN, c'est la seule manière d'accéder à l'extérieur.)

#### Mail
Depuis l'hôte, exécuter le script se trouvant dans le git : `woodytoys/mail/setup.sh`. Voir instructions à [[la page de notre wiki|Mail]].

### Variables d'environnement
Il faut modifier le fichier `docker-compose.yml` à la racine du git. Ensuite, puller les changements dans le repertoire git `woodytoys/` et redémarrer le conteneur voulu (voir 'Manipulations habituelles').

### Recréer l'image
Modifier le contenu du Dockerfile selon l'envie (ou pas nécessairement, si il faut simplement mettre à jour). Pusher les changements. Aller sur Docker Hub et lancer la création des images voulues. Une fois le build de l'image complet, lancer `docker-compose pull; docker-compose restart <nom du conteneur>`.

## Structure git
Le git se trouve à l'adresse : https://github.com/docknux/woodytoys

Chaque conteur a son dossier correspondant à la racine du git. Parfois, plusieurs conteneurs sont lancés à partir de la même image; dans le cas de bind, chaque conteneur a son sous dossier.

Le dossier `vps-config` contient plusieurs scripts utilisés pour configurer l'hôte, génération des certificats ssl, etc.

La racine contient un `README` expliquant rapidement le but du repo et comment préparer l'hôte afin de pouvoir lancer nos services.

La racine contient également le `docker-compose.yml` qui est détaille la configuration de tous les conteneurs pour docker.