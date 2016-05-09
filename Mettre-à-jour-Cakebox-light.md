### Update Cakebox-Ligth

Go into your cakebox folder installation : 
```
git fetch --tags
git checkout -b $(git describe --tags $(git rev-list --tags --max-count=1))
composer self-update
composer update
bower update --allow-root
```