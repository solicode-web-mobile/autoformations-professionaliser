---
layout: tuto
title: "Rédiger la fiche ADR-01 du Blog"
sous_titre: "Noter le choix de l'architecture en 2 parties dans docs/architecture/adr-01-consultation-article.md"
slug: "pratique-decision-architecture-adr"
slug_domaine: "architecture"
slug_ua: "architecture-deux-couches-adr"
permalink: /tutos/pratique-decision-architecture-adr/
tuto_id: "T.312.112"
version: "normal"
ua: "UA.312.11"
type: "tuto-tache"
etape: 1021
nav_order: 2
branche: "sprint1"
livrable_sprint: "docs/architecture/adr-01-consultation-article.md"
---

## 1. Travail à Faire
Documentez le choix de l'architecture en 2 couches du Sprint 1 dans `docs/architecture/adr-01-consultation-article.md` et décrivez l'architecture de départ ainsi que le modèle de données dans `docs/architecture/architecture-initiale.md`.

## 2. Prérequis
- **Base requise :** Séparation Contrôleur léger ➔ Service métier, format simple d'un ADR et syntaxe Mermaid.
- **Prérequis de projet :** Cadrage du **Blog des Lauréats** (Sprint 0 et cas d'utilisation de `US-01`).

## 3. Étapes de Réalisation

1. **Étape 1 — Rédiger `docs/architecture/adr-01-consultation-article.md` :** Expliquez de manière purement architecturale :
   - **Contexte :** En Sprint 1, l'application doit afficher les articles publiés et le détail d'un article (`US-01`). Sans séparation des responsabilités, la logique d'accès aux données se mélange à la couche de présentation.
   - **Décision :** Séparer en 2 couches : le Contrôleur reçoit la demande de l'utilisateur et renvoie la vue, tandis que le Service métier gère la logique et interroge la base de données.
   - **Conséquences :** Architecture plus lisible, évolutive et facile à tester, sans ajouter de couches inutiles.
2. **Étape 2 — Documenter `docs/architecture/architecture-initiale.md` :** Ajoutez le schéma de l'architecture en 2 couches (`flowchart LR`) et le schéma relationnel initial (`erDiagram`) en Mermaid.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `docs/architecture/adr-01-consultation-article.md`
  - `docs/architecture/architecture-initiale.md`
- **Critères de validation :**
  - L'ADR-01 reste au niveau architecture (sans détails de code d'un framework) et présente le contexte, le choix des 2 couches et les conséquences.
  - `architecture-initiale.md` contient le schéma des 2 couches et le modèle relationnel initial en Mermaid.
