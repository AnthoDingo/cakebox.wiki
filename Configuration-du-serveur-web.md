### Pour Apache

Configuration de la Cakebox-light pour pouvoir y accéder depuis un sous-domaine. ex: cakebox.domaine.com ou avec un alias domaine.com/cakebox

La solution la plus propre est d'utiliser un sous-domaine qui vous permettra de bien différencier votre cakebox du reste de votre domaine.

<b>Note :</b> Si vous voulez utiliser un sous-domaine, il vous faut d'abord créer le sous-domaine. 
Soit par le panel de votre hébergeur, soit via bind. Ce tutoriel ne détaille pas la façon de créer un sous-domaine pour votre serveur. 

Si Apache n'est pas installé sur votre serveur :

    apt-get install apache2

Une fois l'installation d'Apache si vous voulez utiliser Cakebox-light avec un sous-domaine :

	chmod +x apache-subdomain
    ./apache-subdomain.sh

Avec un Alias :

	chmod +x apache-alias
    ./apache-alias.sh

**Pour ISPConfig:**

Ne pas créer de sous domaines dans ISPConfig, créé seulement un record dns de type A vers votre serveur.

Exemple pour sousdomain.domain.tld

    `sousdomain A ip-du-serv`

Lancer le script `apache-subdomain.sh`

Puis modifier le fichier `sousdomain.domain.tld` dans `/etc/apache2/sites-available/` en remplaçant la ligne :

    `NameVirtualHost ip:80`

Par l'IP correspondante.
***

#### Quelques infos sur les informations à fournir pendant l’exécution du script :

Nom du sous-domaine ?  _//rentrez ici l'adresse de votre sous-domaine cakebox.domain.com_

Quel est le chemin du répertoire d'installation de Cakebox ? _//le répertoire ou vous avez installé Cakebox-light.

Quel est le chemin du répertoire de scan de Cakebox ? _//le répertoire que la Cakebox-light devra scanner pour lire vos films. Ex:  `/home/films`_

Et voila, c'est fini !  Bon stream !