---
layout: tuto
title: "Créer la table articles, le modèle Article, Factory et Seeder"
sous_titre: "Implémenter la couche de persistance MySQL du Blog des Lauréats"
slug: "pratique-controleur-et-liste"
slug_domaine: "laravel"
slug_ua: "eloquent-migrations-seeder"
permalink: /tutos/pratique-controleur-et-liste/
tuto_id: "T.321.122"
version: "normal"
ua: "UA.321.12"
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
- **Base requise :** Migrations Laravel, modèles Eloquent (`#[Fillable]`, `casts`), Factories et Seeders.
- **Prérequis de projet :** Schéma de données validé dans `docs/architecture/schema-donnees.md` et base MySQL `blog_laureats` configurée sur la branche `sprint1`.

## 2. Travail à Faire
Créez la migration `create_articles_table`, le modèle `Article`, `ArticleFactory` et `ArticleSeeder` dans `src/`, puis exécutez les migrations et le peuplement sur MySQL.

## 3. Étapes de Réalisation
1. **Étape 1 — Générer le modèle et ses fichiers associés :**
   Placez-vous dans `src/` et exécutez :

```bash
php artisan make:model Article -mfs
```

2. **Étape 2 — Définir la migration `create_articles_table` :**
   Ajoutez les colonnes `title`, `slug` (unique), `excerpt`, `content`, `author_name`, `reading_time`, `is_published` (booléen par défaut `false`), `published_at` (nullable timestamp) et `timestamps()`.
3. **Étape 3 — Configurer `src/app/Models/Article.php` :**
   Déclarez les attributs autorisés (`#[Fillable]` ou `$fillable`) et les `casts` (`is_published => boolean`, `published_at => datetime`).
4. **Étape 4 — Écrire `ArticleFactory` et `ArticleSeeder` :**
   Générez des articles publiés et des brouillons dans `ArticleFactory` (avec des états utiles) et appelez la factory dans `ArticleSeeder` et `DatabaseSeeder`.
5. **Étape 5 — Exécuter la migration et le seeding :**

```bash
php artisan migrate:fresh --seed
```

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `src/database/migrations/*_create_articles_table.php`
  - `src/app/Models/Article.php`
  - `src/database/factories/ArticleFactory.php`
  - `src/database/seeders/ArticleSeeder.php`
- **Critères de validation :**
  - [ ] La migration s'exécute et s'annule proprement (`up`/`down`) sur MySQL.
  - [ ] Le modèle `Article` protège les champs modifiables et caste `is_published` et `published_at`.
  - [ ] `php artisan migrate:fresh --seed` peuple la base `blog_laureats` sans erreur.
