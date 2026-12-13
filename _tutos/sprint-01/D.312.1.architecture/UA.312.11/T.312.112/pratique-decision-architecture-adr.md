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
Notez le choix de l'architecture en 2 parties du Sprint 1 dans `docs/architecture/adr-01-consultation-article.md` (et décrivez l'organisation de départ dans `docs/architecture/architecture-initiale.md`).

## 2. Prérequis
- **Base requise :** Séparation Contrôleur léger ➔ Service, format simple d'un ADR et syntaxe Mermaid.
- **Prérequis de projet :** Socle Laravel du **Blog des Lauréats** fonctionnel depuis le Sprint 0.

## 3. Étapes de Réalisation

1. **Étape 1 — Rédiger `docs/architecture/adr-01-consultation-article.md` :** Expliquez simplement :
   - **Contexte :** En Sprint 1, on affiche les articles publiés et le détail d'un article (`US-01`). Sans séparation, le code de recherche finit dans le contrôleur.
   - **Décision :** Séparer en 2 parties : le contrôleur reçoit la demande du navigateur, et une classe Service lit les articles dans la base de données.
   - **Conséquences :** Code plus simple à lire et à tester, sans ajouter de couches inutiles.
2. **Étape 2 — Documenter `docs/architecture/architecture-initiale.md` :** Ajoutez un schéma simple des tables et des échanges (page trouvée `200` et page introuvable `404`) en Mermaid.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `docs/architecture/adr-01-consultation-article.md`
  - `docs/architecture/architecture-initiale.md`
- **Critères de validation :**
  - L'ADR-01 reste simple et présente le contexte, le choix des 2 parties et les conséquences.
  - Les schémas Mermaid couvrent le cas normal (`200`) et la page introuvable (`404`).
