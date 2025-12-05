# MCD - Pause-Web

```mermaid
classDiagram
    class Utilisateur {
        +Long id
        +String email
        +String nom
        +String prenom
        +String classe
        +boolean estCotisant
        +boolean vip
        +boolean estStaffeur
        +Integer points
        +Double soldeReduction
    }

    class Evenement {
        +Long id
        +String titre
        +String description
        +LocalDate date
        +LocalTime heureDebut
        +Double prixCotisant
        +Double prixNonCotisant
        +Integer nbPlacesMax
    }

    class Inscription {
        +Long id
        +boolean aPaye
        +boolean enAttente
        +boolean estStaff
        +LocalDateTime dateInscription
    }

    class TypeEvenement {
        +Long id
        +String libelle
    }

    class Photo {
        +Long id
        +String url
        +String titre
    }

    class InfoBureau {
        +Long id
        +String poste
        +String bio
    }

    Utilisateur "1" -- "1" InfoBureau : possède
    Utilisateur "1" -- "*" Inscription : effectue
    Evenement "1" -- "*" Inscription : concerne
    Evenement "1" -- "*" Photo : contient
    Evenement "*" -- "*" TypeEvenement : catégorisé par

## Diagramme Entités

### Utilisateur
Représente un utilisateur de l'application (étudiant ou membre du bureau).
*   **Attributs :**
    *   [id](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:83:4-85:5) : Identifiant unique
    *   `email` : Adresse email
    *   `motDePasse` : Mot de passe
    *   [nom](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Utilisateur.java:75:4-77:5) : Nom de famille
    *   `prenom` : Prénom
    *   `classe` : Classe de l'étudiant (ex: "Ing1", "Bureau")
    *   `estCotisant` : Statut de cotisation BDE (Vrai/Faux)
    *   `demandeCotisationEnCours` : Si une demande de validation de cotisation est en attente
    *   `vip` : Statut VIP
    *   `estStaffeur` : Si l'utilisateur est un staffeur
    *   `points` : Points actuels de fidélité
    *   `pointsAllTime` : Total des points gagnés (historique)
    *   `soldeReduction` : Solde de réduction disponible en euros
    *   `icon` : Nom de l'icône de profil actuelle
    *   `unlockedIcons` : Liste des icônes débloquées
*   **Relations :**
    *   1 Utilisateur peut avoir 1 [InfoBureau](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/InfoBureau.java:4:0-31:1) (OneToOne)
    *   1 Utilisateur peut avoir plusieurs [Inscription](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:5:0-147:1) (OneToMany)

### Evenement
Représente un événement organisé par l'association.
*   **Attributs :**
    *   [id](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:83:4-85:5) : Identifiant unique
    *   `titre` : Titre de l'événement
    *   `description` : Description détaillée (jusqu'à 1000 caractères)
    *   [date](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/controller/AdminController.java:194:4-203:5) : Date de l'événement
    *   `heureDebut` : Heure de début
    *   `heureFin` : Heure de fin
    *   `prixCotisant` : Prix pour les cotisants
    *   `prixNonCotisant` : Prix pour les non-cotisants
    *   `lienPaiement` : Lien vers la billetterie (Lydia/Wero)
    *   `nbPlacesMax` : Capacité maximale (peut être null si illimité)
    *   `coutCourses` : Coût total des courses pour l'événement
    *   `estArchive` : Si l'événement est passé et archivé
*   **Relations :**
    *   1 Evenement peut avoir plusieurs [Photo](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Photo.java:4:0-28:1) (OneToMany)
    *   1 Evenement peut avoir plusieurs [TypeEvenement](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/TypeEvenement.java:6:0-26:1) (ManyToMany)
    *   1 Evenement peut avoir plusieurs [Inscription](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:5:0-147:1) (OneToMany)

### Inscription
Table de liaison représentant l'inscription d'un utilisateur à un événement.
*   **Attributs :**
    *   [id](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:83:4-85:5) : Identifiant unique
    *   [aPaye](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:51:4-53:5) : Si l'utilisateur a payé sa place
    *   [aRecupereRepas](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:59:4-61:5) : Si l'utilisateur a récupéré son repas/lot
    *   `enAttente` : Si l'inscription est sur liste d'attente
    *   `estStaff` : Si l'utilisateur participe en tant que staff
    *   `staffValide` : Si le statut de staff a été validé par un admin
    *   [dateInscription](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/controller/AdminController.java:178:4-192:5) : Date et heure de l'inscription
    *   `montantAPayer` : Montant dû pour cet événement
    *   `pointsUtilises` : Points de fidélité utilisés pour une réduction
    *   `montantReductionVoucher` : Montant de la réduction appliquée
    *   `pointsGagnes` : Points gagnés suite à la participation
*   **Relations :**
    *   Appartient à 1 [Utilisateur](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Utilisateur.java:6:0-166:1) (ManyToOne)
    *   Concerne 1 [Evenement](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Evenement.java:6:0-153:1) (ManyToOne)

### TypeEvenement
Catégorie d'événement (ex: Soirée, Afterwork, Sport).
*   **Attributs :**
    *   [id](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:83:4-85:5) : Identifiant unique
    *   `libelle` : Nom du type (ex: "Soirée")
*   **Relations :**
    *   Un Type peut être associé à plusieurs [Evenement](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Evenement.java:6:0-153:1) (ManyToMany)

### Photo
Photo associée à un événement (galerie).
*   **Attributs :**
    *   [id](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:83:4-85:5) : Identifiant unique
    *   `url` : URL de l'image stockée
    *   `titre` : Titre ou description courte de la photo
*   **Relations :**
    *   Appartient à 1 [Evenement](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Evenement.java:6:0-153:1) (ManyToOne)

### InfoBureau
Informations spécifiques pour les membres du bureau.
*   **Attributs :**
    *   [id](cci:1://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:83:4-85:5) : Identifiant unique
    *   `poste` : Rôle dans le bureau (ex: "Président", "Trésorier")
    *   `bio` : Courte biographie
    *   `photoUrl` : URL de la photo de profil officielle
*   **Relations :**
    *   Associé à 1 [Utilisateur](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Utilisateur.java:6:0-166:1) (OneToOne)

## Cardinalités

| Relation | Type | Description |
| :--- | :--- | :--- |
| Utilisateur ↔ InfoBureau | 1:1 | Un membre du bureau a une fiche info unique |
| Utilisateur → Inscription | 1:N | Un utilisateur peut s'inscrire à plusieurs événements |
| Evenement → Inscription | 1:N | Un événement a plusieurs inscrits |
| Evenement ↔ TypeEvenement | N:N | Un événement peut avoir plusieurs types (et inversement) |
| Evenement → Photo | 1:N | Un événement peut avoir plusieurs photos |

## Contraintes métier
*   [Utilisateur](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Utilisateur.java:6:0-166:1) : L'email doit être unique (géré par logique métier).
*   [Evenement](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Evenement.java:6:0-153:1) : `nbPlacesMax` limite le nombre d'inscriptions (sauf si null).
*   [Inscription](cci:2://file:///home/cytech/document/Github/Pause-Web/src/main/java/com/lapause/Pause_Web/entity/Inscription.java:5:0-147:1) : Un utilisateur ne peut s'inscrire qu'une seule fois au même événement (géré par logique métier).