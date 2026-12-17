---
layout: tuto
title: "Planifier le Sprint 2, découper US-02/US-03 et publier les Issues GitHub"
sous_titre: "Rédiger sprints/sprint-2.md avec les messages de commit et publier les 7 Issues GitHub"
slug: "planifier-sprint-2-issues"
slug_domaine: "realisation-projet-sprints"
slug_ua: "cadrage-execution-sprint2"
permalink: /tutos/planifier-sprint-2-issues/
tuto_id: "T.352.151"
version: "normal"
ua: "UA.352.15"
type: "tuto-tache"
etape: 2000
nav_order: 1
branche: "sprint2"
livrable_sprint: "sprints/sprint-2.md"
---

## 1. Travail à Faire
Analysez les User Stories du Sprint 2 (**US-02**, **US-03A** et **US-03B**), découpez-les en **7 tâches techniques** couvrant tout le sprint, rédigez la fiche d'engagement `sprints/sprint-2.md` (avec les **messages de commit** associés à chaque Issue), puis publiez ces 7 tâches dans les **Issues GitHub** de votre dépôt.

> **Énoncés des User Stories (Product Backlog Itération 1 — Epic 1 & Epic 4, 8 pts au total) :**
> - **US-02 — Voir les articles sur l'accueil (3 pts) :** *« En tant que lecteur, je veux voir les derniers articles sur la page d'accueil afin de suivre les nouveautés. »*
> - **US-03A — Filtrer les articles par catégorie (2 pts) :** *« En tant que lecteur, je veux filtrer les articles par catégorie afin de trouver vite un sujet. »*
> - **US-03B — Gérer les catégories (3 pts) :** *« En tant qu'administrateur, je veux gérer les catégories afin d'organiser le blog. »*

## 2. Prérequis
- **Base requise :** Découpage d'une User Story en tâches techniques et fermeture d'une Issue par commit (`Closes #X`).
- **Dossier de départ :** Résultat validé du Sprint précédent ([Sprint 1 sur GitHub]({{ site.depot_imitation_url }}/tree/main/sprint-01)).
- **Product Backlog du Sprint précédent (Itération 1) :** [scrum/product-backlog-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/scrum/product-backlog-iteration-1.md).

## 3. Étapes de Réalisation

1. **Étape 1 — Relire le Product Backlog depuis le Sprint 1 :** Partez du dossier du Sprint 1 (`sprint-01`), ouvrez `scrum/product-backlog-iteration-1.md` et `scrum/backlog-refinement-s2.md`, puis vérifiez les critères d'acceptation de **US-02**, **US-03A** et **US-03B** (**8 points** au total).
2. **Étape 2 — Découper US-02, US-03A et US-03B en 7 tâches techniques :** Organisez le travail du Sprint 2 en **7 grands blocs**, dans l'ordre du flux de travail :
   - **Tâche 1 (`#1`) :** Planifier le Sprint 2 et préparer les Issues GitHub.
   - **Tâche 2 (`#2`) :** Conduire l'Itération 2 Design Thinking (User Flow, maquettes d'accueil/admin et test de la maquette avec les utilisateurs).
   - **Tâche 3 (`#3`) :** Faire évoluer les diagrammes UML à l'Itération 2 (cas d'utilisation et diagramme de classes).
   - **Tâche 4 (`#4`) :** Créer la table des catégories, relier les articles en base de données et peupler des données de test.
   - **Tâche 5 (`#5`) :** Développer la logique métier, la validation des formulaires, les contrôleurs, les routes et les vues de l'accueil et de l'administration.
   - **Tâche 6 (`#6`) :** Écrire et valider la suite de tests automatisés PHPUnit sur la base de test dédiée.
   - **Tâche 7 (`#7`) :** Contrôler la Definition of Done, animer la Sprint Review 2 (avec test de l'application), affiner le Sprint 3 et réaliser la Rétrospective 2.
3. **Étape 3 — Rédiger `sprints/sprint-2.md` avec les messages de commit :** Créez le fichier `sprints/sprint-2.md` avec :
   - La fiche d'identification du Sprint 2 et son **Sprint Goal** (carrousel, filtrage par catégorie et CRUD admin des catégories).
   - Les User Stories sélectionnées (**US-02**, **US-03A**, **US-03B**) et leur capacité (**8 Story Points**).
   - La liste des **7 Issues (`#1` à `#7`)** avec pour chacune son travail et son **message de commit** (`Closes #1` à `Closes #7`).
   - La **Definition of Done (DoD)** du Sprint 2.
4. **Étape 4 — Publier les 7 Issues GitHub :** Ouvrez une **Issue GitHub** par tâche sur votre dépôt en indiquant `Sprint 2` et la User Story concernée (`US-02`, `US-03A` ou `US-03B`). Pendant tout le Sprint 2, fermez chaque Issue automatiquement par son commit avec `Closes #<numéro>`. *(Le tableau Kanban sera utilisé dans les sessions suivantes, après maîtrise complète des Issues.)*

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `sprints/sprint-2.md` (Sprint Goal, US sélectionnées, 7 Issues avec messages de commit `Closes #1` à `Closes #7` et DoD).
  - **7 Issues GitHub** créées sur votre dépôt pour le Sprint 2.
- **Résultat de référence du formateur :** [sprints/sprint-2.md]({{ site.depot_imitation_url }}/blob/main/sprint-02/sprints/sprint-2.md).
- **Critères de validation :**
  - `sprints/sprint-2.md` couvre `US-02`, `US-03A` et `US-03B`, associe chaque Issue (`#1`–`#7`) à son message de commit (`Closes #X`) et définit la DoD du Sprint 2.
  - Les 7 Issues GitHub sont publiées et prêtes à être fermées par commit (`Closes #1` à `Closes #7`).
