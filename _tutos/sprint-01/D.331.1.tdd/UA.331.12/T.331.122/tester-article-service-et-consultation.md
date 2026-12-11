---
layout: tuto
title: "Écrire ArticleServiceTest et ArticleConsultationTest (PHPUnit)"
sous_titre: "Couvrir le service métier et les routes publiques (200 et 404) sur MySQL de test"
slug: "tester-article-service-et-consultation"
slug_domaine: "tdd"
slug_ua: "tests-unitaires-feature-couches"
permalink: /tutos/tester-article-service-et-consultation/
tuto_id: "T.331.122"
version: "normal"
ua: "UA.331.12"
maturite: "projet"
type: "tuto-tache"
etape: 1012
nav_order: 2
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Trait `RefreshDatabase`, Factories et assertions PHPUnit (`assertOk`, `assertNotFound`, `assertSee`).
- **Prérequis de projet :** `ArticleService`, contrôleurs, vues Blade et `src/.env.testing` configurés sur la branche `sprint1`.

## 2. Travail à Faire
Créez `src/tests/Unit/ArticleServiceTest.php` et `src/tests/Feature/ArticleConsultationTest.php`, adaptez `HelloWorldTest.php` si nécessaire, puis exécutez l'ensemble des tests avec `php artisan test` pour valider les 11 tests au vert.

## 3. Étapes de Réalisation
1. **Étape 1 — Générer les classes de test :**
   Placez-vous dans `src/` et lancez :

```bash
php artisan make:test ArticleServiceTest --unit
php artisan make:test ArticleConsultationTest
```

2. **Étape 2 — Écrire `ArticleServiceTest.php` :**
   Utilisez `RefreshDatabase` et `Article::factory()` pour vérifier que `ArticleService` retourne uniquement les articles publiés (exclusion des brouillons) et retrouve un article publié par son `slug`.
3. **Étape 3 — Écrire `ArticleConsultationTest.php` :**
   Vérifiez que `/` retourne HTTP 200 avec les articles publiés (sans les brouillons), qu'un article publié retourne HTTP 200 sur `/articles/{slug}`, et qu'un brouillon ou un slug inexistant retourne HTTP 404.
4. **Étape 4 — Exécuter toute la suite PHPUnit :**

```bash
php artisan test
```

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `src/tests/Unit/ArticleServiceTest.php`
  - `src/tests/Feature/ArticleConsultationTest.php`
  - `src/tests/Feature/HelloWorldTest.php`
- **Critères de validation :**
  - [ ] `ArticleServiceTest` vérifie le filtrage strict des articles publiés.
  - [ ] `ArticleConsultationTest` valide les statuts 200 (publié) et 404 (brouillon / inexistant).
  - [ ] 100 % de la suite `php artisan test` passe au vert avec `RefreshDatabase`.
