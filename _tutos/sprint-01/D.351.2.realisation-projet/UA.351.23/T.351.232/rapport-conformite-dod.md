---
layout: tuto
title: "Rédiger un rapport de conformité DoD"
sous_titre: "Préparer la grille de vérification binaire avant la clôture du sprint"
slug: "rapport-conformite-dod"
slug_domaine: "realisation-projet"
slug_ua: "cadrage-execution-sprint1"
permalink: /tutos/rapport-conformite-dod/
tuto_id: "T.351.232"
version: "normal"
ua: "UA.351.23"
type: "tuto-tache"
etape: 1014
nav_order: 3
branche: "sprint1"
livrable_sprint: "docs/qualite/rapport-dod-sprint-1.md"
---

## 1. Travail à Faire
Préparez la grille de contrôle de la **Definition of Done (DoD)** avec des critères binaires (`OK` / `KO`) et des preuves concrètes avant de clôturer le Sprint 1.

## 2. Prérequis
- **Base requise :** Définition des critères de qualité d'un sprint Laravel.
- **Prérequis de projet :** Travail technique du Sprint 1 terminé sur la branche `sprint1`.

## 3. Étapes de Réalisation

1. **Étape 1 — Lister les critères binaires :** Traduisez chaque point de la DoD (code en 2 couches, vues Blade, erreur 404, tests PHPUnit, documentation) en contrôle `OK` / `KO`.
2. **Étape 2 — Associer une preuve à chaque critère :** Indiquez le fichier livré ou la sortie de commande (`php artisan test`) qui prouve la réussite.
3. **Étape 3 — Noter les écarts éventuels :** Identifiez tout point bloquant à corriger avant la Sprint Review 1.

## 4. Livrables & Critères de Validation
- **Livrable attendu :** Grille de contrôle préparée pour `docs/qualite/rapport-dod-sprint-1.md`.
- **Critères de validation :**
  - Chaque critère DoD est binaire et vérifiable.
  - Chaque validation s'appuie sur une preuve concrète.
