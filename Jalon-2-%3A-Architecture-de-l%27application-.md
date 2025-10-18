# Architecture d'application
-----

CAILLOT Corentin<br>
CHBIHI Marwan<br>
HAUWEL Luc <br>
GROUPE 2

-----

Le projet est de créer un gobblet en .NET Maui sur Windows, pour cela nous avons tout d’abord fait des vues en Xaml puis codé le jeu en console avec du C# pour pouvoir par la suite les liés et ajouter de la persistance.

![](archi.png)

Comme on peut le voir sur l'architecture d'application ci-dessus, notre projet est héberger sur git, étant du .net nous avons : 
- une partie du code en C# qui contient les classes et leurs méthodes. Tout cela est  liée au test qui permet d’observer si le code est fonctionnel et une console pour les mises en situation
- une partie maui en XAML qui contient la partie visuelle de l’interface, soit les vues du jeu.
- nous avons aussi un drone et un sonar qui nous permet d'avoir une autre vision d'analyse sur notre code qui nous aide à gérer la performance de celui-ci
