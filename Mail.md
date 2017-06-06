# Architecture et services utilisés

L'entièreté de l'architecture mail du projet est basée sur un fullstack docker disponible à [cette adresse](https://github.com/tomav/docker-mailserver). Cette image docker contient toute une liste de services et fonctionnalités pour configurer, personnaliser et sécuriser tout le trafic mail d'un utilisateur vers un autre.
Nous avons choisi un sous-ensemble de cette liste pour délivrer un fullstack mailserver cohérent et fonctionnel.

* Postfix pour l'envoi et la réception de mail via un serveur smtp;
* Amavis, [Postgrey](https://postgrey.schweikert.ch/), [Spamassasin](http://spamassassin.apache.org/) et [Clamav](https://www.clamav.net/) pour la protection contre les spams, virus, ... via un système de filtres;
* le support SSL/TLS via nos certificats Letsencrypt, openDKIM et SPF pour prouver la légitimité des mails envoyés depuis le serveur et ainsi réduire le spam. Pour plus d'informations, cliquez [ici](http://www.badsender.com/2014/01/13/delivrabilite-spf-dkim-dmarc/);
* Dovecot pour le serveur imap.

# Configuration

Une grande partie des commandes pour la gestion de la configuration des mails se fait au travers d'un script disponible à [ce lien](https://github.com/tomav/docker-mailserver/wiki/Setup-docker-mailserver-using-the-script-setup.sh). Ce script est aussi disponible dans le git dans le sous-dossier `mail/`. Celui-ci permet d'éviter de devoir rentrer des commandes assez longues pour directement configurer le serveur mail dans son container docker.

Par défaut, la configuration se situe dans le dossier `mail/config/` mais pour des questions de sécurité, les fichiers sensibles avec des mots de passes cryptés et les fichiers d'openDKIM sont ignorés par `git`.

Avant le premier démarrage du serveur, celui-ci demande deux configurations par défaut. D'une part, la configuration d'openDKIM et d'autre part la création d'au moins un utilisateur pour `postfix`. Une fois ceci fait, vous pouvez lancer le serveur mail via la commande `docker-compose up -d mail`.

## Configuration d'openDKIM et SPF

Il suffit de simplement suivre la page wiki suivante : [https://github.com/tomav/docker-mailserver/wiki/Configure-DKIM] en copiant le contenu de `mail.txt` dans `bind/configFiles/local-dns-soa/var/db.wt6.ephec-ti.be` et `bind/configFiles/extern-dns-soa/var/db.wt6.ephec-ti.be` à la place de la clé déjà existante.

Par défaut, les entrées SPF sont déjà présentes dans les fichiers de zone du Github mais pour plus d'informations, cliquez [ici](https://github.com/tomav/docker-mailserver/wiki/Configure-SPF)

## Gestion des utilisateurs

**Ajout d'un utilisateur**

Utiliser la commande `./setup.sh email add <email> <password>`

**Suppression d'un utilisateur**

Utiliser la commande `./setup.sh email del <email> <password>`

**Modification d'un mot de passe**

Utiliser la commande `./setup.sh email update <email> <password>`

**Affichage de la liste des utilisateurs courant**

Utiliser la commande `./setup.sh email list`

## Gestion des alias

**Ajout d'un alias**

Utiliser la commande `./setup.sh alias add <email> <recipient>`

**Suppression d'un alias**

Utiliser la commande `./setup.sh alias del <email> <recipient>`

**Affichage de la liste des alias**

Utiliser la commande `./setup.sh alias list`

## Debugging

**Voir les logs**

Utiliser la commande `./setup.sh debug show-mail-logs`

**Voir la configuration d'un service**

Utiliser la commande (pour dovecot par exemple) `./setup.sh debug login doveconf`

# FAQ

## Ou sont stockés les e-mails et les logs ?
Dans `/srv/docker/mail`.  

## Comment configurer les clients ?
Login = adresse e-mail complète.

    # imap
    username:           <user@wt6.ephec-ti.be>
    password:           <password>
    server:             <mail.wt6.ephec-ti.be>
    imap port:          993
    imap path prefix:   INBOX

    # smtp
    username:           <user@wt6.ephec-ti.be>
    password:           <password>
    server:             <mail.wt6.ephec-ti.be>
    smtp port:          587
