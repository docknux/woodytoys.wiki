# Fonctionnement
Chaque site web (www, intranet, et b2b) tourne dans son propre conteneur. Les 3 sites sont donc indépendant les un des autres.

Chaque conteneur contient tout ce qui est nécéssaire au site web; y compris les fichiers HTML.

## Mise à jour du contenu des sites web
Afin de mettre à jour le contenu, il est nécéssaire de recréer l'image docker.

Après avoir modifié le contenu du dossier `public_html` du site web voulu dans dans le repertoire Git, recréez l'image docker et mettez-la en production selon la procédure expliquée à la page maintenance.

## Connectivité
Les sites web publiques ne sont accessible que via un reverse proxy tournant dans le conteneur `apache-proxy` pour des raisons de sécurité. Le site web intranet n'est disponible que dans le LAN (sans reverse proxy).