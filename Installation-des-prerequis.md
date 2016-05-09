### Installation version PHP 5.4 ou supérieur

If PHP < 5.4 or PHP not installed :

#####Ubuntu
	sudo add-apt-repository ppa:ondrej/php5
	sudo apt-get update
	sudo apt-get install php5

#####Debian 6.0
 
      nano /etc/apt/sources.list

Add those lignes at the end of the file:

       deb http://packages.dotdeb.org squeeze all
       deb-src http://packages.dotdeb.org squeeze all

#####Debian 7.0 wheezy

      nano /etc/apt/sources.list

Add those lignes at the end of the file:
				
      deb http://packages.dotdeb.org wheezy all
      deb-src http://packages.dotdeb.org wheezy all
				
#####On debian 6 et 7 : 

	wget http://www.dotdeb.org/dotdeb.gpg
	sudo apt-key add dotdeb.gpg
	sudo apt-get update
	sudo apt-get upgrade
	sudo apt-get install php5 php5-curl
		
Check your php version: 
			
       php -v
			

You need to add or better : 

```
PHP 5.4.0 (cli) (built: Mar  7 2012 13:07:51)
Copyright (c) 1997-2012 The PHP Group
Zend Engine v2.4.0, Copyright (c) 1998-2012 Zend Technologies
```

If you have some errors, go to [Source PHP](http://www.dotdeb.org/instructions/)

***

#### Install Composer 

```
sudo apt-get install curl git
cd /tmp
curl -sS http://getcomposer.org/installer | php
mv /tmp/composer.phar /usr/bin/composer
chmod +x /usr/bin/composer
```

***

#### Install Node.js & npm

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

#### Install Bower

```
sudo npm install -g bower
```