---
title: "Architecture Logicielle en 2 Couches (MVC + Service) et ADR-01"
layout: ua
code: "UA.312.11"
slug: "architecture-deux-couches-adr"
maturite: "ua-lab-non_guidee"
ordre: 1
competence: "C.312"
domaine: "D.312.1"
objectif: >
  Concevoir une architecture logicielle découplée en deux couches (Contrôleur mince IoC -> Classe Service -> Eloquent), modéliser le schéma relationnel (erDiagram) et les flux HTTP en diagramme de séquence Mermaid, et formaliser ce choix dans un ADR-01 opposable.
description: >
  Compréhension du principe de séparation des responsabilités (SoC), du rôle d'un ADR et de l'injection de dépendances, puis formalisation de l'architecture 2 couches et du modèle de données du Blog des Lauréats pour le Sprint 1.
notions:
  - "Architecture Decision Record (ADR) : contexte, décision, conséquences, alternatives"
  - "Contrôleur mince et orchestration HTTP"
  - "Inversion de contrôle et injection de dépendances (conteneur IoC de Laravel)"
  - "Modélisation de séquence HTTP en Mermaid (parcours nominal 200 et erreur 404)"
  - "Séparation des responsabilités (SoC) et patron en couches (Contrôleur -> Service -> Eloquent)"
livrable: >
  ADR-01 (docs/architecture/adr-01-architecture-couches.md) et schéma de données erDiagram / séquence (docs/architecture/schema-donnees.md).
travail_a_faire: >
  Comparer contrôleur obèse et contrôleur mince, rédiger l'ADR-01 justifiant l'architecture 2 couches (Contrôleur -> ArticleService -> Article), et modéliser le schéma erDiagram et le diagramme de séquence HTTP en Mermaid.
---
