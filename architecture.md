
1.  **La couche Routage (routes/)** :
    *   C'est le point d'entrée des requêtes HTTP dans l'application.
    *   Elle définit les différentes URL (endpoints) de l'API, comme `/api/auth/login`, `/api/drugs`, `/api/pharmacies/:pharmacyId`, etc.
    *   Chaque route est associée à une ou plusieurs fonctions de traitement qui se trouvent généralement dans la couche Contrôleurs.
    *   Elle agit comme un aiguilleur, dirigeant la requête entrante vers le bon code pour la traiter.

2.  **La couche Middleware (middleware/)** :
    *   Ces fonctions se situent entre la couche Routage et la couche Contrôleurs.
    *   Elles peuvent intercepter les requêtes et les réponses pour effectuer des traitements transversaux.
    *   Exemples :
        *   Gestion de l'authentification (vérifier si l'utilisateur est connecté et a les droits nécessaires via JWT).
        *   Validation des données entrantes (utiliser `express-validator`).
        *   Traitement des corps de requête (parsing JSON/URL-encoded via `body-parser` implicitement utilisé par Express 5.x).
        *   Gestion des CORS (`cors`).
    *   Elles permettent de garder les contrôleurs plus propres en externalisant la logique répétitive.

3.  **La couche Contrôleurs (controllers/)** :
    *   C'est le cœur de la logique de traitement d'une requête spécifique.
    *   Un contrôleur reçoit la requête après son passage par les middlewares.
    *   Il contient la logique métier de haut niveau : il interprète la requête, interagit avec la couche Modèles pour accéder ou modifier les données, et prépare la réponse à renvoyer au client (généralement des données au format JSON).
    *   Il ne devrait pas contenir de logique d'accès direct à la base de données ou de validation complexe (ces tâches sont déléguées).

4.  **La couche Modèles (models/)** :
    *   Elle représente la structure des données de l'application (par exemple, User, Drug, Pharmacy, Report).
    *   Elle gère l'interaction directe avec la base de données via l'ORM Sequelize.
    *   Les modèles définissent la structure des tables, les relations entre elles, et encapsulent la logique d'accès aux données (opérations CRUD : Create, Read, Update, Delete).
    *   Les migrations (`migrations/`) sont utilisées pour gérer l'évolution du schéma de la base de données, et les seeders (`seeders/`) pour la peupler de données initiales.

5.  **La couche Utilitaires (utils/)** :
    *   Ce dossier contient des fonctions réutilisables ou des modules helper qui ne correspondent pas aux couches principales.
    *   Exemples : fonctions de formatage, helpers liés à la sécurité (potentiellement l'utilisation de `bcryptjs` si ce n'est pas directement dans un modèle ou middleware), etc.

**Flux d'une Requête Type :**

1.  Une requête HTTP arrive sur le serveur Node.js.
2.  Express reçoit la requête et la passe à la couche **Routage**.
3.  Le routeur identifie l'endpoint et la méthode HTTP (GET, POST, etc.) et dirige la requête vers la fonction de traitement appropriée dans la couche **Middleware**.
4.  Les middlewares s'exécutent séquentiellement (par exemple, validation, authentification). Si un middleware détecte un problème (ex: authentification échouée, données invalides), il peut arrêter le processus et renvoyer une réponse d'erreur.
5.  Si tous les middlewares passent, la requête atteint la fonction de traitement dans la couche **Contrôleurs**.
6.  Le contrôleur utilise les **Modèles** (via Sequelize) pour interagir avec la base de données (par exemple, récupérer des informations sur un médicament, créer un rapport).
7.  Le contrôleur traite les données reçues des modèles et prépare la réponse HTTP (par exemple, un objet JSON).
8.  La réponse est renvoyée au client.

Cette architecture en couches permet une bonne séparation des préoccupations (Separation of Concerns - SoC), ce qui rend le code plus organisé, plus facile à comprendre, à maintenir, à tester et à faire évoluer.