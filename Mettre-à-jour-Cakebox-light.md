### Mettre à jour Cakebox-light

Deux solutions : 

* Automatiquement : 

Dans votre dossier Cakebox, lancer simplement la commande `cakebox.sh update`

* Manuellement :

```
git fetch --tags
git checkout -b $(git describe --tags $(git rev-list --tags --max-count=1))
composer self-update
composer update
bower update --allow-root
```