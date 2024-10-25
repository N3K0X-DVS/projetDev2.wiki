# Présentation du diagramme UML

## Carte : 
La classe Carte représente chaque fiche de révision, avec un texte et une image. Elle inclut des méthodes pour modifier le contenu de la carte. Une carte est toujours créée par un Utilisateur, et peut être révisée via le SystemeDeRevisions. Les cartes sont également associées à un Theme, facilitant le regroupement par sujet.

## Theme : 
Cette classe gère un ensemble de cartes, permettant à l’utilisateur de classer et regrouper les fiches par thématique. Chaque Theme contient plusieurs Carte (association de composition), soulignant que les cartes appartiennent pleinement au thème choisi.

## Statistiques : 
La classe Statistiques suit les performances de l’utilisateur en comptabilisant les cartes connues et inconnues. Elle est liée au SystemeDeRevisions, qui met à jour les statistiques en fonction des révisions effectuées. Les statistiques influencent aussi l’obtention des badges.

## Badge : 
Le système de révisions débloque des badges en fonction des performances de l'utilisateur. Ces récompenses sont destinées à motiver l'utilisateur en ajoutant une motivation de réviser pour débloquer ces badges.

## Utilisateur : 
La classe Utilisateur représente l'utilisateur principal du jeu, avec des méthodes pour créer et réviser les cartes. L'utilisateur possède ses propres statistiques et peut débloquer des badges, ce qui lui permet de suivre sa progression et d'être récompensé pour ses efforts.

## SystemeDeRevisions : 
Cette classe gère l'ensemble du processus de révision en classant les cartes comme connues ou inconnues, en fonction des réponses de l'utilisateur. Elle inclut des méthodes pour proposer des défis et des révisions par thèmes.

# Schéma du Diagramme : 

![image](https://github.com/user-attachments/assets/80d618bd-34e1-4b26-9082-bcc94195d8b2)


### Code des classes : 

classDiagram
    class Carte {
        -texte: str
        -image: str
        +modifierTexte(nouveauTexte: str)
        +modifierImage(nouvelleImage: str)
    }

    class Theme {
        -nom: str
        -cartes: List~Carte~
        +ajouterCarte(carte: Carte)
        +supprimerCarte(carte: Carte)
        +getCartes(): List~Carte~
    }

    class Statistiques {
        -totCartesConnues: int
        -totCartesInconnues: int
        +majStatistiques(connue: boolean)
        +afficherStats()
    }

    class Badge {
        -nom: str
        -description: str
        +debloquer()
    }

    class Utilisateur {
        -nom: str
        +creerCarte(texte: str, image: str): Carte
        +reviserCarte(carte: Carte): boolean
        +afficherStatistiques(): Statistiques
    }

    class SystemeDeRevisions {
        -connues: List~Carte~
        -inconnues: List~Carte~
        -themes: List~Theme~
        +ajouterCarteConnue(carte: Carte)
        +ajouterCarteInconnue(carte: Carte)
        +proposerDefi()
        +reviserParTheme(theme: Theme): List~Carte~
    }

    Carte --> "1" Utilisateur : "estCrééePar"
    Carte --> "1..*" SystemeDeRevisions : "estRéviséePar"
    Utilisateur --> "1" Statistiques : "possède"
    Utilisateur --> "0..*" Badge : "obtient"
    Utilisateur --> "1" SystemeDeRevisions : "utilisePourRévision"
    Utilisateur ..> Theme : "accèdeÀ" 
    SystemeDeRevisions *-- "1" Statistiques : "metÀJour"
    SystemeDeRevisions *-- "1..*" Theme : "contient"
    SystemeDeRevisions --> "0..*" Badge : "débloque"
    Statistiques ..> Badge : "determine"
    Theme *-- "0..*" Carte : "contient"
