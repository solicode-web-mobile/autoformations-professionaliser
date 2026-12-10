---
layout: tuto
title: "Diagramme de contexte et cas d'utilisation en Mermaid"
sous_titre: "Délimiter le système en boîte noire et modéliser les interactions acteurs en syntaxe Mermaid"
slug: "pratique-diagramme-contexte"
slug_domaine: "uml"
slug_ua: "modelisation-uml-contexte-uc"
permalink: /tutos/pratique-diagramme-contexte/
tuto_id: "T.311.211"
version: "normal"
ua: "UA.311.21"
maturite: "lab"
type: "tuto-atelier"
etape: 1003
nav_order: 1
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Avant de coder une fonctionnalité, il faut délimiter clairement ce qui fait partie du système logiciel (**boîte noire**) et qui interagit avec lui (**acteurs**). Écrire ces diagrammes en **Mermaid** permet de les versionner directement avec le code dans Git.

Cet atelier vous fait pratiquer le diagramme de contexte et le diagramme de cas d'utilisation macro en syntaxe déclarative Mermaid.

## 2. Ce que vous devez apprendre
- Distinguer un acteur primaire (déclencheur) d'un acteur secondaire.
- Tracer un diagramme de contexte délimitant les frontières du système.
- Modéliser des cas d'utilisation macro en syntaxe Mermaid reliés aux User Stories.

## 3. Travail à faire
Effectuez les recherches nécessaires et produisez une fiche de synthèse ainsi qu'un diaporama **Marp** présentant un diagramme de contexte et un diagramme de cas d'utilisation écrits en Mermaid.

Ancrez vos diagrammes et exemples sur le sujet de votre **Projet Technique individuel**.

## 4. Pistes de recherche active
- Comment représenter une « boîte noire » centrale entourée d'acteurs externes en Mermaid (`flowchart LR` ou `graph TD`) ?
- Quelle est la différence entre un acteur humain et un système tiers sur un diagramme de contexte ?
- Comment relier chaque cas d'utilisation à une User Story du Product Backlog ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/uml/modelisation-uml-contexte-uc/pratique-diagramme-contexte/`) :**
  - Fiche de synthèse Markdown (`pratique-diagramme-contexte.md`).
  - Diaporama Marp (`presentation-pratique-diagramme-contexte.md`).
- **Critères de validation :**
  - [ ] Les diagrammes Mermaid s'affichent sans erreur de syntaxe.
  - [ ] La frontière entre le système et les acteurs externes est nette.
  - [ ] Les exemples sont ancrés sur votre Projet Technique individuel.
