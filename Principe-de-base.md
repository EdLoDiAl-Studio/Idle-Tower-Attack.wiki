# Modèle du jeu
1. Principe :
* Jeu de Tower-defense où le joueur jouera le rôle de l'attaquant c'est-à-dire s'occupera des monstres.
2. Carte
* La carte sera générée selon un modèle et cela tous les 10 niveaux. Elle sera composée d'une zone de départ où les monstres du joueur apparaîtront, d'un chemin que suivront les monstres du joueur, d'un temple que les monstres devront atteindre afin de faire gagner de l'argent au joueur, d'une zone libre sur laquelle l'IA placera ses tours selon un modèle. (génération procédurale)
3. Monstre
* Le joueur devra choisir un certain nombre de monstre à mettre dans une vague parmi une liste afin de les envoyer sur la carte.
* La limite à la vague de monstre grandira en fonction du niveau du joueur.
* Les monstres auront différentes caractéristiques :
  * Un coût en gold.
  * Un nombre de PV.
  * Une vitesse de déplacement.
  * Une rentabilité(le nombre de gold qu'il rapporte en entrant dans le temple).
  * Un montant de dégât qu'ils infligeront au temple en l'atteignant.
  * Une capacité spéciale(Immunité à certaine tours, certains dégâts, le fait d'être unique, points faibles).
* Certaines de ces caractéristiques seront améliorables.
4. Tours
* Les tours seront disposées selon un modèle sur la carte.
* Au fil des niveaux, celles-ci seront de plus en plus puissante.
* Les tours disposeront des caractéristiques suivantes :
  * Nombre de dégâts par attaque.
  * Nombre d'attaques par seconde
  * Portée.
  * Capacité spéciale(ralentissement, dégât spéciale).
5. Gold
* Les golds seront gagnés en atteignant le temple situé "au bout de la carte".
* Elles serviront à acheter de nouveaux monstres, à les améliorer, etc...
6. Niveau
* Afin de terminer un niveau, il faut infliger un nombre de dégâts donnés au temple.
7. Echec
* Si tous les monstres de la vague meurent, le joueur est en échec. Ses bâtiments s'activent et il doit recommencer le niveau.
8. Bâtiments
* Au début d'une vague, les bâtiments du joueur s'activent. Ils apportent plusieurs effets positifs :
  * Gain de Gold
  * Amélioration des monstres (jusqu'au prochain niveau)
  * Malédiction sur les tours