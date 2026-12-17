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
  À la fin de cette session, vous serez capable de créer la page d'accueil dynamique et la page d'un article sous Laravel, avec une base de données MySQL, une architecture MVC + Couche Service, une page d'erreur 404 et des tests automatiques PHPUnit.

prerequis:
  - "Socle technique et maquette d'accueil validés au Sprint S0 (branche s0-maquette-accueil-cadrage)."

description: |
  Pendant cette session, vous avancez en 4 grandes étapes :

  1. **Planifier, choisir l'architecture et modéliser :** découper la User Story US-01 (`sprint-1.md` + Issues), choisir l'architecture **MVC + Couche Service** (`ADR-01`) et tracer les diagrammes UML (**Itération 1** : contexte, cas d'utilisation et classes statiques).
  2. **Créer la base de données et les couches :** configurer la table `articles` avec Eloquent, créer `ArticleService`, les contrôleurs minces, les vues Blade (avec pagination et page `404`).
  3. **Tester automatiquement l'application :** isoler la base de test (`blog_laureats_s1_test`) avec `RefreshDatabase` et écrire `ArticleServiceTest` et `ArticleConsultationTest`.
  4. **Valider et clôturer :** vérifier la Definition of Done, animer la Sprint Review 1 (avec test de l'application par les utilisateurs), affiner le backlog du Sprint 2 et réaliser la Rétrospective 1.

uas:
  - "UA.352.13"
  - "UA.312.11"
  - "UA.311.21"
  - "UA.321.12"
  - "UA.321.13"
  - "UA.331.12"
  - "UA.352.14"

prototype:
  - "Prototype 1"

live_coding:
  titre: "Épreuve Certificative : Live Coding (40 min)"
  duree: 40
  modalite: "Individuel, 40 minutes sans assistance (65 % de la note)"
  support: "Projet Technique (Portfolio Développeur)"
  objectif: "Écrire le service métier `ProjectService` pour récupérer les projets actifs ordonnés par date, créer le contrôleur mince `HomeController` avec injection du service, déclarer la route nommée `web.php` et concevoir la vue Blade responsive sous Preline UI avec gestion de la collection vide."
  exclusions: "Aucune analyse préalable, aucun diagramme UML, aucun ADR, aucun Design Thinking, aucun backlog Scrum."

projet_fil_rouge:
  - "Sprint 1"

nav_order: 1
---
