### Mettre à jour Cakebox-light

Deux solutions : 

* Automatiquement : 

Dans votre dossier Cakebox, lancer simplement la commande `cakebox.sh update`

* Manuellement :

```
git fetch --tags
LASTEST=$(git describe --abbrev=0)
git checkout tags/$LASTEST
composer self-update
composer update
bower update --allow-root
```