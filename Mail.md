Une grande partie des commandes pour la gestion de la configuraiton des mails se fait au travers d'un script disponible à [ce lien](https://github.com/tomav/docker-mailserver/wiki/Setup-docker-mailserver-using-the-script-setup.sh).

# Gestion des utilisateurs

## Ajout d'un utilisateur

Utiliser la commande `./setup.sh email add <email> <password>`

## Suppression d'un utilisateur

Utiliser la commande `./setup.sh email del <email> <password>`

## Modification d'un mot de passe

Utiliser la commande `./setup.sh email update <email> <password>`

## Affichage de la liste des utilisateurs courant

Utiliser la commande `./setup.sh email list`

# Gestion des alias

## Ajout d'un alias

Il suffit d'éditer le fichier `config/postfix-virtual.cf`, en ajoutant une ligne de ce type :

    # Alias to existing account
    alias1@domain.tld user1@domain.tld

    # Forward to external email address
    alias2@domain.tld external@gmail.com

## Suppression d'un alias

Il suffit d'éditer le fichier `config/postfix-virtual.cf` et de supprimer la ligne correspondante.

## Affichage de la liste des alias

Toute la liste des alias se trouvent dans le fichier `config/postfix-virtual.cf`.

# Debugging

## Voir les logs

Utiliser la commande `./setup.sh debug show-mail-logs`

## Voir la configuration d'un service

Utiliser la commande (pour dovecot par exemple) `./setup.sh debug login doveconf`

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

