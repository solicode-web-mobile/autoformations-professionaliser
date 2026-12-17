---
title: "Projet Fil Rouge — Plateforme Cinéma : Travail complet du Sprint 1 (MVC + Couche Service)"
layout: projet-fil-rouge
code: "Sprint 1"
session: "S1"

travail_a_faire: >
  Refaire en autonomie par **prompts d'ingénierie structurés** (et supervision critique) l'**ensemble du travail du Sprint 1 appris sur le Blog** appliqué à votre **Projet Fil Rouge (Plateforme Cinéma)** :

  1. **Planification Scrum, Architecture & UML (Itération 1) :** Découper la User Story principale de consultation d'un film (`sprints/sprint-1.md` + Issues GitHub), rédiger `docs/architecture/adr-01-consultation-film.md` justifiant l'architecture **MVC + Couche Service** avec son schéma des couches, et tracer les diagrammes UML Itération 1 (`uml-contexte-iteration-1.md`, cas d'utilisation par Acteur et par Sprint, classes statiques `Film`).

  2. **Base de données MySQL & Couches Applicatives :** Rédiger les prompts pour générer la migration `films`, le modèle Eloquent `Film` (`#[Fillable]`, `casts()`, `scopePublished()`), `FilmFactory` / `FilmSeeder`, `FilmService` (listing paginé et gestion `ModelNotFoundException`), les contrôleurs minces, les routes nommées, le layout maître Blade (`favicon.svg`, Tailwind CSS / Preline UI), l'accueil paginé, la page détail et la vue `404`.

  3. **Tests PHPUnit & Clôture Scrum :** Générer et valider les tests PHPUnit (`FilmServiceTest` et `FilmConsultationTest` avec `RefreshDatabase`), rédiger le rapport DoD (`docs/qualite/rapport-dod-sprint-1.md`), animer la Sprint Review 1 (avec test de l'application), affiner le backlog du Sprint 2 et clôturer par la Rétrospective 1.

livrable:
  - "Planification Sprint 1 (`sprints/sprint-1.md` + Issues) et prompts UML Itération 1 + `ADR-01` (`MVC + Couche Service`)"
  - "Prompts de persistance MySQL (`films`, modèle `Film`, `FilmFactory`, `FilmSeeder`)"
  - "Prompts de couches applicatives (`FilmService`, contrôleurs minces, layout Blade, accueil paginé, détail, `404`)"
  - "Prompts de tests PHPUnit (Unit & Feature avec `RefreshDatabase`) et clôture Scrum (DoD, Review 1, Refinement S2, Rétrospective 1)"
---
