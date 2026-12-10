---
title: "Persistance MySQL : Migration, Modèle Eloquent, Factory & Seeder"
layout: ua
code: "UA.321.12"
slug: "eloquent-migrations-seeder"
maturite: "ua-lab-non_guidee"
ordre: 3
competence: "C.321"
domaine: "D.321.1"
objectif: >
  Définir le schéma de la table articles par migration versionnée sous MySQL 8.0, implémenter le modèle Eloquent Article (avec attribut #[Fillable], casts et scopes métier), concevoir une Factory réaliste et exécuter le Seeder pour alimenter la base de développement.
description: >
  Manipulation d'Artisan pour générer une migration, un modèle Eloquent, une factory Faker et un seeder, puis mise en place de la couche de persistance des articles du Blog des Lauréats sous MySQL 8.0.
notions:
  - "Migrations de base de données et schéma relationnel (types de colonnes, contrainte unique sur slug)"
  - "ORM Eloquent et modélisation des entités (attribut #[Fillable], casts, scopes métier, Factory et Seeder)"
livrable: >
  Migration create_articles_table, modèle Article.php, ArticleFactory.php, ArticleSeeder.php et documentation schema-donnees.md.
travail_a_faire: >
  Créer la migration create_articles_table, implémenter app/Models/Article.php avec #[Fillable] et casts, créer ArticleFactory et ArticleSeeder et exécuter php artisan migrate:fresh --seed.
---
