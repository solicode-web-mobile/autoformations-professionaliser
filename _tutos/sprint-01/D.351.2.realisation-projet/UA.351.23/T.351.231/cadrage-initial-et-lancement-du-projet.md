---
layout: tuto
title: "Planning, Suivi DoD, Discovery S2 et Clôture (Sprint 1)"
sous_titre: "Piloter US-01, valider le rapport DoD, préparer le Sprint 2 et clôturer le Sprint 1"
slug: "cadrage-initial-et-lancement-du-projet"
slug_domaine: "realisation-projet"
slug_ua: "cadrage-execution-sprint1"
permalink: /tutos/cadrage-initial-et-lancement-du-projet/
tuto_id: "T.351.231"
version: "normal"
ua: "UA.351.23"
maturite: "projet"
type: "tuto-tache"
etape: 1012
nav_order: 1
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Découpage de User Story en tâches techniques, checklist Definition of Done (DoD) et cérémonies de Sprint Review / Rétrospective.
- **Prérequis de projet :** Sprint 0 validé (Go) et incrément du Sprint 1 implémenté et testé sur la branche `sprint1`.

## 2. Travail à Faire
Planifiez et suivez l'exécution du Sprint 1 autour de la User Story **US-01** dans `sprints/sprint-1.md`, rédigez le rapport de conformité DoD (`docs/qualite/rapport-dod-sprint-1.md`), préparez le raffinement du Sprint 2 (`scrum/backlog-refinement-s2.md`) et clôturez le Sprint 1 en Sprint Review 1 et Rétrospective 1.

## 3. Étapes de Réalisation
1. **Étape 1 — Rédiger `sprints/sprint-1.md` :**
   Reliez explicitement la User Story **US-01** aux tâches techniques du sprint (Architecture, UML, BDD/Eloquent, Service/Contrôleurs/Blade, Tests PHPUnit, Ergonomie) et suivez l'avancement sur votre tableau Kanban.
2. **Étape 2 — Rédiger le rapport DoD (`docs/qualite/rapport-dod-sprint-1.md`) :**
   Vérifiez chaque critère de la Definition of Done : contrôleurs minces déléguant à `ArticleService`, gestion 404 fonctionnelle, et 100 % des tests PHPUnit au vert (`php artisan test`).
3. **Étape 3 — Préparer le Sprint 2 (`scrum/backlog-refinement-s2.md`) :**
   Intégrez les retours ergonomiques des tests d'utilisabilité pour affiner les prochaines User Stories du Sprint 2.
4. **Étape 4 — Clôturer le Sprint 1 :**
   Animez la démonstration de la page d'accueil et de la consultation d'article en Sprint Review 1, puis formalisez les actions d'amélioration continue en Sprint Retrospective 1.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `sprints/sprint-1.md`
  - `docs/qualite/rapport-dod-sprint-1.md`
  - `scrum/backlog-refinement-s2.md`
- **Critères de validation :**
  - [ ] `sprints/sprint-1.md` relie clairement `US-01` aux tâches techniques du sprint.
  - [ ] Le rapport DoD atteste le passage à 100 % des tests PHPUnit et le découpage en 2 couches.
  - [ ] `scrum/backlog-refinement-s2.md` prépare les prochaines User Stories sans blocage.
