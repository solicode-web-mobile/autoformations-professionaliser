---
layout: tuto
title: "Présenter le Sprint 0 et faire le bilan"
sous_titre: "Valider les livrables en Sprint Review 0 et rédiger le bilan de rétrospective"
slug: "valider-increment-revue-retrospective"
slug_domaine: "realisation-projet-sprints"
slug_ua: "UA.352.12"
permalink: "/tutos/valider-increment-revue-retrospective/"
tuto_id: "T.352.121"
version: "normal"
ua: "UA.352.12"
type: "tuto-tache"
etape: 120
nav_order: 1
branche: "sprint0"
livrable_sprint: "sprints/pv-review-0.md"
---

## 1. Travail à Faire
- Présentez vos livrables du Sprint 0 au formateur (qui joue le rôle de **Product Owner**) lors de la **Sprint Review 0** :
  - Documents de cadrage, d'analyse et backlog (`note-cadrage.md`, `stack-technique.md`, `vision-produit.md`, `empathie.md`, `personas.md`, `product-backlog.md`).
  - Conception visuelle (`user-flow.md`, `ui-kit.md`, `maquettes/index.html`).
  - Socle technique (`src/` avec la route `/hello` sous Laravel/MySQL et les tests `php artisan test` au vert).
- Notez la décision (**Go** ou **No-Go**) dans `sprints/pv-review-0.md`.
- Faites ensuite votre bilan de **Rétrospective 0** dans `sprints/retrospective-0.md` avec au moins 2 actions concrètes pour améliorer votre travail en Sprint 1.

## 2. Prérequis
- **Base requise :** Avoir découvert les cérémonies Scrum (`UA.351.11`).
- **Prérequis de projet :** Tous les livrables du Sprint 0 (maquette et page `/hello` testée avec PHPUnit) sont terminés sur la branche `sprint0`.

## 3. Étapes de Réalisation

1. **Étape 1 — Préparer la démonstration :**
   Vérifiez que la maquette `docs/conception/maquettes/index.html` s'ouvre bien sur ordinateur et mobile, et que `php artisan test` passe à 100 % dans `src/`.
2. **Étape 2 — Présenter le travail et rédiger `sprints/pv-review-0.md` :**
   Montrez vos livrables et la maquette au formateur (Product Owner). Notez ses remarques, le bilan des livrables acceptés et la décision finale (**Go** pour passer au Sprint 1, ou **No-Go** avec les corrections à faire).
3. **Étape 3 — Faire le bilan et rédiger `sprints/retrospective-0.md` :**
   Notez ce qui a bien fonctionné, ce qui a posé difficulté, ce que vous avez appris, et listez au moins 2 actions concrètes pour le Sprint 1.

## 4. Livrables & Critères de Validation
- **Livrables attendus :** `sprints/pv-review-0.md` et `sprints/retrospective-0.md`
- **Résultats de référence du formateur :**
  - [pv-review-0.md (solution-imitation-n3)](https://github.com/labs-web/solution-imitation-n3/blob/main/sprint-00/sprints/pv-review-0.md)
  - [retrospective-0.md (solution-imitation-n3)](https://github.com/labs-web/solution-imitation-n3/blob/main/sprint-00/sprints/retrospective-0.md)
- **Critères de validation :**
  - La décision **Go** ou **No-Go** est écrite clairement dans `sprints/pv-review-0.md`.
  - Le fichier `sprints/retrospective-0.md` contient au moins 2 actions concrètes pour le Sprint 1.
