Il peut arriver d'être perdu dans l'installation, ou d'avoir fait une mauvaise manipulation, ou bien même d'avoir une erreur sans comprendre la provenance.
Ce guide va vous expliquer les démarches à faire pour résoudre dans un temps optimal tous vos bugs.

### 1- Les erreurs courantes

Voici une liste non exhaustive des problèmes généralement rencontrés sur Cakebox, elle est à compléter suivant les erreurs et leurs résolutions. 

**Type**: aucun css n'est affiché, vous accédez à l'url via le dossier `/public ` <br >
**Résolution**:

L'erreur provient sûrement de l'installation, vérifier bien que tous les prérequis sont installés et que l'installation s'est déroulée sans erreur.  


**Type**: `Erreur 404 (Not Found): GET api/directories/`, et vous accédez à l'url via le dossier `/public` <br >
**Résolution**:

Le problème vient d'Apache ou Nginx, vous devez toujours accéder à Cakebox sans voir le dossier /public dans l'url. Vérifier bien d'avoir configuré correctement Apache via le [script](https://github.com/Cakebox/Cakebox-light/tree/master/scripts) correspondant à votre version d'Apache. Pour ngnix se référer au [exemples de conf](https://github.com/Cakebox/Cakebox-light/tree/master/webconf-example)

**Type**: `API is unreachable on /api/file/info/` <br >
**Résolution**:

Vérifier votre fichier de [configuration](https://github.com/Cakebox/Cakebox-light/blob/master/config/default.php.dist), il manque surement un champs.

**Type**: `Erreur 500 ...` <br >
**Résolution**:

Souvent un problème de droit sur le dossier de scan. Si Apache n'a pas les droits de lire le dossier et sous dossier de scan, Cakebox sortira une erreur 500.

**Type**: Les archives ne se suppriment pas <br >
**Résolution**:

Encore une fois, souvent un problème de droit.

> Je pense avoir trouvé le problème mais je n'y arrive pas....

Essayer de trouver une [issue](https://github.com/Cakebox/Cakebox-light/issues) semblable à votre erreur, la réponse y est sûrement déjà !

###2- L'erreur est plus compliquée que cela, aidez moi !

Pas de panique, vous pouvez toujours créer une issue ! Il vous suffit juste de bien décrire votre problème et d'ajouter ces informations indispensable à votre post:

* la version de Cakebox utilisée
* le type de l'erreur
* description de l'erreur
* les message d'erreurs dans la console s'ils existent (voir section en dessous)
* Préciser si vous êtes passé par une installation manuelle ou automatique (scripts)
* Préciser les erreurs Apache s'il y en a. Notamment lors de l'installation des scripts concernant les alias ou sous-domaines
* Essayer d'utiliser un maximum [Gist](https://gist.github.com/) de Github si vous voulez partager des fichiers dans votre post

Au minimum les points 1,2,3 sont obligatoires !

Pour avoir les différents messages d'erreurs de Cakebox, il faut que vous affichiez la console de votre navigateur:

* Google Chrome: Afficher > Options pour les développeurs > Console JavaScript
* Firefox: Outils > Développeur web > Console web

 