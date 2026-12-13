---
layout: tuto
title: "Persistance MySQL : Migration, Eloquent, Factory & Seeder"
sous_titre: "Manipuler Artisan pour modéliser une table, protéger les attributs et peupler la base"
slug: "theorie-controleur-et-vues"
slug_domaine: "laravel"
slug_ua: "eloquent-migrations-seeder"
permalink: /tutos/theorie-controleur-et-vues/
tuto_id: "T.321.121"
version: "normal"
ua: "UA.321.12"
type: "tuto-atelier"
etape: 1060
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Enjeux
Pour stocker et lire des données en base MySQL sans écrire de requêtes SQL manuelles répétitives, Laravel propose les **migrations** (versionnement du schéma), l'ORM **Eloquent** (modèles objet), les **Factories** (données de test) et les **Seeders** (peuplement initial).

Cet atelier vous fait découvrir ces quatre briques essentielles de la persistance sous Laravel.

## 2. Ce que vous devez apprendre
- Définir une table et ses contraintes (`unique()`, `boolean()`, `timestamp()`) dans une migration (`up()` / `down()`).
- Protéger l'affectation de masse sur un modèle Eloquent (`#[Fillable]` ou `$fillable`) et configurer les `casts`.
- Générer des jeux de données réalistes et reproductibles avec une **Factory** (Faker) et un **Seeder**.
- Réinitialiser et peupler la base avec `php artisan migrate:fresh --seed`.

## 3. Travail à faire
Ancrez vos exemples de tables et de modèles sur votre **Projet Technique individuel** (la solution de référence du formateur dans `solution-ua-lab/` illustre le cas modèle **TodoList**, sans format Slide).

1. **Étape 1 — Étudier le cycle Artisan :** Notez la commande qui génère simultanément un modèle, sa migration, sa factory et son seeder.
2. **Étape 2 — Définir la migration et le modèle :** Illustrez les types de colonnes, la protection `#[Fillable]` et les `casts` sur une entité de votre Projet Technique.
3. **Étape 3 — Documenter Factory et Seeder :** Rédigez la fiche de synthèse et le journal des commandes CLI (sans commande Git).

## 4. Pistes de recherche active
- Quelle commande Artisan génère simultanément un modèle, sa migration, sa factory et son seeder ?
- Comment fonctionne l'attribut `#[Fillable]` dans Laravel pour sécuriser le *mass assignment* ?
- À quoi servent les `casts` (ex : `boolean`, `datetime`) sur un modèle Eloquent ?
- Quelle est la différence entre `php artisan migrate` et `php artisan migrate:fresh --seed` ?

## 5. Livrables attendus & Critères de validation
- **Livrables apprenant :**
  - `tutoriels/laravel/eloquent-migrations-seeder/theorie-controleur-et-vues/decouvrir-theorie-controleur-et-vues.md`
  - `tutoriels/laravel/eloquent-migrations-seeder/theorie-controleur-et-vues/theorie-controleur-et-vues.command.md` (sans commande Git)
- **Critères de validation :**
  - Le rôle de chaque brique (Migration, Modèle, Factory, Seeder) est expliqué.
  - La protection `#[Fillable]` et les `casts` sont illustrés.
  - Les exemples sont ancrés sur votre Projet Technique individuel.

## 6. Glossaire
- **Migration :** Fichier PHP qui décrit et versionne la création ou modification d'une table MySQL.
- **Seeder :** Classe PHP qui insère des données initiales dans la base de données.
