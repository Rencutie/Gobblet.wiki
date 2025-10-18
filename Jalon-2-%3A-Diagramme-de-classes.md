# Diagramme de classes

![](gobblet_diagramme_de_classes.png)

# Description

## Description des classes

### Classes du model

**Joueur** : Classe abstraite. Représente un joueur de la partie

**Humain** : Un Humain est un Joueur qui choisi lui-même l'action qu'il fait à chaque tour

**Bot** : Un bot est un Joueur qui choisi aléatoirement l'action qu'il fait à chaque tour

**Gobelet** : Le Gobelet représente une pièce du jeu qu'on peut déplacer sous certaines conditions

**Case** : Une Case est une pile remplie de Gobelets

**Banc** : Représente le banc d'un joueur, il est composé de Cases

**Plateau** : Représente le plateau de la partie, il est composé de Cases

**Deplaceur** : Classe permettant de déplacer un Gobelet d'une Case à une autre

**Partie** : Représente la partie qui est entrain de se jouer

**Gestionnaire de partie** : Permet de gérer tous les éléments relatifs à la Partie

**Verificateur Couleur** : Permet de vérifier si la couleur de la Case de départ que le joueur à sélectionné est bien de se couleur

**Verificateur Coup** : Permet de vérifier si un coup provenant du Banc ou du Plateau est valide ou non

**Verificateur Existance** : Permet de savoir si une Case à laquelle on essai d'accéder pour jouer existe ou non (aussi bien sur un Banc que sur le Plateau)

**Verificateur Nom** : Permet de savoir si le nom rentré lors de la création d'un Joueur est valide ou non

**Verificateur Victoire** : Permet de savoir si un des Joueurs a gagné après qu'un coup est était joué, ou si un Joueur est sur le point de gagné à partir d'une certaines position

### Classes de la console

**Afficheur** : Permet d'afficher différents éléments : le Plateau, un Banc, le menu, les Règles, ou encore le message de victoire d'un des Joueurs

**Gestionnaire de Tour** : Permet jouer un tour et donc de faire sélectionné aux deux Joueurs de la partie les actions qu'il souhaitent faire

**Saisisseur** : Permet de faire rentrer aux joueurs toutes les valeurs qu'il a besoin de rentré dans la console, que ce soit les pseudos ou les coups qu'ils souhaitent faire.


# Code
```
@startuml

class Partie {
  + EstFinie : bool

  + Finir(): void
  + Recommener() : void
  
}

class GestionnaireDePartie{
  + Victoire(Joueur joueur) : void
  + DemanderRejouer() : void
  + JoueurPartie() : void
  + LancerTour() : void
}

class Afficheur {
    + Afficher(msg: string): void
    + AfficherPlateau(plateau: ): void
    + AfficherBanc(banc: Banc): void
    + AfficherRegles() : void
    + AfficherMenu(): void
}

class Banc {
    + GetCase(position: int): void
}

class Bot {
}
 
class Case {
    + Depiler(): void
    + Empiler(gobelet: Gobelet): void
    + EstVide(): bool
    + PremierElem(): Gobelet
    + NbGobelet() : int
    + Clear() : void
}

class Deplaceur {
  +   Deplacer(caseDeb : Case, caseFin : Case): void
}

class GestionnaireDeTour  {
  
  + getJoueurCourant(): Joueur
  + getBancCourant() : Banc
  + ChangerJoueur(): void
  + JouerTour() : void
}
 
class Gobelet {
    +Taille: int
    +Couleur: bool
}

class Humain {
}

abstract class Joueur {
    private nom: string
    private nbVictoire: int
}

class Plateau {
    private Gobelets : List<List<Case>>
    + GetCase(posX: int, posY: int): void
    + Reset(): void
}

class Saisisseur {
    + SaisirInt(): int
    + SaisirStr(): string
    + SaisirAction(joueur : Joueur, plateau : Plateau, banc : Banc) : (int,int)
    + SaisirJoueur(nb : int, couleur : bool) : Joueur
}

class VerificateurCouleur {
  + VerifierCouleur(debut : Case, joueur : Joueur) : bool
}

class VerificateurCoup {
  +VerifierCoupValideBanc(plateau : Plateau, banc : Banc, caseDeb : Case, xFin : int, yFin : int) : bool
  +VerifierCoupValidePlateau(caseDeb : Case, caseFin : Case) : bool
}

class VerificateurExistance {
    +VerifierCaseExisteBanc(x : int) : bool
    +VerifierCaseExistePlateau(x : int, y : int) : bool
}

class VerificateurNom {
    +VerifierNomValide(nom : string) : bool
}

class VerificateurVictoire {
    +VerifierVictoireImminente(plateau : Plateau, joueur : Joueur, x : int, y : int) : bool
    +VerifierVictoire(plateau : Plateau, joueur : Joueur) : bool
    +VerifierLigne(plateau : Plateau, joueur : Joueur, numero : int) : bool
    +VerifierColone(plateau : Plateau, joueur : Joueur, numero : int) : bool
    +VerifierDiagonales(plateau : Plateau, joueur : Joueur) : bool
}










Partie o--> Joueur : +*Joueurs
Partie o--> Banc : +*Bancs
Partie o--> Plateau : +Plateau


Afficheur..>Plateau
Afficheur..>Banc

GestionnaireDeTour o--> Joueur : +*Joueurs
GestionnaireDeTour o--> Banc : +*Bancs
GestionnaireDeTour o--> Plateau : +Plateau

GestionnaireDePartie o--> Partie : +Partie

Plateau o--> Case : +*Cases

Banc o--> Case : +*Cases
Banc o--> Joueur : +Joueur

Case o--> Gobelet : +*Gobelets

Saisisseur ..> Joueur
Saisisseur ..> Plateau
Saisisseur ..> Banc


Humain --|> Joueur

Bot --|> Joueur

Deplaceur ..> Case

VerificateurCouleur ..> Case
VerificateurCouleur ..> Joueur

VerificateurCoup ..> Plateau
VerificateurCoup ..> Banc
VerificateurCoup ..> Case

VerificateurExistance ..> Case
VerificateurExistance ..> Plateau

VerificateurNom ..> Joueur

VerificateurVictoire ..> Plateau
VerificateurVictoire ..> Joueur
VerificateurVictoire ..> Case


@enduml

```