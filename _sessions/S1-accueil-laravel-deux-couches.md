---
title: "S1 — Création de la Page d'Accueil sous Laravel"
tuto_title: "Création de la Page d'Accueil sous Laravel"

layout: session
code: "S1"
niveau: "N3"
reference: "DMB-N3-S1"
duree: 80
sprint: "Sprint 1"
branche_imitation: "main/sprint-01"
depot_cible: "https://github.com/labs-web/solution-imitation-n3/tree/main/sprint-01"
statut: "À venir"

objectif: >
  À la fin de cette session, vous serez capable de créer la page d'accueil dynamique et la page d'un article sous Laravel, avec une base de données MySQL, une architecture en 2 couches (Contrôleur et Service), une page d'erreur 404 et des tests automatiques PHPUnit.

prerequis:
  - "Socle technique et maquette d'accueil validés au Sprint S0 (branche s0-maquette-accueil-cadrage)."

description: |
  Pendant cette session, vous avancez en 4 grandes étapes :

  1. **Planifier et concevoir :** découper la User Story US-01, choisir l'architecture en 2 couches (ADR-01) et dessiner les diagrammes UML en Mermaid.
  2. **Créer la base de données et les couches :** configurer la table `articles` avec Eloquent, créer `ArticleService`, les contrôleurs minces et les vues Blade (avec erreur 404).
  3. **Tester l'application :** écrire des tests unitaires et Feature PHPUnit avec `RefreshDatabase` sur la base de test MySQL.
  4. **Valider et clôturer :** mener des tests d'utilisabilité, vérifier la Definition of Done et préparer le Sprint 2.

uas:
  - "UA.351.23"
  - "UA.312.11"
  - "UA.311.21"
  - "UA.321.12"
  - "UA.321.13"
  - "UA.331.12"
  - "UA.311.13"
  - "UA.351.24"

prototype:
  - "Prototype 1"

projet_fil_rouge:
  - "Sprint 1"

nav_order: 1
---
