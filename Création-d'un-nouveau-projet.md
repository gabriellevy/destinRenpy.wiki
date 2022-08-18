Créer le projet renpy.

Copier le dossier 'abs' du projet destinRenpyAbs vers le dossier 'game'.

Copier le dossier "chapitres" d'un autre projet en gardant seulement
- naissance.rpy (qu'il faudra éditer pour correspondre au perso du nouveau projet)
- et probablement le dossier "classes" avec un fichier rpy qui décrire les caracs du perso principal

Copier le dossier 'evts_generaux' et garder le fichier rien.rpy (sauf si il n'y a aucun événement vide prévu, mais bon c'est toujours un bon modèle à prendre même pour d'autres types d'événements généraux).

Copier le dossier 'spe' 
- presque toujours nécessaire : copier le fichier situation pour en avoir un spécifique 
- le reste est plus spécifique (cultures spécifiques, déclencheurs spécifiques...)

Copier 'globalFunction.rpy'

 * Dans **'abs/interface.rpy'** prendre pour modèle 'screen valeurs_traits():' si vous voulez créer une interface d'affichage de caracs. L'utiliser en ajoutant **show screen valeurs_traits**

Copier et adapter 'script.rpy'

### Images de base
Changer : 
 * gui/main_menu.png
 * gui/game_menu.png
