---
title: "Architecture MVC + Service : Intégrité Référentielle et Routage Admin (ADR-02)"
layout: ua
code: "UA.312.12"
slug: "adr-02-categories-routage-admin"
type: "ua-tuto"
ordre: 3
competence: "C.312"
domaine: "D.312.1"
objectif: >
  Concevoir la double protection contre la suppression d'une catégorie liée (MySQL restrictOnDelete + DomainException dans le Service) et isoler les routes /admin/categories dans l'ADR-02.
description: >
  Concevoir la double protection contre la suppression d'une catégorie liée (MySQL restrictOnDelete + DomainException dans le Service) et isoler les routes /admin/categories dans l'ADR-02.
notions:
  - "Séparation des responsabilités (SoC) et patron en couches : Séparer le contrôle d'intégrité métier dans CategoryService de la réponse HTTP et alerte utilisateur dans CategoryController."
  - "Contrôleur mince et orchestration HTTP : Isoler le routage d'administration sous le préfixe /admin/categories avec validation déclarative FormRequest."
  - "Architecture Decision Record (ADR) : Documenter le contexte, la décision retenue et les conséquences dans docs/architecture/adr-02-categories-filtrage.md."
---
