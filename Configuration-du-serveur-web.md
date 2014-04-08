### Pour Apache

Configuration de la Cakebox-light pour pouvoir y accéder depuis un sous-domaine. ex: cakebox.domaine.com

<b>Note :</b> Avant de modifier les fichiers Apache, il vous faut d'abord créer le sous-domaine. 
Soit par le panel de votre hébergeur, soit via bind. Ce tutoriel ne détaille pas la façon de créer un sous-domaine pour votre serveur. 

Si Apache n'est pas installé sur votre serveur :

    apt-get install apache2

Une fois l'installation d'Apache il vous suffit de lancer le script `apache.sh` disponible dans le dossier `scripts` de la Cakebox-light :

    ./apache.sh

***

#### Quelques infos sur les informations à fournir pendant l’exécution du script :

Nom du sous-domaine ?  _//rentrez ici l'adresse de votre sous-domaine cakebox.domain.com_

Quel est le chemin du répertoire d'installation de Cakebox ? _//le répertoire ou vous avez installé Cakebox-light. N'oubliez pas le "/" à la fin du chemin. Ex:  `/home/cakebox/`_

Quel est le chemin du répertoire de scan de Cakebox ? _//le répertoire que la Cakebox-light devra scanner pour lire vos films. Ex:  `/home/films/`_

Et voila, c'est fini !  Bon stream !

