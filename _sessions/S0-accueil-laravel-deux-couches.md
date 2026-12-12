---
title: "S1 — Création de la Page d'Accueil sous Laravel"
tuto_title: "Création de la Page d'Accueil sous Laravel"

layout: session
code: "S1"
niveau: "N3"
reference: "DMB-N3-S1"
duree: 80
sprint: "Sprint 1"
branche_imitation: "s1-accueil-laravel-deux-couches"
depot_cible: "https://github.com/labs-web/projet-imiation-n3/tree/s1-accueil-laravel-deux-couches"
statut: "À venir"

objectif: >
  Développer sous Laravel 13 la page d'accueil dynamique et la consultation publique d'un article du Blog des Lauréats : architecture logicielle en 2 couches découplées (Contrôleur mince -> ArticleService -> Eloquent), table articles sous MySQL 8.0 (Migration, Modèle, Factory, Seeder), gabarits Blade sous Tailwind v4 / Preline UI avec gestion de l'erreur 404, et couverture par 11 tests PHPUnit au vert.

prerequis:
  - "Socle technique et maquette d'accueil validés au Sprint S0 (branche s0-maquette-accueil-cadrage)."

description: >
  Session dédiée au premier incrément dynamique sous Laravel : conception d'architecture en 2 couches (MVC + Service) et ADR-01, modélisation UML (contexte boîte noire et cas d'utilisation en Mermaid), persistance MySQL (migration, modèle Article, Factory et Seeder), couches applicatives (ArticleService, HomeController, ArticleController, Blade et erreur 404), tests unitaires et Feature PHPUnit avec RefreshDatabase, tests d'utilisabilité ergonomique et clôture agile du Sprint 1.

uas:
  - "UA.312.11"
  - "UA.311.21"
  - "UA.321.12"
  - "UA.321.13"
  - "UA.331.12"
  - "UA.311.13"
  - "UA.351.23"

prototype:
  - "Prototype 1"

projet_fil_rouge:
  - "Sprint 1"

nav_order: 1
---
