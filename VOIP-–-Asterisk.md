# Fonctionnement
Nous utilisons Asterisk comme PBX pour la VOIP.

Toute la configuration se trouve dans le dossier `asterisk/asteriskConf` du git.

## Ajout d'utilisateurs
Pour ajouter des utilisateurs, il faut ajouter les lignes suivantes au fichier `sip.conf`.

    [102]  ;Numéro de l'utilisateur
    secret=azerty   ;Mot de passe de l'utilisateur
    callerid="102 Test"     ;Nom de l'utilisateur, tel que vu par les autres utilisateurs
    context=default ;Groupe de l'utilisateur (voir plus bas)
    type=friend     ;L'utilisateur peut appeler et être appelé
    host=dynamic
    nat=yes
    mailbox=102    ;Remettre le numéro de l'utilisateur

## Ajout de groupes
Les contextes sont définis dans le fichier `extensions.conf`.

Les contextes sont définis entre `[` et `]`. Pensez à toujours inclure au moins le contexte `default`.