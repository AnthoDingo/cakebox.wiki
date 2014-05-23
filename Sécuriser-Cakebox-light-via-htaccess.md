### Sécuriser Cakebox-light via htaccess

Sans demande de mot de passe, tout le monde peut accéder à votre cakebox, il est donc important de lui apporter une demande authentification ! 

* **Apache**

`a2enmod auth_basic`

Puis créer un fichier .htaccess à la racine de cakebox

```
AuthName "Page d'administration protégée"
AuthType Basic`
AuthUserFile "chemin_cakebox/cakebox/.htpasswd"
Require valid-user
```

Créer un fichier `.htpasswd` 

Allez à cette adresse puis entrer un nom d'utilisateur et un mot de passe puis générer le fichier http://www.htaccesstools.com/htpasswd-generator/

Copier le contenu du fichier générer un fichier .htpasswd ( attention au chemin chemin_cakebox/cakebox/.htpasswd )

```
nano .htpasswd
#copier la ligne généré et enregistré
```

Aller sur votre domaine cakebox, une authentification est désormais demandé ! 

