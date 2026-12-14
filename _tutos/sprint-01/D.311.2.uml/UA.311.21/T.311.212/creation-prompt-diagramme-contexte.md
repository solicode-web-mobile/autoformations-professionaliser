---
layout: tuto
title: "Modéliser le contexte et les cas d'utilisation du Blog (US-01)"
sous_titre: "Documenter le périmètre fonctionnel de consultation publique en Mermaid"
slug: "creation-prompt-diagramme-contexte"
slug_domaine: "uml"
slug_ua: "modelisation-uml-contexte-uc"
permalink: /tutos/creation-prompt-diagramme-contexte/
tuto_id: "T.311.212"
version: "normal"
ua: "UA.311.21"
type: "tuto-tache"
etape: 1041
nav_order: 2
branche: "sprint1"
livrable_sprint: "docs/conception/uml-contexte-usecases.md"
---

## 1. Travail à Faire
Modélisez le diagramme de contexte (acteurs `Visiteur` et `Lauréat`) et les cas d'utilisation de consultation publique du **Blog des Lauréats** en Mermaid dans `docs/conception/uml-contexte-usecases.md`, avec un lien clair vers **US-01**.

## 2. Prérequis
- **Base requise :** Diagramme de contexte boîte noire, acteurs primaires/secondaires et syntaxe Mermaid.
- **Prérequis de projet :** Product Backlog initial et User Story **US-01** disponibles sur la branche `sprint1`.

## 3. Étapes de Réalisation

1. **Étape 1 — Créer le fichier de conception :** Ouvrez ou créez le fichier `docs/conception/uml-contexte-usecases.md`.
2. **Étape 2 — Écrire le diagramme de contexte boîte noire (`usecase-beta`) :** Utilisez la syntaxe officielle [Mermaid Use Case](https://mermaid.js.org/syntax/usecase.html) avec `usecase-beta`, le système entre crochets (`Blog[Blog des Lauréats]`) et ses acteurs externes (`Visiteur`, `Lauréat`) reliés par `Acteur -- Message -- Blog`.
3. **Étape 3 — Modéliser les cas d'utilisation de US-01 (`usecase-beta`) :** Décrivez en `usecase-beta` (ellipses `(...)` dans un `systemBoundary "Blog des Lauréats"`) les cas d'utilisation du Sprint 1 (*Consulter la liste des articles publiés*, *Lire un article publié*) et reliez-les à `US-01`.

## 4. Livrables & Critères de Validation
- **Livrable attendu :** `docs/conception/uml-contexte-usecases.md`.
- **Critères de validation :**
  - Le diagramme de contexte isole clairement le système des acteurs externes.
  - Les cas d'utilisation traduisent fidèlement `US-01` (liste d'accueil et détail d'un article).
  - La syntaxe Mermaid est valide sans erreur de rendu.
