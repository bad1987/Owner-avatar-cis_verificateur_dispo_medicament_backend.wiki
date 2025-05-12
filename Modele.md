L'objectif principal est de stocker des informations sur les utilisateurs, les médicaments, les pharmacies et les rapports de disponibilité des médicaments dans les pharmacies.

**Entités identifiées :**

1.  **Utilisateur (User)**
    *   Représente un utilisateur de l'application.
    *   Attributs :
        *   `id` (Clé Primaire)
        *   `email` (Unique, utilisé pour la connexion)
        *   `password` (Haché, pour la sécurité)
        *   `role` (Indique le type d'utilisateur, par exemple 'user' ou 'admin')
        *   *Autres attributs potentiels :* nom, prénom, date de création, date de mise à jour, etc. (non explicitement nommés dans le README, mais courants).

2.  **Médicament (Drug)**
    *   Représente un médicament.
    *   Attributs :
        *   `id` (Clé Primaire)
        *   `name` (Nom du médicament)
        *   `description`
        *   *Autres attributs potentiels :* dosage, forme pharmaceutique, code identifiant (par ex. CIP), etc.

3.  **Pharmacie (Pharmacy)**
    *   Représente une pharmacie.
    *   Attributs :
        *   `id` (Clé Primaire)
        *   `name` (Nom de la pharmacie)
        *   `address` (Adresse physique)
        *   `location` (Probablement des coordonnées géographiques comme latitude/longitude pour la fonction "nearby")
        *   *Autres attributs potentiels :* numéro de téléphone, heures d'ouverture, etc.

4.  **Rapport de Disponibilité (Report)**
    *   Représente le rapport d'un utilisateur sur la disponibilité d'un médicament dans une pharmacie donnée à un moment précis.
    *   Attributs :
        *   `id` (Clé Primaire)
        *   `user_id` (Clé Étrangère vers User, l'utilisateur qui a créé le rapport)
        *   `drug_id` (Clé Étrangère vers Drug, le médicament concerné par le rapport)
        *   `pharmacy_id` (Clé Étrangère vers Pharmacy, la pharmacie concernée par le rapport)
        *   `availability_status` (Indique la disponibilité rapportée, par exemple 'in_stock', 'out_of_stock', 'unknown')
        *   `timestamp` (Date et heure du rapport)
        *   `status` (Statut du rapport, par exemple 'pending', 'confirmed', 'disputed')
        *   *Autres attributs potentiels :* détails de confirmation/contestation, date de mise à jour du statut, etc.

**Relations entre les Entités :**

Basé sur les API endpoints et la logique décrite :

1.  **User et Report :** Un **Utilisateur** peut créer plusieurs **Rapports**. Chaque **Rapport** est créé par un seul **Utilisateur**.
    *   Relation : **Un à Plusieurs (1:N)**
    *   Explication : `User` (1) -- crée --> `Report` (N)

2.  **Drug et Report :** Un **Médicament** peut faire l'objet de plusieurs **Rapports**. Chaque **Rapport** concerne un seul **Médicament**.
    *   Relation : **Un à Plusieurs (1:N)**
    *   Explication : `Drug` (1) -- est l'objet de --> `Report` (N)

3.  **Pharmacy et Report :** Une **Pharmacie** peut être mentionnée dans plusieurs **Rapports**. Chaque **Rapport** concerne une seule **Pharmacie**.
    *   Relation : **Un à Plusieurs (1:N)**
    *   Explication : `Pharmacy` (1) -- est concernée par --> `Report` (N)

**Diagramme Entité-Relation Simplifié (Conceptuel) :**

```
+--------------+       +-----------+       +-------------+       +--------------------------+
|    User      |       |   Drug    |       |   Pharmacy  |       |         Report           |
+--------------+       +-----------+       +-------------+       +--------------------------+
| PK: id       |       | PK: id    |       | PK: id      |       | PK: id                   |
| email (UQ)   | <---+ | name      | <---+ | name        | <---+ | FK: user_id              |
| password     | 1   N | description |     | address     | N   1 | FK: drug_id              |
| role         |       | ...       |     | location    |       | FK: pharmacy_id          |
| ...          |       +-----------+     | ...         |       | availability_status      |
+--------------+                         +-------------+       | timestamp                |
      ^                                                              | status                   |
      |                                                              | ...                      |
      |                                                              +--------------------------+
      |
      +---------------------------------------------------------------->
                                                                     (créé par)
```

*   `PK` : Clé Primaire
*   `FK` : Clé Étrangère
*   `UQ` : Unique
*   `1` : Côté "Un" de la relation
*   `N` : Côté "Plusieurs" de la relation

Ce modèle montre les entités principales et comment elles sont liées entre elles par le biais de la table `Report`, qui capture l'information centrale de la disponibilité d'un médicament dans une pharmacie, rapportée par un utilisateur à un certain moment. La relation implicite entre `Drug` et `Pharmacy` (qui est Many-to-Many car un médicament est dans plusieurs pharmacies et une pharmacie a plusieurs médicaments) est gérée ici via la table de jointure conceptuelle `Report`, qui stocke des "observations" de cette relation Many-to-Many à un moment donné.



**Modèle Relationnel :**

1.  **Table : `users`**
    *   Représente les utilisateurs de l'application.
    *   Colonnes :
        *   `id`: INTEGER, Clé Primaire (PK). Identifiant unique de l'utilisateur. (Généralement auto-incrémenté par SQLite pour ce type).
        *   `email`: TEXT, UNIQUE, NOT NULL. Adresse email de l'utilisateur, utilisée pour la connexion. Doit être unique.
        *   `password`: TEXT, NOT NULL. Mot de passe haché de l'utilisateur.
        *   `role`: TEXT, NOT NULL. Rôle de l'utilisateur (ex: 'user', 'admin').
        *   `createdAt`: DATETIME, NOT NULL. Timestamp de la création de l'enregistrement (ajouté par Sequelize).
        *   `updatedAt`: DATETIME, NOT NULL. Timestamp de la dernière mise à jour de l'enregistrement (ajouté par Sequelize).

2.  **Table : `drugs`**
    *   Représente les médicaments.
    *   Colonnes :
        *   `id`: INTEGER, Clé Primaire (PK). Identifiant unique du médicament. (Généralement auto-incrémenté).
        *   `name`: TEXT, NOT NULL. Nom du médicament.
        *   `description`: TEXT. Description du médicament (peut être NULL).
        *   `createdAt`: DATETIME, NOT NULL.
        *   `updatedAt`: DATETIME, NOT NULL.

3.  **Table : `pharmacies`**
    *   Représente les pharmacies.
    *   Colonnes :
        *   `id`: INTEGER, Clé Primaire (PK). Identifiant unique de la pharmacie. (Généralement auto-incrémenté).
        *   `name`: TEXT, NOT NULL. Nom de la pharmacie.
        *   `address`: TEXT, NOT NULL. Adresse de la pharmacie.
        *   `location`: TEXT. Informations de localisation (pourrait être stocké sous forme de chaîne, ou splité en latitude/longitude dans une implémentation plus complexe). Pour ce modèle simple basé sur l'info dispo, on garde TEXT.
        *   `createdAt`: DATETIME, NOT NULL.
        *   `updatedAt`: DATETIME, NOT NULL.

4.  **Table : `reports`**
    *   Représente les rapports de disponibilité. Cette table sert de table de liaison pour enregistrer quand un utilisateur a signalé la disponibilité d'un *Drug* dans une *Pharmacy*.
    *   Colonnes :
        *   `id`: INTEGER, Clé Primaire (PK). Identifiant unique du rapport. (Généralement auto-incrémenté).
        *   `userId`: INTEGER, Clé Étrangère (FK) référençant `users.id`, NOT NULL. L'utilisateur qui a créé ce rapport.
        *   `drugId`: INTEGER, Clé Étrangère (FK) référençant `drugs.id`, NOT NULL. Le médicament concerné par le rapport.
        *   `pharmacyId`: INTEGER, Clé Étrangère (FK) référençant `pharmacies.id`, NOT NULL. La pharmacie concernée par le rapport.
        *   `availabilityStatus`: TEXT, NOT NULL. Le statut de disponibilité rapporté (ex: 'in_stock', 'out_of_stock').
        *   `timestamp`: DATETIME, NOT NULL. La date et l'heure à laquelle le rapport a été créé.
        *   `status`: TEXT, NOT NULL. Le statut du rapport lui-même (ex: 'pending', 'confirmed', 'disputed').
        *   `createdAt`: DATETIME, NOT NULL.
        *   `updatedAt`: DATETIME, NOT NULL.

**Relations Clés Étrangères :**

*   `reports.userId` -> `users.id` (Un utilisateur peut avoir plusieurs rapports)
*   `reports.drugId` -> `drugs.id` (Un médicament peut être dans plusieurs rapports)
*   `reports.pharmacyId` -> `pharmacies.id` (Une pharmacie peut être mentionnée dans plusieurs rapports)

Ce modèle relationnel est une représentation directe des entités et de la façon dont elles sont liées via des clés étrangères dans un schéma de base de données relationnelle, prêt à être implémenté avec un ORM comme Sequelize sur SQLite.