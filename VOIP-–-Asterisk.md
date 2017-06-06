# Plan de numérotation
*  50 - Directeur01
*  90 - Mailbox
* 101 - Secrétaire01
* 201 - Ouvrier01
* 300 - Tous les comptables
* 301 - Comptable01
* 302 - Comptable02
* 401 - Commercial01
* 601 - Secrétaire BuzzToys

# Fonctionnement
Nous utilisons Asterisk comme PBX pour la VOIP.

Toute la configuration se trouve dans le dossier `asterisk/configFiles` du git.

Après modification des fichiers de configuration, il est nécessaire de recharger Asterisk. Cela peut se faire simplement grâce à la commande `docker-compose restart voip` qui permet de relancer le docker `voip` avec sa nouvelle configuration.

## Modification des utilisateurs SIP
Pour ajouter un utilisateurs SIP, il suffit d'ajouter les lignes suivantes au fichier `sip.conf`.

    [XXXX]                ; ID de l'utilisateur
    secret=azerty         ; Mot de passe de l'utilisateur
    callerid="Test"       ; Nom de l'utilisateur, tel que vu par les autres utilisateurs
    context=default       ; Groupe de l'utilisateur (voir plus bas)
    type=friend           ; L'utilisateur peut appeler et être appelé
    host=dynamic
    nat=yes
    mailbox=XXX           ; Mettre le numéro de l'utilisateur

Pour supprimer et/ou modifier des utilisateurs, dans ce même fichier, il faut rechercher l'ID de l'utilisateur dans et modifier/supprimer le bloc correspondant.

## Modification des groupes
Les contextes sont définis dans le fichier `extensions.conf`.

Les contextes sont définis entre `[` et `]`. Pensez à toujours inclure au moins le contexte `default`.