#### Installation PHP5.4

Si votre version est inférieur à 5.4 ou que PHP n'est pas installé :

`nano /etc/apt/sources.list`

Ajouter cette ligne à la fin du fichier :

`deb http://packages.dotdeb.org/ squeeze-php54 all`

```
apt-get update
apt-get dist-upgrade
php -v
```

Vous devez obtenir : 

```
PHP 5.4.0 (cli) (built: Mar  7 2012 13:07:51)
Copyright (c) 1997-2012 The PHP Group
Zend Engine v2.4.0, Copyright (c) 1998-2012 Zend Technologies
```

Si vous rencontrer une erreur veuillez vous référer à ce lien [Source PHP5.4](http://memo-linux.com/installer-php-5-4-sur-debian-squeeze/)

- Installez curl ensuite :

```
aptitude install php5-curl
```

#### Installation Composer 

```
sudo apt-get install curl git
mkdir -p ~/software
cd ~/software
curl -s http://getcomposer.org/installer | php
ln -vs ~/software/composer.phar /usr/bin/composer
chmod +x composer.phar
```

#### Installation Node.js & npm

- Ubuntu

```
sudo apt-get install python-software-properties build-essential
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs npm
sudo npm install -g n
```
- Debian

```
sudo apt-get install python g++ make
wget -N http://nodejs.org/dist/node-latest.tar.gz
tar xzvf node-latest.tar.gz && cd node-v*
./configure
make
make install
npm install -g n
```

#### Installation Bower

```
sudo npm install -g bower
```