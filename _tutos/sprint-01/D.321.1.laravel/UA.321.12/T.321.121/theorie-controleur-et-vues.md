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
maturite: "lab"
type: "tuto-atelier"
etape: 1007
nav_order: 1
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Pour stocker et manipuler des données en base MySQL sans écrire de requêtes SQL manuelles répétitives, Laravel propose les **migrations** (versionnement du schéma), l'ORM **Eloquent** (modèles objet), les **Factories** (génération de données de test) et les **Seeders** (peuplement initial).

Cet atelier vous fait découvrir ces quatre briques essentielles de la persistance sous Laravel.

## 2. Ce que vous devez apprendre
- Définir une table et ses contraintes (`unique()`, `boolean()`, `timestamp()`) dans une migration (`up()` / `down()`).
- Protéger l'affectation de masse sur un modèle Eloquent (`#[Fillable]` ou `$fillable`) et configurer les `casts`.
- Générer des jeux de données réalistes et reproductibles avec une **Factory** (Faker) et un **Seeder**.
- Réinitialiser et peupler la base avec `php artisan migrate:fresh --seed`.

## 3. Travail à faire
Effectuez les recherches nécessaires et produisez une fiche de synthèse ainsi qu'un diaporama **Marp** expliquant le cycle complet Migration ➔ Modèle Eloquent ➔ Factory ➔ Seeder.

Ancrez vos exemples de tables et de modèles sur le sujet de votre **Projet Technique individuel**.

## 4. Pistes de recherche active
- Quelle commande Artisan génère simultanément un modèle, sa migration, sa factory et son seeder ?
- Comment fonctionne l'attribut `#[Fillable]` dans Laravel pour sécuriser le *mass assignment* ?
- À quoi servent les `casts` (ex : `boolean`, `datetime`) sur un modèle Eloquent ?
- Quelle est la différence entre `php artisan migrate` et `php artisan migrate:fresh --seed` ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/laravel/eloquent-migrations-seeder/theorie-controleur-et-vues/`) :**
  - Fiche de synthèse Markdown (`theorie-controleur-et-vues.md`).
  - Diaporama Marp (`presentation-theorie-controleur-et-vues.md`).
  - Journal des commandes CLI (`theorie-controleur-et-vues.command.md`) sans commandes Git.
- **Critères de validation :**
  - [ ] Le rôle de chaque brique (Migration, Modèle, Factory, Seeder) est expliqué.
  - [ ] La protection `#[Fillable]` et les `casts` sont illustrés.
  - [ ] Les exemples sont ancrés sur votre Projet Technique individuel.
