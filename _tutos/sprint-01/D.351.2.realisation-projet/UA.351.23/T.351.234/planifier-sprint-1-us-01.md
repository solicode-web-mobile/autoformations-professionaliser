---
layout: tuto
title: "Rédiger la fiche d'engagement sprints/sprint-1.md et analyser US-01"
sous_titre: "Planifier le Sprint 1 du Blog des Lauréats autour de la User Story US-01"
slug: "planifier-sprint-1-us-01"
slug_domaine: "realisation-projet"
slug_ua: "cadrage-execution-sprint1"
permalink: /tutos/planifier-sprint-1-us-01/
tuto_id: "T.351.234"
version: "normal"
ua: "UA.351.23"
maturite: "projet"
type: "tuto-tache"
etape: 1002
nav_order: 4
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Découpage d'une User Story en tâches techniques (BDD, Back-end, Front-end, Tests).
- **Prérequis de projet :** Sprint 0 validé (Go) et Product Backlog initial disponible sur la branche `sprint1`.

## 2. Travail à Faire
Analysez la User Story prioritaire **US-01** (*Affichage de la page d'accueil et consultation d'un article publié*) et rédigez la fiche d'engagement `sprints/sprint-1.md` en reliant US-01 aux tâches techniques du Sprint 1.

## 3. Étapes de Réalisation
1. **Étape 1 — Créer la fiche `sprints/sprint-1.md` :**
   Créez le fichier depuis PowerShell :

```bash
mkdir -Force sprints
echo "" > sprints/sprint-1.md
```

2. **Étape 2 — Définir le Sprint Goal et analyser US-01 :**
   Inscrivez l'objectif du Sprint 1, les critères d'acceptation de **US-01** (2 Story Points) et son découpage en tâches techniques (Architecture/UML, Persistance MySQL, Couches Applicatives, Tests PHPUnit, Ergonomie).
3. **Étape 3 — Initialiser le suivi Kanban :**
   Reportez ces tâches dans votre tableau Kanban pour suivre l'avancement quotidien pendant le Sprint 1.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `sprints/sprint-1.md`
- **Critères de validation :**
  - [ ] `sprints/sprint-1.md` relie clairement `US-01` aux tâches techniques du sprint.
  - [ ] Le Sprint Goal et la Definition of Done du Sprint 1 sont formalisés.
