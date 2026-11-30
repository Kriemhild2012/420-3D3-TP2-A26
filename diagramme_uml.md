# Diagramme de classes UML

Chaque classe présente les attributs et les méthodes qu’elle déclare ou redéfinit. Les flèches d’héritage indiquent les membres hérités.

```mermaid
classDiagram
    direction TB

    class Catalogue {
        -dict~int → Composant~ _produits
        -StrategieTri _strategie_tri
        -StrategieAffichage _strategie_affichage
        +__init__(chemin_json: str, strategie_tri: StrategieTri ou None = None, strategie_affichage: StrategieAffichage ou None = None)
        -_charger(chemin: str) None
        +tous() list~Composant~
        +obtenir(id: int) Composant ou None
        +definir_strategie_tri(strategie: StrategieTri) None
        +definir_strategie_affichage(strategie: StrategieAffichage) None
        +afficher_produits(strategie_tri: StrategieTri ou str ou None = None, strategie_affichage: StrategieAffichage ou str ou None = None) list~dict~
        -_resoudre_tri(strategie: StrategieTri ou str ou None) StrategieTri
        -_resoudre_affichage(strategie: StrategieAffichage ou str ou None) StrategieAffichage
    }

    class Composant {
        <<abstract>>
        +int id
        +str nom
        +str description
        +int nb_ventes
        +str image_url
        +__init__(id: int, nom: str, description: str, nb_ventes: int, image_url: str)
        +prix_total() float*
        +nb_items() int*
        +est_bundle() bool*
    }

    class Composite {
        +list~Composant~ items
        +float rabais
        +__init__(id: int, nom: str, description: str, nb_ventes: int, image_url: str, rabais: float = 0.0)
        +ajouter_items(item: Composant) None
        +retirer_items(item: Composant) None
        +prix_total() float
        +nb_items() int
        +est_bundle() bool
    }

    class Bundle

    class Feuille {
        <<abstract>>
    }

    class ProduitNumerique {
        +float prix
        +__init__(id: int, nom: str, description: str, prix: float, nb_ventes: int, image_url: str)
        +prix_total() float
        +nb_items() int
        +est_bundle() bool
    }

    class StrategieTri {
        <<abstract>>
        +trier(produits: list) list*
    }

    class TriParNom {
        +trier(produits: list) list
    }

    class TriParPrix {
        +trier(produits: list) list
    }

    class TriParPopularite {
        +trier(produits: list) list
    }

    class StrategieAffichage {
        <<abstract>>
        +afficher(produits: list) list~dict~*
    }

    class AffichageCompact {
        +afficher(produits: list) list~dict~
    }

    class AffichageDetaille {
        +afficher(produits: list) list~dict~
    }

    Composant <|-- Composite
    Composite <|-- Bundle
    Composant <|-- Feuille
    Feuille <|-- ProduitNumerique
    Composite "0..*" o-- "0..*" Composant : items
    Catalogue --> "0..*" Composant : _produits

    StrategieTri <|-- TriParNom
    StrategieTri <|-- TriParPrix
    StrategieTri <|-- TriParPopularite
    StrategieAffichage <|-- AffichageCompact
    StrategieAffichage <|-- AffichageDetaille

    Catalogue --> "1" StrategieTri : _strategie_tri
    Catalogue --> "1" StrategieAffichage : _strategie_affichage
```

`dict<int → Composant>` représente un dictionnaire qui associe chaque identifiant à un composant.
