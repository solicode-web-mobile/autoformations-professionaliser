---
title: "S2 — Dynamisation Accueil & Gestion des Catégories"
tuto_title: "Dynamisation Accueil & Gestion des Catégories"

layout: session
code: "S2"
niveau: "N3"
reference: "DMB-N3-S2"
duree: 80
sprint: "Sprint 2"
branche_imitation: "main/sprint-02"
depot_cible: "https://github.com/labs-web/solution-imitation-n3/tree/main/sprint-02"
statut: "À venir"

objectif: >
  À la fin de cette session, vous serez capable de concevoir et tester une maquette S2, faire évoluer le modèle UML (Itération 2) et l'ADR-02, relier les tables MySQL en 1:N, implémenter le carrousel, le filtrage par catégorie et le CRUD /admin/categories sous Laravel avec FormRequest et 27 tests PHPUnit au vert.

prerequis:
  - "Socle Laravel, architecture MVC + Couche Service et User Stories US-02/US-03 validés au Sprint S1."

description: |
  Pendant cette session, vous avancez en 4 grandes étapes :

  1. **Planifier et conduire l'Itération 2 Design Thinking :** découper US-02, US-03A et US-03B (`sprint-2.md` + Issues), modéliser le User Flow S2, prototyper les maquettes HTML et les tester avec les utilisateurs avant de coder.
  2. **Choisir l'architecture et modéliser (Itération 2) :** rédiger `ADR-02` (`restrictOnDelete` + `DomainException` + `/admin/categories`) et tracer les diagrammes UML Itération 2 (cas d'utilisation Visiteur/Admin/Sprint 2 et classes statiques `Category` 1..0-* `Article`).
  3. **Développer les relations 1:N, services, FormRequests et vues Preline UI :** créer `categories`, relier `articles`, coder `CategoryService`/`ArticleService`, `Store/UpdateCategoryRequest`, `Admin\CategoryController`, le carrousel, le filtrage `?category=`, l'état vide et les vues `/admin/categories`.
  4. **Tester et clôturer :** valider `27` tests PHPUnit (`blog_laureats_s2_test`), rédiger le rapport DoD, animer la Sprint Review 2 (avec test de l'application), affiner le Sprint 3 et réaliser la Rétrospective 2.

uas:
  - "UA.352.15"
  - "UA.311.13"
  - "UA.312.12"
  - "UA.311.22"
  - "UA.321.14"
  - "UA.321.15"
  - "UA.331.13"
  - "UA.352.16"

prototype:
  - "Prototype 2"

live_coding:
  titre: "Épreuve Certificative : Live Coding (40 min)"
  duree: 40
  modalite: "Individuel, 40 minutes sans assistance (65 % de la note)"
  support: "Projet Technique (Portfolio Développeur)"
  objectif: "Créer la migration de la table `skills` (`id`, `name`, `category`, `level`, `timestamps`), créer le modèle Eloquent `Skill`, développer le contrôleur de ressource `SkillController` avec les actions `index`, `create`, `store` et concevoir la vue Blade du formulaire de création avec validation et affichage des erreurs."
  exclusions: "Aucune analyse préalable, aucun diagramme UML, aucun ADR, aucun Design Thinking, aucun backlog Scrum."

projet_fil_rouge:
  - "Sprint 2"

nav_order: 2
---
