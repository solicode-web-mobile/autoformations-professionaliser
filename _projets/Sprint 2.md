---
title: "Projet Fil Rouge — Plateforme Cinéma : Travail complet du Sprint 2 (Genres, Carrousel & CRUD Admin)"
layout: projet-fil-rouge
code: "Sprint 2"
session: "S2"

travail_a_faire: >
  Refaire en autonomie par **prompts d'ingénierie structurés** (et supervision critique) l'**ensemble du travail du Sprint 2 appris sur le Blog** appliqué à votre **Projet Fil Rouge (Plateforme Cinéma)** :

  1. **Planification & Itération 2 Design Thinking :** Découper les User Stories du Sprint 2 (`sprints/sprint-2.md` + Issues GitHub : carrousel des 3 derniers films, filtrage public par genre, CRUD `/admin/genres`), tracer le User Flow S2 (`docs/conception/maquettes-sprint-2.md`), prototyper les maquettes HTML (`sprint-2-accueil.html`, `admin/genres.html`) et tester la maquette avec les utilisateurs (`design-thinking/test-prototype-sprint-2.md`).

  2. **Architecture `ADR-02` & Modélisation UML (Itération 2) :** Rédiger `docs/architecture/adr-02-genres-filtrage.md` (double protection `restrictOnDelete` + `DomainException`, préfixe `/admin/genres`, filtrage `/?genre=slug`, `FormRequest`) et tracer les diagrammes UML Itération 2 (`uml-cas-spectateur-iteration-2.md`, `uml-cas-admin-iteration-2.md`, `uml-cas-sprint-2-iteration-2.md` et classes statiques `Genre` `1` -> `0..*` `Film`).

  3. **Persistance MySQL, Couches Applicatives, Tests & Clôture Scrum :** Rédiger les prompts pour générer les migrations `genres` et `genre_id` (`restrictOnDelete()`), les modèles `Genre` / `Film` (`hasMany` / `belongsTo`), `GenreService` / `FilmService` (`with`, `withCount`, `when`, `whereHas`, `limit`, `withQueryString`), `StoreGenreRequest` / `UpdateGenreRequest`, `Admin\GenreController`, les vues Blade Preline UI (carrousel, filtres, état vide, `/admin/genres`), les tests PHPUnit (`RefreshDatabase`) et la clôture Scrum (`rapport-dod-sprint-2.md`, `pv-review-2.md` + test utilisateur, `backlog-refinement-s3.md`, `retrospective-2.md`).

livrable:
  - "Planification Sprint 2 (`sprints/sprint-2.md` + Issues) et Itération 2 Design Thinking (maquettes HTML S2 + `test-prototype-sprint-2.md`)"
  - "Architecture `ADR-02` et diagrammes UML Itération 2 (`uml-cas-*-iteration-2.md`, `uml-classes-iteration-2.md`)"
  - "Persistance MySQL (`genres`, `genre_id`), services (`GenreService`, `FilmService`), `FormRequest`, contrôleurs et vues Preline UI"
  - "Tests PHPUnit au vert (`RefreshDatabase`) et clôture Scrum (DoD, Review 2 + test app, Refinement S3, Rétrospective 2)"
---
