# Diagramme de séquence

![](diagramme_de_sequence.png)

# Description




# Code
```
@startuml
actor Joueur
participant "GestionnaireDePartie" as GP
participant "GestionnaireDeTour" as GT
participant "Afficheur" as A
participant "Deplaceur" as D
participant "Plateau" as P
participant "Banc" as B
participant "VerificateurVictoire" as V
participant "Saisisseur" as S
participant "VerifCoup" as VC
participant "VerifCouleur" as VL

Joueur -> GP : JouerPartie(...)
GP -> GT : LancerTour(...)
GT -> A : AfficherPlateau(...)
A --> GT
GT -> A : AfficherBanc(...)
A --> GT
GT -> A : AfficherBanc(...)
A --> GT
GT -> A : Afficher(...)
A --> GT

alt JoueurCourant est un Bot
    GT -> S : SaisirAction(...)

    alt caseDep vient du banc
        S -> B : GetCase(...)
        B --> S
        S -> P : GetCase(...)
        P --> S
        S -> VC : VerifierCoupValideBanc(...)
        VC --> S
    else caseDep vient du plateau
        S -> P : GetCase(...)
        P --> S
        S -> P : GetCase(...)
        P --> S
        S -> VC : VerifierCoupValidePlateau(...)
        VC --> S
        S -> VL : VerifierCouleur(...)
        VL --> S
    end
    alt toutes les verif passent
        S --> GT
        GT -> D : Deplacer(...)
        D --> GT
    else le coup est invalide
        S -> S : SaisirAction(...)
    end
else JoueurCourant est un Humain
    GT -> S : SaisirAction(...)
    S -> S : SaisirInt(...)
    S -> S : SaisirInt(...)
    
    alt verif entree ok
        S -> VC : VerifierCoup(...)
        VC --> S
        S -> VL : VerifierCouleur(...)
        VL --> S
        alt tous les verif passent
            S --> GT
            GT -> D : Deplacer(...)
            D --> GT
        else le coup est invalide
            S -> A : Afficher(...)
            A --> S
            S -> S : SaisirAction(...) 
        end
    else depart/arrivee invalide
        S -> A : Afficher(...)
        A --> S
        S -> S : SaisirAction(...)
    end
end

GT -> V : VerifierVictoire(...)
V --> GT
alt victoire
    GT -> GP : PartieGagnee(...)
    GP -> V : VerifierVictoire(...)
    V --> GP
    GP -> A : AfficherVictoire(...)
    A --> GP
    GP -> Joueur : NbVictoire++
    Joueur --> GP
    GP -> A : Afficher(...)
    A --> GP
    GP -> GP : Rejouer?(...)
    alt "oui"
        GP -> P : Reset(...)
        P --> GP
        GP -> B : Reset(...)
        B --> GP
        GP -> Partie : Recommencer(...)
        Partie --> GP
    else "non"
        GP -> Partie : Finir(...)
        Partie --> GP
    end
end

GT -> GT : ChangerJoueur(...)
@enduml


```
