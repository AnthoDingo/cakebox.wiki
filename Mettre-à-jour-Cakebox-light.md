### Mettre à jour Cakebox-light

Deux solutions : 

* Automatiquement : 

Dans votre dossier Cakebox, lancer simplement la commande 
```
rm cakebox.sh //supprimer l'ancien script de mise à jour
bash cakebox.sh update $(wget https://raw.githubusercontent.com/Cakebox/Cakebox-light/master/cakebox.sh)
```
* Manuellement :

```
git fetch --tags
git checkout -b $(git describe --tags $(git rev-list --tags --max-count=1))
composer self-update
composer update
bower update --allow-root
```