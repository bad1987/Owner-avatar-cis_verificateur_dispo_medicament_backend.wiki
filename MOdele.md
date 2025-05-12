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