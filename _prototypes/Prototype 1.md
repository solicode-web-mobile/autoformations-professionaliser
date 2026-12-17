---
title: "Projet Technique — Portfolio Développeur : Page d'Accueil & Détail Projet (MVC + Couche Service)"
layout: prototype
code: "Prototype 1"
session: "S1"

travail_a_faire: >
  Réaliser uniquement la **partie technique** du Sprint 1 sur votre **Portfolio Développeur** sous Laravel :

  1. **Base de données MySQL :** Configurer `.env`, créer la migration de la table `projects`, le modèle Eloquent `Project` (`#[Fillable]`, `casts()`, `scopePublished()`), `ProjectFactory` et `ProjectSeeder`, puis vérifier les données dans Tinker.

  2. **Couches Applicatives Laravel & Vues Blade :** Implémenter `ProjectService` (listing paginé, lecture par ID avec `ModelNotFoundException`), les contrôleurs minces `HomeController` et `ProjectController` (avec injection de dépendances), les routes nommées dans `web.php`, l'icône `favicon.svg`, le layout maître Blade (`app.blade.php`), la page d'accueil paginée (`home.blade.php` sous Tailwind CSS / Preline UI), la vue de détail et la page d'erreur `404`.

  3. **Tests Automatisés PHPUnit & Épreuve Live Coding (40 min) :** Configurer `.env.testing` sur une base dédiée avec `RefreshDatabase`, écrire `ProjectServiceTest` (Unit) et `ProjectConsultationTest` (Feature : accueil `200`, détail `200`, brouillon/absent `404`), puis s'entraîner au Live Coding (40 min chrono) sur la tranche verticale : `ProjectService` + contrôleur mince `HomeController` + route nommée + vue Blade responsive gérant la liste vide.

livrable:
  - "Persistance MySQL : migration `projects`, modèle `Project`, `ProjectFactory` et `ProjectSeeder`"
  - "Service métier : `ProjectService` (liste publiée paginée et consultation sécurisée)"
  - "Contrôleurs minces, routes nommées et vues Blade (`favicon.svg`, layout maître, accueil paginé, détail, page `404`)"
  - "Tests PHPUnit (Unit & Feature) au vert avec `RefreshDatabase`"
---
