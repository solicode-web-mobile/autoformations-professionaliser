---
layout: tuto
title: "Développer ArticleService, les contrôleurs et les vues Blade"
sous_titre: "Construire la page d'accueil dynamique, le détail d'article et la page 404 du Blog"
slug: "pratique-service-et-vue-detaillee"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/pratique-service-et-vue-detaillee/
tuto_id: "T.321.132"
version: "normal"
ua: "UA.321.13"
maturite: "projet"
type: "tuto-tache"
etape: 1008
nav_order: 2
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Classes Service, injection IoC, contrôleurs minces, héritage Blade et gestion 404.
- **Prérequis de projet :** Table `articles` migrée et peuplée via `ArticleSeeder` sur la branche `sprint1`.

## 2. Travail à Faire
Implémentez `ArticleService`, créez les contrôleurs minces `HomeController` et `ArticleController`, déclarez les routes publiques dans `routes/web.php`, puis créez le layout maître `layouts/app.blade.php` et les vues `home.blade.php`, `articles/show.blade.php` et `errors/404.blade.php` sous Tailwind CSS et Preline UI.

## 3. Étapes de Réalisation
1. **Étape 1 — Créer `src/app/Services/ArticleService.php` :**
   Implémentez les méthodes métier pour récupérer les articles publiés triés par date décroissante et trouver un article publié par son `slug` (ou lever `ModelNotFoundException` / 404).
2. **Étape 2 — Créer `HomeController` et `ArticleController` :**
   Générez les contrôleurs et injectez `ArticleService` dans leurs constructeurs (zéro requête Eloquent directe dans les contrôleurs) :

```bash
php artisan make:controller HomeController
php artisan make:controller ArticleController
```

3. **Étape 3 — Déclarer les routes publiques dans `src/routes/web.php` :**
   Déclarez la route d'accueil `/` (`home`) et la route de consultation `/articles/{slug}` (`articles.show`).
4. **Étape 4 — Créer le layout maître et les vues Blade :**
   Créez `src/resources/views/layouts/app.blade.php` (en intégrant la structure de votre maquette et `docs/conception/ui-kit.md`), puis `home.blade.php` (avec `@forelse`), `articles/show.blade.php` et `errors/404.blade.php`.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `src/app/Services/ArticleService.php`
  - `src/app/Http/Controllers/HomeController.php` et `ArticleController.php`
  - `src/routes/web.php`
  - `src/resources/views/layouts/app.blade.php`, `home.blade.php`, `articles/show.blade.php`, `errors/404.blade.php`
- **Critères de validation :**
  - [ ] Les contrôleurs délèguent intégralement à `ArticleService`.
  - [ ] La page d'accueil affiche les articles publiés sous le layout maître.
  - [ ] Un slug inexistant ou un article brouillon retourne `errors/404.blade.php` avec statut HTTP 404.
