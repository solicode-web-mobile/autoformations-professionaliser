---
layout: tuto
title: "Contrôler la qualité technique et rédiger le rapport DoD (Sprint 1)"
sous_titre: "Vérifier chaque critère binaire OK/KO et valider les 11 tests PHPUnit"
slug: "controle-qualite-rapport-dod-s1"
slug_domaine: "realisation-projet-sprints"
slug_ua: "cloture-sprint1"
permalink: /tutos/controle-qualite-rapport-dod-s1/
tuto_id: "T.352.141"
version: "normal"
ua: "UA.352.14"
type: "tuto-tache"
etape: 1140
nav_order: 1
branche: "sprint1"
livrable_sprint: "docs/qualite/rapport-dod-sprint-1.md"
---

## 1. Travail à Faire
Contrôlez tous les critères techniques et documentaires de la **Definition of Done (DoD)** du Sprint 1 avec des preuves concrètes, puis rédigez le rapport binaire (`OK` / `KO`) dans `docs/qualite/rapport-dod-sprint-1.md`.

## 2. Prérequis
- **Base requise :** Definition of Done (DoD) et architecture MVC + Couche Service.
- **Fichiers de départ :** `sprints/sprint-1.md`, `src/tests/Unit/ArticleServiceTest.php`, `src/tests/Feature/ArticleConsultationTest.php` (branche `sprint1`).

## 3. Étapes de Réalisation

1. **Étape 1 — Vérifier l'architecture MVC + Couche Service :** Contrôlez que `HomeController` et `ArticleController` appellent uniquement `ArticleService` et ne contiennent aucune requête Eloquent directe.
2. **Étape 2 — Exécuter les tests et la compilation Vite :** Lancez `php artisan test` (sur la base `blog_laureats_s1_test`, 11 tests au vert) et `npm run build`, puis relevez les résultats réels.
3. **Étape 3 — Rédiger `docs/qualite/rapport-dod-sprint-1.md` :** Listez chaque critère en statut binaire (`OK` / `KO`) avec sa preuve (architecture, base MySQL `blog_laureats_s1` / `blog_laureats_s1_test`, tests PHPUnit, build Vite, vues `home.blade.php` / `show.blade.php` / `404.blade.php` et encodage UTF-8 sans BOM).

## 4. Livrables & Critères de Validation
- **Livrable attendu :** `docs/qualite/rapport-dod-sprint-1.md`.
- **Critères de validation :**
  - Chaque critère DoD est évalué en binaire (`OK` / `KO`) avec une preuve concrète.
  - Le rapport confirme les 11 tests PHPUnit au vert sur `blog_laureats_s1_test` et la réussite de `npm run build`.
  - La documentation respecte l'encodage UTF-8 sans BOM et la limite de 150 lignes.
