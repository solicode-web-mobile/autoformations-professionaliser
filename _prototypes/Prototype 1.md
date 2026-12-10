---
title: "Projet Technique — Portfolio Développeur : Page d'Accueil & Détail Projet (2 Couches)"
layout: prototype
code: "Prototype 1"
session: "S1"

travail_a_faire: >
  Transposer en autonomie individuelle les acquis du Sprint 1 sur votre **Portfolio Développeur** sous Laravel :

  1. **Modélisation & Architecture 2 Couches :** Formaliser le diagramme de contexte et cas d'utilisation en Mermaid, rédiger l'ADR-01 et modéliser le schéma de données (`erDiagram` et diagramme de séquence HTTP 200/404).

  2. **Persistance MySQL & Couches Applicatives :** Créer la migration de la table `projects`, le modèle Eloquent `Project`, sa Factory et son Seeder ; implémenter `ProjectService`, le contrôleur mince `HomeController` (avec injection IoC), la route nommée dans `web.php`, les vues Blade responsives sous Tailwind CSS / Preline UI et la gestion de l'erreur 404.

  3. **Tests Automatisés & Épreuve Live Coding (40 min) :** Couvrir `ProjectService` et les routes publiques par des tests PHPUnit avec `RefreshDatabase` sur MySQL de test, et réaliser la tranche verticale Live Coding (40 min chrono) : service métier `ProjectService`, contrôleur mince `HomeController`, route nommée et vue Blade responsive gérant la collection vide.

livrable:
  - "Diagramme de contexte et cas d'utilisation Mermaid (`docs/conception/contexte-cas-utilisation.md`)"
  - "ADR-01 et schéma de données (`docs/architecture/adr-01-architecture-couches.md`, `docs/architecture/schema-donnees.md`)"
  - "Persistance MySQL : migration `projects`, modèle `Project`, `ProjectFactory` et `ProjectSeeder`"
  - "Couches applicatives : `ProjectService`, contrôleur mince `HomeController`, routes, vues Blade (layout maître + 404)"
  - "Tests PHPUnit (Unit & Feature) au vert avec `RefreshDatabase`"
---
