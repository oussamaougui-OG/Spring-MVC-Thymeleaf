# Gestion de produits : Spring MVC, Spring Data JPA, Thymeleaf, Spring Security

Application web JEE de gestion de produits, réalisée dans le cadre d'un TP avec Spring Boot, Spring Data JPA (Hibernate), Thymeleaf et Spring Security.

> **État d'avancement** : toutes les étapes du TP sont terminées (projet, DAO, liste, suppression, ajout avec validation, sécurisation, recherche et édition).

## Technologies

| Technologie | Rôle |
|---|---|
| Java 21 | Langage |
| Spring Boot 4.1.2 | Framework |
| Spring Web MVC | Contrôleurs et routage |
| Spring Data JPA / Hibernate | Accès aux données |
| H2 (en mémoire) | Base de données de développement |
| MySQL Connector | Prêt pour une base MySQL |
| Thymeleaf + Layout Dialect | Moteur de vues et template de page |
| Spring Security | Authentification et autorisations |
| Bootstrap 5.3 | Interface |
| Bean Validation | Validation des formulaires |
| Lombok | Réduction du code répétitif |

## Structure du projet

```
src/main
├── java/ma/mundiapolis/springmvc
│   ├── entities/Product.java
│   ├── repository/ProductRepository.java
│   ├── security/SecurityConfig.java
│   ├── web/ProductController.java
│   └── SpringMvcApplication.java
└── resources
    ├── application.properties
    └── templates
        ├── layout.html
        ├── products.html
        └── formProducts.html
```

## Modèle de données

- **Entité `Product`** : `id` (généré), `name` (obligatoire, 3 à 50 caractères), `price` (≥ 0), `quantity` (≥ 1).
- **`ProductRepository`** étend `JpaRepository<Product, Long>`.

## Contrôleur Spring MVC et vues Thymeleaf

| Méthode | URL | Action |
|---|---|---|
| GET | `/` | Redirige vers `/index` |
| GET | `/index` | Affiche la liste des produits |
| POST | `/delete` | Supprime un produit (paramètre `id`) |
| GET | `/formProducts` | Affiche le formulaire de saisie |
| POST | `/save` | Valide et enregistre un produit |

Toutes les pages héritent du template `layout.html` (barre de navigation Bootstrap) grâce à Thymeleaf Layout Dialect.

### Liste des produits

Les trois produits insérés au démarrage s'affichent dans un tableau Bootstrap.

![Liste des produits](docs/images/liste-produits.png)

### Suppression d'un produit

Après la suppression du produit n°1 (Computer), la liste ne contient plus que les produits 2 et 3.

![Liste après suppression](docs/images/suppression-produit.png)

### Saisie d'un produit

Formulaire d'ajout rempli avec des valeurs valides.

![Formulaire d'ajout](docs/images/ajout-produit1.png)

### Validation du formulaire

Les contraintes de l'entité sont vérifiées avec `@Valid`. Avec un nom vide et une quantité à 0, le formulaire est réaffiché avec les messages d'erreur sous chaque champ concerné, et rien n'est enregistré.

![Erreurs de validation](docs/images/erreur-ajout.png)

### Ajout réussi

Une fois le formulaire valide, le produit « Lunettes » est enregistré (id 4) et apparaît dans la liste.

![Produit ajouté](docs/images/validation_ajout.png)

## Sécurisation avec Spring Security

L'exclusion de la sécurité automatique a été retirée de `SpringMvcApplication`. La classe `SecurityConfig` définit :

- une page de connexion [par défaut / personnalisée] ;
- les utilisateurs : [ex. `user` (rôle USER), `admin` (rôles USER et ADMIN)] ;
- les droits d'accès : [ex. `/index` accessible aux deux rôles ; `/formProducts`, `/save`, `/delete` réservés à ADMIN] ;
- [la déconnexion, la protection CSRF, etc.].

### Page de connexion

![Page de connexion](docs/images/login.png)

### Échec de connexion

![Erreur de connexion](docs/images/login-erreur.png)

### Vue administrateur

![Liste vue par l'administrateur](docs/images/liste-admin.png)

### Vue utilisateur

![Liste vue par l'utilisateur](docs/images/liste-user.png)

## Fonctionnalités supplémentaires

### Recherche de produits par nom

Un champ de recherche au-dessus du tableau filtre les produits dont le nom correspond au mot saisi. Le bouton **Réinitialiser** réaffiche la liste complète.

| Méthode | URL | Action |
|---|---|---|
| GET | `/index?[paramètre]=...` | Liste filtrée par nom |

La recherche s'appuie sur une méthode du repository : [ex. `findByNameContainsIgnoreCase(String keyword)`].

![Recherche d'un produit](docs/images/recherche.png)

### Édition et mise à jour d'un produit

Le bouton **Modifier** de chaque ligne ouvre le formulaire pré-rempli avec les données du produit. L'enregistrement met à jour le produit existant, avec la même validation que pour l'ajout.

| Méthode | URL | Action |
|---|---|---|
| GET | `/[ex. editProduct]?id=...` | Affiche le formulaire pré-rempli |
| POST | `/save` | Met à jour le produit (l'`id` est conservé) |

![Formulaire de modification](docs/images/edition-formulaire.png)

![Validation en modification](docs/images/edition-validation.png)

Après l'enregistrement, la liste affiche les nouvelles valeurs :

![Liste après modification](docs/images/edition-resultat.png)

## Avancement du TP

- [x] 1. Projet Spring Boot avec les dépendances
- [x] 2. Entité JPA `Product`
- [x] 3. Interface `ProductRepository`
- [x] 4. Test de la couche DAO
- [x] 5. Désactivation de la protection par défaut de Spring Security
- [x] 6. Contrôleur, vues Thymeleaf, layout Bootstrap, suppression, ajout avec validation
- [x] 7. Sécurisation avec Spring Security
- [x] 8. Recherche et édition de produits

## Auteur

Oussama, Génie Informatique, Université Mundiapolis
