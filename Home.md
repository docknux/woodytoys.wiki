# Procédure de validation
Afin de voir quels conteneurs fonctionnent actuellement, utiliser la commande `docker ps`.

Afin de vérifier que les services fonctionnent bien comme prévu, voici une procédure par service.

## Sécurité
Vérifier que seuls les ports utilisés sont ouverts. Utiliser par exemple `nmap` depuis une machine extérieure ou `netstat` depuis le vps. Recommencer sur tous les VPS. (Une liste des ports utilisés se trouve en bas de cette page.

Essayer de se connecter par ssh via mot de passe. Constater que cela ne fonctionne pas.

## Services
### Site web publique
Se connecter au site web publique; soit par l'URL soit par l'adresse IP:PORT directement.

### Site web interne
Tenter de se connecter au site web publique depuis l'extérieur du réseau, constater que ça ne fonctionne pas; soit par l'URL soit par l'adresse IP:PORT directement. Réessayer depuis la machine de test interne; d'où ça doit être possible.

### Site web B2B
Se connecter au site web B2B; soit par l'URL soit par l'adresse IP:PORT directement. Effectuer une simple requête afin de tester également la base de données.

### Name Server
Si on a pu se connecter aux différents sites en utilisant l'URL plutôt que l'addresse IP:PORT, c'est que le Name Server fonctionne.

### Resolver DNS
Se connecter sur la machine de test interne. Vérifier que le DNS utilisé est bien celui de Woodytoys. Vérifier à l'aide de `dig`, par exemple, si l'on parvient bien à résoudre une url en utilisant notre résolver.

# Ports utilisés pour les différents services
- Reverse-proxy : 80
- NS : 53

Docker Swarm redirige automatiquement les requêtes vers le bon conteneur. L'adresse ip de n'importe quel permet d'accéder à n'importe quel service; Utiliser par exemple : 151.80.119.135.

Les ports suivants doivent être ouverts pour que docker Swarm fonctionne.
- Pour le Swarm
    - 2377 TCP
    - 7946 TCP/UDP
    - 4789 UDP
- Pour le routing mesh (redirections de n’importe quel node vers le bon node)
    - 7946 TCP/UDP
    - 4789 UDP