### Quel lecteur choisir ?

Section importante, vous trouverez ici toutes les informations pour streamer vos vidéos. En effet quoi de plus frustrant que de devoir rapatrier la vidéo en ftp car le lecteur ne lit pas le format.

Dorénavant avec Cakebox-light, vous pouvez changer de lecteur à la volée et ainsi prendre le lecteur correspondant à vos besoins. Vous avez aussi la possibilité de choisir le lecteur par défaut pour la lecture de vos vidéos.

Il y a trois types de lecteur : 

* HTML5 -> **.mp4**, **.webm**, **.ogg** 
* [VLC Web Player](http://www.videolan.org/vlc/) -> **.mkv**, **.avi**, **.mov** ... [liste des formats disponibles](http://fr.wikipedia.org/wiki/VLC_media_player)
* [Divx Web Player](http://www.divx.com/fr/software/web-player) -> **.mkv**, **.DivX**, **.avi**, **.mov** **.mp4** + format **4K** 

#### HTML5

C'est le lecteur par défaut si vous n'avez ni VLC ni Divx Web Player installés sur votre ordinateur mais je le déconseille du fait de son design très pauvre et du peu de formats vidéos pris en compte.

**Ne prends pas les sous-titres.**

![](http://gyazo.com/59c18c9105243cd47135a9990a294d5c.png)

#### VLC

VLC est couramment installé sur un ordinateur, c'est donc un bon choix pour streamer  si l'extension VLC web player est installée. Le hic c'est le format avi qu'il ne lit pas et un design très très pauvre. 

**Prends en compte les sous-titres directement intégrés s'ils sont activés par défaut. Impossible de choisir entre différents sous-titres ou pistes audio.** 

![](http://gyazo.com/b72ac0500b9d1147004002757f71a71e.png)

#### Divx Web Player

Moins souvent installé sur un ordinateur mais si vous avez les droits pour le faire, n'hésitez pas. En plus du nombre de format qu'il lit, l'interface est très bien faite ! Vous pouvez choisir vos sous-titres et votre audio s'ils sont inclus dans le fichier audio (mkv bien souvent). 
Un autre avantage est de pouvoir mettre le lecteur en mode fenêtre en plus du mode plein écran.  

**Prends en compte les sous-titres directement intégrés. Possibilité de choisir vos sous-titres et votre audio selon ce qui est intégré à la vidéo**

![](http://i.gyazo.com/8a2325f1586ccdce6488d6ef8d48f0db.png)

Mode fenêtre : <br>
![](http://gyazo.com/205d24bb24b3accc13b2ee8fbf5506ca.png)

Choix des sous-titres & audio  <br>

| contrôles     | sous-titres   |
| ------------- |:-------------:|
| ![](http://gyazo.com/1f211001f00b5ef597c8ddfc41b9199f.png)       | ![](http://gyazo.com/cdadf62e57d95b9be43ab075728047a0.png)| $1600 |


### Choisir mon lecteur par défaut ?

Il faut se rendre dans le fichier `config/default.php`

Et choisir son lecteur via **$app["player.default_type"]** <br>
Exemple : `$app["player.default_type"] = "divx"` pour lancer la lecture via le lecteur divx web player.


### Lancement automatique de la vidéo ?

Vous pouvez choisir le lancement automatique de la vidéo via **$app["player.auto_play"]**, en mettant  'true' ou 'false'. 

### Changer de lecteur ?

Vous pouvez le lecteur très facilement en le sélectionnant sur la page de la vidéo. Cela changera le lecteur, mais remettra la vidéo au début. 

![](http://gyazo.com/52991de09176684bf2ce56617a2e9da3.png)