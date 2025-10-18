# Diagramme de paquetage

![](gobblet_diagramme_de_paquetage.png)

# Description




# Code
```
@startuml

package Application {
}

package Vues {
  [Choix.xaml]
  [GameView.xaml]
  [MainPage.xaml]
  [Regles.xaml]
  [WinPage.xaml]
  [Parametres.cs]
}

package Model {
  package Evenements {
    [BancAfficheEventArgs.cs]
    [PlateauAfficheEventArgs.cs]
    [TexteAfficheEventArgs.cs]
    [PartieGagneeEventArgs.cs]
  }
  [Banc.cs]
  [Bot.cs]
  [Case.cs]
  [Deplaceur.cs]
  [Exceptions.cs]
  [GestionnaireDePartie.cs]
  [Gobelet.cs]
  [Humain.cs]
  [Joueur.cs]
  [Partie.cs]
  [Plateau.cs]
  [VerificateurCouleur.cs]
  [VerificateurCoup.cs]
  [VerificateurExistance.cs]
  [VerificateurNom.cs]
  [VerificateurVictoire.cs]
}

package UnitTests {

}

package Console {
  [Afficheur.cs]
  [GestionnaireDeTour.cs]
  [Saisisseur.cs]
  [Program.cs]
}


Application --> Vues : "Gère l'affichage"
Application --> Model : "Gère le model"
Application --> Console


UnitTests --> Model : "Teste"



@enduml



```