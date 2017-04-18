# Gestion des utilisateurs

Toute la gestion des utilisateurs se fait au travers d'un script disponible à [ce lien](https://github.com/tomav/docker-mailserver/wiki/Setup-docker-mailserver-using-the-script-setup.sh).

## Ajout d'un utilisateur

Utiliser la commande `./setup.sh email add <email> <password>`

## Suppression d'un utilisateur

Utiliser la commande `./setup.sh email del <email> <password>`

## Modification d'un mot de passe

Utiliser la commande `./setup.sh email update <email> <password>`

## Affichage de la liste des utilisateurs courant

Utiliser la commande `./setup.sh email list`


# FAQ

## Ou sont stockés les e-mails
Dans `/var/mail/${domain}/${username}`.  

## Comment configurer les clients ?
Login = adresse e-mail complète.

    # imap
    username:           <user1@wt6.ephec-ti.be>
    password:           <mypassword>
    server:             <mail.wt6.ephec-ti.be>
    imap port:          143
    imap path prefix:   INBOX

    # smtp
    smtp port:          25
    username:           <user1@wt6.ephec-ti.be>
    password:           <mypassword>

