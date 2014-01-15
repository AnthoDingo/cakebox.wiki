#### Comment installer Cakebox-light ?

**IMPORTANT** Assurez vous d'avoir bien installé tous les [packages](https://github.com/Cakebox/Cakebox-light/wiki/Installation-des-prerequis) nécessaire pour l'installation de CakeBox-light

**1 -** Depuis votre terminal exécuter les commandes suivantes :

```
cd /var/www/
git clone https://github.com/Cakebox/Cakebox-light.git cakebox
cd cakebox/
git checkout tags/latest
composer.phar install
bower install # (si vous êtes en root exécuter cette commande : bower install --allow-root #)
```

Cakebox est multiusers, mais le fichier de configuration par défaut se trouve a cet endroit : **app/config/default.php.dist**

Copier le contenu du fichier dans le fichier default.php

```
cp default.php.dist default.php
```

**2 -** Ajouter le répertoire contenant vos fichiers a scanner en modifiant cette ligne 

```
$app["cakebox.root"] = "/var/www/"; // Root directory Cakebox have to scan
```

Exemple : 

```
$app["cakebox.root"] = "/home/downloads";
```

Si vous dupliquez ce fichier et que vous le renommé avec le nom d'utilisateur de vos utilisateurs HTTP, le bon fichier de conf sera donc chargé pour tel utilisateur.

**3 -** Il ne reste plus qu'a configurer votre serveur web en vous inspirant des exemples présents dans le dépôt.

- Avec Apache 

```
apache2-vhost.conf.example
```

- Avec nginx

```
nginx-vhost.conf.example
```


**Attention**: /access/ est très important et ne peut être changé dans la configuration du serveur web sans modifications dans le code source de Cakebox !

**4 -** Pour accéder a votre CakeBox, si vous avez tous bien configuré, il vous suffit de tapez l'adresse **cakebox.yourdomain.com** dans votre navigateur.