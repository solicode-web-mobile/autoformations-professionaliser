---
layout: tuto
title: "Affiner le backlog du Sprint 2 et animer la Rétrospective 1"
sous_titre: "Préparer US-02/US-03 et dresser le bilan d'équipe pour clôturer le Sprint 1"
slug: "refinement-s2-et-retrospective-s1"
slug_domaine: "realisation-projet-sprints"
slug_ua: "cloture-sprint1"
permalink: /tutos/refinement-s2-et-retrospective-s1/
tuto_id: "T.352.143"
version: "normal"
ua: "UA.352.14"
type: "tuto-tache"
etape: 1142
nav_order: 3
branche: "sprint1"
livrable_sprint: "scrum/backlog-refinement-s2.md"
---

## 1. Travail à Faire
Affinez les User Stories candidates du Sprint 2 (`US-02`, `US-03A`, `US-03B`) selon les critères **INVEST** et **Definition of Ready (DoR)** dans `scrum/backlog-refinement-s2.md`, puis animez la **Sprint Retrospective 1** dans `sprints/retrospective-1.md` pour clôturer le Sprint 1.

## 2. Prérequis
- **Base requise :** Critères **INVEST**, différence entre *Definition of Ready* (DoR) et *Definition of Done* (DoD), et animation d'une Sprint Retrospective à 4 piliers.
- **Fichiers de départ :** `sprints/pv-review-1.md` et `scrum/product-backlog-iteration-1.md` (branche `sprint1`).

## 3. Étapes de Réalisation

1. **Étape 1 — Rédiger `scrum/backlog-refinement-s2.md` :** Précisez l'objectif du Sprint 2 et détaillez les critères d'acceptation testables de `US-02` (carrousel des 3 derniers articles), `US-03A` (filtrage par catégorie et état vide) et `US-03B` (CRUD `/admin/categories`).
2. **Étape 2 — Compléter la checklist DoR :** Vérifiez les dépendances MySQL et notez que le prototypage des maquettes S2 démarrera au début du Sprint 2 *(ne créez pas de maquettes dans le Sprint 1)*.
3. **Étape 3 — Animer et rédiger `sprints/retrospective-1.md` :** Analysez les 4 piliers (ce qui a fonctionné, ce qui a freiné, ce qu'on a appris, opportunités) et définissez au moins 2 actions d'amélioration avec responsable et critère de mesure.
4. **Étape 4 — Clôturer l'Issue finale :** Vérifiez la présence des livrables et fermez la dernière Issue du Sprint 1 dans le message de commit final (`Closes #8`).

## 4. Livrables & Critères de Validation
- **Livrables attendus :** `scrum/backlog-refinement-s2.md` et `sprints/retrospective-1.md`.
- **Critères de validation :**
  - `scrum/backlog-refinement-s2.md` prépare `US-02`, `US-03A` et `US-03B` selon INVEST et DoR, sans maquettage prématuré.
  - `sprints/retrospective-1.md` présente le bilan à 4 piliers et au moins 2 actions concrètes avec responsable et critère de mesure.
