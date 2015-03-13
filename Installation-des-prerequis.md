### Installation version PHP 5.4 ou supérieur

#### Installation automatique des prérequis + cakebox en prime ! :

Rendez vous à la racine de Cakebox et faite : 

```
wget https://raw.githubusercontent.com/Cakebox/Cakebox-light/master/cakebox.sh
chmod +x cakebox.sh
bash cakebox.sh install-full 
```

#### Installation manuelle des prérequis : 

Si votre version est inférieur à 5.4 ou que PHP n'est pas installé :

#####Ubuntu
	sudo add-apt-repository ppa:ondrej/php5
	sudo apt-get update
	sudo apt-get install php5

#####Debian 6.0
 
      nano /etc/apt/sources.list

Ajouter ces lignes à la fin du fichier :

       deb http://packages.dotdeb.org squeeze all
       deb-src http://packages.dotdeb.org squeeze all

#####Debian 7.0 wheezy

      nano /etc/apt/sources.list

Ajouter ces lignes à la fin du fichier :
				
      deb http://packages.dotdeb.org wheezy all
      deb-src http://packages.dotdeb.org wheezy all
				
#####Puis sous debian 6 et 7 : 

	wget http://www.dotdeb.org/dotdeb.gpg
	sudo apt-key add dotdeb.gpg
	sudo apt-get update
	sudo apt-get upgrade
	sudo apt-get install php5 php5-curl
		
Verifiez votre version PHP
			
       php -v
			

Vous devez obtenir : 

```
PHP 5.4.0 (cli) (built: Mar  7 2012 13:07:51)
Copyright (c) 1997-2012 The PHP Group
Zend Engine v2.4.0, Copyright (c) 1998-2012 Zend Technologies
```

Si vous rencontrez une erreur, veuillez vous référer à ce lien [Source PHP](http://www.dotdeb.org/instructions/)

***

#### Installation Composer 

```
sudo apt-get install curl git
cd /tmp
curl -sS http://getcomposer.org/installer | php
mv /tmp/composer.phar /usr/bin/composer
chmod +x /usr/bin/composer
```

***

#### Installation Node.js & npm

NodeJS et npm sont installés pour pourvoir utiliser Bower uniquement.

#####Ubuntu

     sudo apt-get install python-software-properties build-essential
     sudo add-apt-repository ppa:chris-lea/node.js
     sudo apt-get update
     sudo apt-get install nodejs npm

#####Debian

     sudo apt-get install python g++ make
     cd /tmp
     wget -N http://nodejs.org/dist/node-latest.tar.gz
     tar xzvf node-latest.tar.gz && cd node-v*
     ./configure
     make
     make install

***

#### Installation Bower

```
sudo npm install -g bower
```