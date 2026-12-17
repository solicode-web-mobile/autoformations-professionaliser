---
layout: tuto
title: "Contrôler la qualité et rédiger le rapport DoD (Sprint 1)"
sous_titre: "Vérifier chaque critère binaire OK/KO et valider les 11 tests PHPUnit"
slug: "controle-qualite-rapport-dod-s1"
slug_domaine: "realisation-projet-sprints"
slug_ua: "cloture-sprint1"
permalink: /tutos/controle-qualite-rapport-dod-s1/
tuto_id: "T.352.121"
version: "normal"
ua: "UA.352.12"
type: "tuto-tache"
etape: 1140
nav_order: 1
branche: "sprint1"
livrable_sprint: "docs/qualite/rapport-dod-sprint-1.md"
---

## 1. Travail à Faire
Réalisez le contrôle qualité final du Sprint 1 avec une grille binaire (`OK` / `KO`) appuyée sur des preuves concrètes, puis consignez les résultats dans `docs/qualite/rapport-dod-sprint-1.md`.

## 2. Prérequis
- **Base requise :** Définition des critères de qualité (**Definition of Done**) d'un sprint Laravel.
- **Prérequis de projet :** Incrément Laravel du Sprint 1 développé et suite de tests `php artisan test` exécutée sur la branche `sprint1`.

## 3. Étapes de Réalisation

1. **Étape 1 — Préparer la grille binaire (`OK` / `KO`) :** Listez chaque critère de la DoD (code en 2 couches, vues Blade, erreur 404, tests PHPUnit, documentation) dans `docs/qualite/rapport-dod-sprint-1.md`.
2. **Étape 2 — Contrôler avec des preuves concrètes :** Vérifiez et notez les preuves pour :
   - La séparation en 2 couches (aucune requête Eloquent directe dans `HomeController` et `ArticleController`).
   - L'affichage des vues Blade sous Tailwind CSS / Preline UI et la gestion HTTP 404.
   - Le passage à 100 % des 11 tests PHPUnit (`php artisan test` sur `blog_laureats_test`).
3. **Étape 3 — Corriger tout écart avant la Review :** Si un critère est `KO`, corrigez-le avant de présenter le sprint.

## 4. Livrables & Critères de Validation
- **Livrable attendu :** `docs/qualite/rapport-dod-sprint-1.md`.
- **Critères de validation :**
  - Chaque critère DoD est binaire (`OK` / `KO`) et appuyé par une preuve concrète.
  - Le rapport confirme le passage à 100 % des tests PHPUnit et la conformité de l'architecture 2 couches.
