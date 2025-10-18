# Diagramme de cas d'utilisation
-----

CAILLOT Corentin<br>
HAUWEL Luc<br>
Chbihi Marwan <br>
GROUPE 8

-----

## Schéma du diagramme

![](use_case_gobblet.png)
     
## Tableau d'utilisation

| Use Case 				    			 | Ouvrir la règle du jeu|
| -------------------------------------- | ------------------------|
| <strong>Objectif</strong>              | Consulter les règles du jeu Gobblet|
| <strong>Acteurs principaux</strong>	 | Joueurs 1 et 2 |
| <strong>Niveau</strong>				 | Sous-Fonction|
| <strong>Condition initiales</strong>	 | - Les joueurs ont démarré le jeu |
| <strong>Scénario d'utilisation</strong>| - Les joueurs ouvrent la page de règle <br>- La page de règle s'ouvre <br>-Les joueurs font défiler la page de règle <br>- La page défile <br>- Les joueurs ferment la page de règle <br>- La page se ferme |
| <strong>Condition de fin</strong>      | - Les joueurs retournent à l'écran d'accueil|


-----



| Use Case 				    			 | Ouvrir les paramètres du jeu|
| -------------------------------------- | ------------------------|
| <strong>Objectif</strong>              | Modifier les paramètres du jeu Gobblet|
| <strong>Acteurs principaux</strong>	 | Joueurs 1 et 2 |
| <strong>Niveau</strong>				 | Sous-Fonction|
| <strong>Condition initiales</strong>	 | - Les joueurs ont démarrer le jeu |
| <strong>Scénario d'utilisation</strong>| - Les joueurs ouvrent la page de paramètres <br>- La page de paramètres s'ouvre <br>-Les joueurs modifient les paramètres <br>- Les paramètres sont modifiés <br>- Les joueurs ferment la page de paramètres <br>- La page se ferme |
| <strong>Condition de fin</strong>      | - Les joueurs retournent à l'écran d'accueil|

-----

| Use Case 				    			 | Lancer une partie|
| -------------------------------------- | ------------------------|
| <strong>Objectif</strong>              | Démarrer une partie de Gobblet!|
| <strong>Acteurs principaux</strong>	 | Joueurs 1 et 2 |
| <strong>Niveau</strong>				 | Tache primaire|
| <strong>Condition initiales</strong>	 | - Les joueurs ont démarré le jeu |
| <strong>Scénario d'utilisation</strong>| - Les joueurs lancent une partie <br>- La page de choix de pseudos est affichée  <br>- Les joueurs entrent leurs pseudos et valident <br>- Le système vérifie pour chaque pseudo s'il est valide (si non cas d'arrêt (1)) et si oui s'il a déjà été utilisé. Si oui, alors il va reprendre les statistiques de ce pseudo et les mettre à jour pour cette partie. Si le pseudo n'existe toujours pas, alors le système crée des statistiques vides pour ce pseudo et les mettra à jour pour cette partie <br>- La page de jeu contenant le plateau est affichée |
| <strong>Scénario alternatif</strong>   | - (1) Si un des deux pseudos contient un caractère non autorisé, alors le système leur signale et réaffiche la page de choix des pseudos | 
| <strong>Condition de fin</strong>      | - La partie commence <br>- Les joueurs quittent le jeu |

-----

| Use Case 				    			 | Placer un gobelets depuis son banc |
| -------------------------------------- | ------------------------|
| <strong>Objectif</strong>              | Permettre au joueur dont c'est le tour de choisir un de ses gobelets se situant sur son banc  afin d'effectuer une action dessus |
| <strong>Acteurs principaux</strong>	 | Joueurs 1 et 2 |
| <strong>Niveau</strong>				 | Fonction primaire|
| <strong>Condition initiales</strong>	 | - Les joueurs ont démarré le jeu <br>- Les joueurs ont démarré une partie |
| <strong>Scénario d'utilisation</strong>| - Le joueur sélectionne un gobelet <br>- Le système vérifie si le gobelet appartient au joueur dont c'est le tour (si ce n'est pas le cas, cas d'arrêt (1)) <br>- Le joueur sélectionne la case sur laquelle il veut placer son gobelet <br>- Le système vérifie si cet emplacement est vide. Si la case n'est pas vide, le système vérifie si cette case permet de bloquer l'adversaire qui serait sur le point de gagner, et si oui si le gobelet à poser est plus grand que le gobelet déjà présent sur la case (si le gobelet est trop petit, cas d'arrêt (2), si la case est occupée mais que l'adversaire n'est pas sur le point de gagner, cas d'arrêt (3)) |
| <strong>Scénario alternatif</strong>   | - (1) Si le gobelet sélectionné n'appartient pas au jour dont c'est le tour, le système affiche un message d'erreur et le joueur doit rejouer son tour. | 
| <strong>Condition de fin</strong>      | - Le joueur place son gobelet depuis son banc <br>- Le joueur annule le choix du gobelet <br>- Les joueurs arrêtent la partie |

-----

| Use Case 				    			 | Sélectionner un de ses gobelets sur le plateau |
| -------------------------------------- | ------------------------|
| <strong>Objectif</strong>              | Permettre au joueur dont c'est le tour de choisir un de ses gobelets se situant sur le plateau afin d'effectuer une action dessus |
| <strong>Acteurs principaux</strong>	 | Joueurs 1 et 2 |
| <strong>Niveau</strong>				 | Fonction primaire|
| <strong>Condition initiales</strong>	 | - Les joueurs ont démarrer le jeu <br>- Les joueurs ont démarré une partie <br>- Les joueurs se sont identifiés <br>- C'est le tour du joueur dont le gobelet a été choisi |
| <strong>Scénario d'utilisation</strong>| - Les joueurs veulent faire une partie de Gobblet et démarre l'application<br>- Les joueurs démarrent une partie et s'identifient <br>- Ils arrivent sur la page de jeu <br>- Le joueur dont c'est le tour veut déplacer un gobelet se situant sur le plateau <br>- Le joueur choisi le gobelet qu'il souhaite jouer |
| <strong>Condition de fin</strong>      | - Le joueur déplace le gobelet qui était sur le plateau <br>- Le joueur annule le choix de son gobelet <br>- Les joueurs arrêtent la partie |


| Use Case 				    			 | Déplacer un gobelet depuis le plateau |
| -------------------------------------- | ------------------------|
| <strong>Objectif</strong>              | Permettre au joueur dont c'est le tour de déplacer un de ses gobelets qui se trouve sur le plateau à un autre endroit du plateau |
| <strong>Acteurs principaux</strong>	 | Joueurs 1 et 2 |
| <strong>Niveau</strong>				 | Fonction primaire|
| <strong>Condition initiales</strong>	 | - Les joueurs ont démarrer le jeu <br>- Les joueurs ont démarré une partie <br>- Les joueurs se sont identifiés <br>- Le joueur dont c'est le tour a choisi un de ses gobelets qui était sur le plateau <br>- Le joueur choisi une case du plateau|
| <strong>Scénario d'utilisation</strong>| - Les joueurs veulent faire une partie de Gobblet et démarre l'application<br>- Les joueurs démarrent une partie et s'identifient <br>- Ils arrivent sur la page de jeu <br>- Le joueur dont c'est le tour veut déplacer un gobelet se situant sur le plateau <br>- Le joueur choisi le gobelet qu'il souhaite jouer <br>- Le joueur choisi la case du plateau sur laquelle il souhaite déplacer son gobelet (sauf si cas d'arrêt (1) |
| <strong>Condition de fin</strong>      | - (1) Si le gobelet sur la case choisie est plus grand que le gobelet a déplacer, l'action échoue |
