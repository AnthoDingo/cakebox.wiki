#### Installation version PHP 5.4 ou supérieur

Si votre version est inférieur à 5.4 ou que PHP n'est pas installé :

<dl>
  	<dt>Ubuntu</dt>
  	<dd>
		```
		sudo add-apt-repository ppa:ondrej/php5
		sudo apt-get update
		sudo apt-get install php5
		```
  	</dd>

  	<dt>Debian</dt>
	<dd>
		```
		nano /etc/apt/sources.list
		```
		<dl>
		  	<dt>Debian 6.0 squeeze</dt>
		  	<dd>Ajouter ces lignes à la fin du fichier :

				```
				deb http://packages.dotdeb.org squeeze all
				deb-src http://packages.dotdeb.org squeeze all
				deb http://packages.dotdeb.org squeeze-php54 all
				deb-src http://packages.dotdeb.org squeeze-php54 all
				```
			</dd>

  			<dt>Debian 7.0 wheezy</dt>
  			<dd>Ajouter ces lignes à la fin du fichier :
				```
				deb http://packages.dotdeb.org wheezy all
				deb-src http://packages.dotdeb.org wheezy all
				deb http://packages.dotdeb.org wheezy-php55 all
				deb-src http://packages.dotdeb.org wheezy-php55 all
				```
			</dd>
		</dl>

		Puis

		```
		wget http://www.dotdeb.org/dotdeb.gpg
		sudo apt-key add dotdeb.gpg
		sudo apt-get update
		sudo apt-get upgrade
		sudo apt-get install php5 php5-curl
		```
		
		<dt>Verifiez votre version PHP</dt>
		<dd>
			```
			php -v
			```

			Vous devez obtenir : 

```
PHP 5.4.0 (cli) (built: Mar  7 2012 13:07:51)
Copyright (c) 1997-2012 The PHP Group
Zend Engine v2.4.0, Copyright (c) 1998-2012 Zend Technologies
```
		</dd>
	</dd>
</dl>

Si vous rencontrer une erreur veuillez vous référer à ce lien [Source PHP](http://www.dotdeb.org/instructions/)

***

#### Installation Composer 

```
sudo apt-get install curl git
mkdir -p ~/software
cd ~/software
curl -s http://getcomposer.org/installer | php
ln -vs ~/software/composer.phar /usr/bin/composer
chmod +x composer.phar
```

***

#### Installation Node.js & npm

<dl>
  	<dt>Ubuntu</dt>
  	<dd>
```
sudo apt-get install python-software-properties build-essential
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs npm
sudo npm install -g n
```
  	</dd>

  	<dt>Debian</dt>
  	<dd>
```
sudo apt-get install python g++ make
wget -N http://nodejs.org/dist/node-latest.tar.gz
tar xzvf node-latest.tar.gz && cd node-v*
./configure
make
make install
npm install -g n
```
  	</dd>
</dl>

***

#### Installation Bower

```
sudo npm install -g bower
```