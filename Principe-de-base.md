# Modèle du jeu
1. Principe :
* Jeu de Tower-defense où le joueur jouera le rôle de l'attaquant c'est-à-dire s'occupera des monstres.
2. Carte
* La carte sera générer selon un modèle et cela tous les 10 niveaux. Elle sera composé d'une zone de départ où les monstres du joueur apparaîtront, d'un chemin que suivront les monstre du joueur, d'un temple que les monstres devront atteindre afin de faire gagner de l'argent au joueur, d'une zone libre sur laquelle l'IA placera ses tours selon un modèle.
3. Monstre
* Le joueur devra choisir un certain nombre de monstre à mettre dans une file parmi une liste afin de les envoyer sur la carte.
* La liste de monstre grandira en fonction du niveau du joueur.
* Les monstres auront différentes caractéristiques :
  * Un coût en gold
  * Un nombre de PV
  * Une vitesse de déplacement
  * Une rentabilité(le nombre de gold qu'il rapporte en entrant dans le temple)
  * Une capacité spéciale(Immunité à certaine tours, certains dégâts, le fait d'être unique, points faibles)
4. Tours
* Les tours seront disposées selon un modèle sur la carte.
* Au fil des niveaux, celles-ci seront de plus en plus puissante.
* Les tours disposeront des caractéristiques suivantes :
  * Nombre de dégâts par seconde
  * Portée
  * Capacité spéciale(ralentissement, dégât spéciale)
5. Gold
6. Niveau