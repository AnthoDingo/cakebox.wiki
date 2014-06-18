### Comment installer Cakebox-light ?

**IMPORTANT** Assurez vous d'avoir bien installé tous les [packages](https://github.com/Cakebox/Cakebox-light/wiki/Installation-des-prerequis) nécessaire pour l'installation de CakeBox-light

#### Installation automatique :

+ Si vous avez installé les prérequis : 

Rendez vous à la racine de Cakebox et faite : 

```
bash cakebox.sh install-cakebox $(wget https://raw.githubusercontent.com/Cakebox/Cakebox-light/master/cakebox.sh)

```

+ Sinon faite une installation compléte :

```
bash cakebox.sh install-full $(wget https://raw.githubusercontent.com/Cakebox/Cakebox-light/master/cakebox.sh)

```

#### Installation manuelle : 

**1 -** Depuis votre terminal exécuter les commandes suivantes :

```
cd /var/www/
git clone https://github.com/Cakebox/Cakebox-light.git cakebox
cd cakebox/
$LASTEST=$(git describe --abbrev=0)
git checkout tags/$LASTEST
composer.phar install
bower install # (si vous êtes en root exécuter cette commande : bower install --allow-root #)
```

Cakebox est multiusers, mais le fichier de configuration par défaut se trouve a cet endroit : **config/default.php.dist**

Copier le contenu du fichier dans le fichier default.php

```
cp default.php.dist default.php
```

Pour gérer le mode multiuser, il faut créer un fichier de configuration pour chaque utilisateur HTTP dans le dossier **config/**
Le bon fichier de conf sera donc chargé pour tel utilisateur.

exemple :
```
config/user1.php
config/user2.php
```

**2 -** Ajouter le répertoire contenant vos fichiers a scanner en modifiant cette ligne 

```
$app["cakebox.root"] = "/var/www/"; // Root directory Cakebox have to scan
```

Exemple : 

```
$app["cakebox.root"] = "/home/downloads";
```



**3 -** Il ne reste plus qu'a configurer votre serveur web en vous inspirant des exemples présents dans le dépôt.

- Avec Apache 

```
apache2-vhost.conf.example
```

- Avec nginx

```
nginx-vhost.conf.example
```

Dans le dossier [script](https://github.com/Cakebox/Cakebox-light/tree/master/scripts) de Cakebox pour trouverez deux script d'installation automatique Apache pour :

* [sous-domaine](https://github.com/Cakebox/Cakebox-light/blob/master/scripts/apache-subdomain.sh)
* [Alias](https://github.com/Cakebox/Cakebox-light/blob/master/scripts/apache-alias.sh)


**Attention**: /access/ est très important et ne peut être changé dans la configuration du serveur web sans modifications dans le fichier de configuration de Cakebox ! (variable cakebox.access)

**4 -** Pour accéder a votre CakeBox, si vous avez tous bien configuré, il vous suffit de tapez l'adresse **cakebox.yourdomain.com** dans votre navigateur.