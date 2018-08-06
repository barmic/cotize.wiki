# Mise en place de l'environnement front

## Docker node

On se crée les 2 commandes `node` et `npm` :

```sh
#!/bin/sh

sudo docker run -it --rm -v "$(pwd):/usr/src/app" -u "$UID:$GID" -p 3000:3000 node:8-alpine node "$@"
```

et

```sh
#!/bin/sh

sudo docker run -it --rm -v "$(pwd):/usr/src/app" -u "$UID:$GID" -p 3000:3000 node:8-alpine npm "$@"
```

Dans le dossier du projet un fichier `source` :

```sh
PATH="${PWD}/node_modules/.bin:${PATH}"
```