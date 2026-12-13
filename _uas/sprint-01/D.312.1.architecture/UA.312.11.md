---
title: "Architecture en 2 couches (MVC + Service) et ADR-01"
layout: ua
code: "UA.312.11"
slug: "architecture-deux-couches-adr"
type: "ua-lab-non-guide"
ordre: 2
competence: "C.312"
domaine: "D.312.1"
objectif: >
  Séparer le code en deux couches (Contrôleur mince et classe Service), dessiner les diagrammes de données et de séquence en Mermaid, puis écrire la décision d'architecture ADR-01.
description: >
  Séparer le code en deux couches (Contrôleur mince et classe Service), dessiner les diagrammes de données et de séquence en Mermaid, puis écrire la décision d'architecture ADR-01.
notions:
  - "Architecture Decision Record (ADR) : Document court qui explique un choix technique : contexte, décision et conséquences."
  - "Contrôleur mince : Contrôleur léger qui reçoit la requête HTTP et appelle un Service."
  - "Injection de dépendances (IoC) : Laravel fournit automatiquement le Service demandé dans le constructeur du contrôleur."
  - "Diagramme de séquence HTTP en Mermaid : Schéma montrant le trajet de la requête (succès 200 et erreur 404)."
  - "Séparation des responsabilités : Séparer les vues, la logique métier (Service) et l'accès aux données (Eloquent)."
---
