---
title: "Projet Technique — Portfolio Développeur : Compétences, Filtrage & CRUD Admin (MVC + Couche Service)"
layout: prototype
code: "Prototype 2"
session: "S2"

travail_a_faire: >
  Réaliser uniquement la **partie technique** du Sprint 2 sur votre **Portfolio Développeur** sous Laravel :

  1. **Base de données MySQL & Relations 1:N :** Créer la migration `skill_categories` (ou `categories`) et `skills` avec clé étrangère `restrictOnDelete()`, configurer les modèles Eloquent (`hasMany` / `belongsTo`, constantes de couleurs, `badgeClasses()`), leurs Factories et leurs Seeders sur `portfolio_s2`.

  2. **Services, FormRequests, Contrôleurs & Vues Preline UI :** Développer `CategoryService` (compteurs `withCount`, slug unique, garde `DomainException`) et étendre `ProjectService` / `SkillService` (`with`, `when`, `whereHas`, `limit`, `withQueryString`), créer `StoreCategoryRequest` / `UpdateCategoryRequest`, `Admin\CategoryController` et `SkillController`, configurer le groupe de routes `/admin/*` et réaliser le carrousel, la barre de filtres (avec état vide) et les vues CRUD (`index`, `create`, `edit`, `_form` + messages flash).

  3. **Tests PHPUnit & Épreuve Live Coding (40 min) :** Exécuter les tests Unit (`CategoryServiceTest`, `ProjectServiceTest`) et Feature (`HomeFilteringTest`, `AdminCategoryCrudTest`) sur base de test dédiée avec `RefreshDatabase`, puis s'entraîner au Live Coding (40 min chrono) : créer la migration `skills` (`id`, `name`, `category`, `level`, `timestamps`), le modèle `Skill`, le contrôleur `SkillController` (`index`, `create`, `store`) et la vue Blade du formulaire avec validation et affichage des erreurs.

livrable:
  - "Migrations relationnelles MySQL (`restrictOnDelete()`), modèles 1:N, Factories et Seeders"
  - "Services métier (`with`, `withCount`, `when`, `whereHas`, `DomainException`), FormRequests et contrôleurs CRUD"
  - "Vues Blade Preline UI : carrousel, filtrage par catégorie (état vide) et interface CRUD `/admin/*`"
  - "Tests PHPUnit Unit & Feature au vert avec `RefreshDatabase`"
---
