### How to install Cakebox-light ?

**IMPORTANT** Be sure you have already all the [packages](https://github.com/Cakebox/Cakebox-light/wiki/Installation-des-prerequis) required for installation of CakeBox-light

**1 -** SSH into you serveur then:

```
cd /var/www/
git clone https://github.com/Cakebox/Cakebox-light.git cakebox
cd cakebox/
git checkout -b $(git describe --tags $(git rev-list --tags --max-count=1))
composer install
bower install # (si vous êtes en root exécuter cette commande : bower install --allow-root #)
```

UPDATE[Cakebox est multiusers]UPDATE

Copy the file default.php.dist into default.php on the same folder

```
cp default.php.dist default.php
```

**2 -** Add scan folder to Cakebox-ligth

```
$app["cakebox.root"] = "/var/www/"; // Root directory Cakebox have to scan
```

Example : 

```
$app["cakebox.root"] = "/home/downloads";
```



**3 -** Configure Apache or Nginx

- Avec Apache 

```
apache2-vhost.conf.example
```

- Avec nginx

```
nginx-vhost.conf.example
```

On the folder [script](https://github.com/Cakebox/Cakebox-light/tree/master/scripts) of Cakebox you can find script to install a subdomain or an alias:

* [sous-domaine](https://github.com/Cakebox/cakebox/blob/master/scripts/apache/apache2-subdomain.sh)
* [Alias](https://github.com/Cakebox/Cakebox-light/blob/master/scripts/apache/apache2-alias.sh)


**Attention**: never remove `/access/`, this will break cakebox-ligth

**4 -** Then access to your Cakebox-ligth !