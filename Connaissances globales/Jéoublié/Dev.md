# Bash 
## set -eux

Commande classique dans les scripts bash, souvent dans les Dockerfiles.

set = commande bash built-in, qui permet de spécifier comment interpréter l'exécution et les variables.
-e : exit immédiatement si erreur pendant l'exécution de la prochaine commande
-u : traite toute variable inconnue ou pas initialisée comme une erreur
-x  : *After expanding each simple command, **for** command, **case** command, **select** command, or arithmetic **for** command, display the expanded value of **PS4**, followed by the command and its expanded arguments or associated word list.* **Rien COMPRIS ! Pour le debugging ?**


# Docker
## Container user

Bonne pratique de créer un user non-root dans les containers. Chaque image doit, sauf exceptions, fonctionner par défaut avec un user avec le bon scope.

```Dockerfile
# Do root stuff

# Create user with his home (-s /bin/bash pour log avec bash au lieu de sh)
RUN useradd -m dockeruser
# Or create user in group
RUN groupadd dockergroup && useradd -m -g dockergroup dockeruser 

# Work in user home
WORKDIR /home/dockeruser
# Do non-root stuff as dockeruser
USER dockeruser
```

## Root dans un container

Si on a des soucis de permissions, 99% du temps ça se règle dans le Dockerfile. Mais parfois on veut root dans un container up pour tester un truc vite fait.

```shell
docker exec -it -u root container_id /bin/bash
```

