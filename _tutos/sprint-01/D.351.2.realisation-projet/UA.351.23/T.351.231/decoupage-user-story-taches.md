---
layout: tuto
title: "Planifier le Sprint 1, découper US-01 et publier les Issues GitHub"
sous_titre: "Rédiger sprints/sprint-1.md et publier les tâches techniques de US-01 dans GitHub Issues"
slug: "decoupage-user-story-taches"
slug_domaine: "realisation-projet"
slug_ua: "cadrage-execution-sprint1"
permalink: /tutos/decoupage-user-story-taches/
tuto_id: "T.351.231"
version: "normal"
ua: "UA.351.23"
type: "tuto-tache"
etape: 1000
nav_order: 1
branche: "sprint1"
livrable_sprint: "sprints/sprint-1.md"
---

## 1. Travail à Faire
Analysez la User Story prioritaire **US-01**, découpez-la en tâches techniques concrètes (Base de données, Back-end, Front-end, Tests), rédigez la fiche d'engagement `sprints/sprint-1.md`, puis publiez les tâches dans les **Issues GitHub** du dépôt avant de démarrer le Sprint 1.

> **Énoncé de US-01 — Lire un article (Epic 1, 2 pts) :**  
> *« En tant que lecteur, je veux lire un article publié complet afin de découvrir les conseils d'un lauréat. »*

## 2. Prérequis
- **Base requise :** Différence entre une User Story (besoin utilisateur) et une tâche technique.
- **Dossier de départ :** Résultat validé du Sprint précédent ([Sprint 0 sur GitHub]({{ site.depot_imitation_url }}/tree/main/sprint-00)).
- **Product Backlog existant (livrable S0) :** [scrum/product-backlog.md]({{ site.depot_imitation_url }}/blob/main/sprint-00/scrum/product-backlog.md).

## 3. Étapes de Réalisation

1. **Étape 1 — Découper US-01 en tâches techniques :** À partir de `scrum/product-backlog.md`, listez les tâches de **US-01** sur les 4 axes : Base de données, Back-end, Front-end et Tests.
2. **Étape 2 — Rédiger `sprints/sprint-1.md` :** Créez `sprints/sprint-1.md` avec l'objectif du Sprint 1 (Sprint Goal), les critères d'acceptation de **US-01**, le découpage des tâches et la Definition of Done du Sprint 1.
3. **Étape 3 — Publier les tâches dans les Issues GitHub :** Créez une **Issue GitHub** par tâche sur votre dépôt en mentionnant `US-01`. *(Le tableau Kanban sera utilisé dans les sessions suivantes, après maîtrise de la gestion des Issues.)*

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - **Product Backlog de référence (S0) :** [scrum/product-backlog.md]({{ site.depot_imitation_url }}/blob/main/sprint-00/scrum/product-backlog.md).
  - **Fiche d'engagement :** `sprints/sprint-1.md` ([exemple formateur]({{ site.depot_imitation_url }}/blob/main/sprint-01/sprints/sprint-1.md)).
  - **Issues GitHub** créées sur votre dépôt pour chaque tâche technique de `US-01`.
- **Critères de validation :**
  - `sprints/sprint-1.md` relie clairement `US-01` aux tâches techniques (Base de données, Back-end, Front-end, Tests) et formalise la DoD.
  - Chaque tâche est publiée en Issue GitHub et reliée à `US-01`.
