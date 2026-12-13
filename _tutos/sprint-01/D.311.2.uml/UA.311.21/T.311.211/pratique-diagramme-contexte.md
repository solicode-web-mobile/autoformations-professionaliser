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
type: "tuto-atelier"
etape: 1005
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Enjeux
Avant de coder une fonctionnalité, vous devez montrer ce qui appartient à l'application (**boîte noire**) et qui l'utilise (**acteurs**). Écrire ces schémas en **Mermaid** permet de les garder dans Git avec votre code.

Cet atelier vous fait pratiquer le diagramme de contexte et le diagramme de cas d'utilisation en Mermaid.

## 2. Ce que vous devez apprendre
- Distinguer un acteur primaire (qui lance l'action) d'un acteur secondaire.
- Tracer un diagramme de contexte qui sépare l'application de son environnement externe.
- Écrire un diagramme de cas d'utilisation simple en Mermaid relié aux User Stories.

## 3. Travail à faire
Ancrez vos diagrammes et exemples sur votre **Projet Technique individuel** (la solution de référence du formateur dans `solution-ua-lab/` illustre le cas modèle **TodoList**, sans format Slide).

1. **Étape 1 — Identifier les acteurs :** Listez les acteurs primaires et secondaires de votre Projet Technique.
2. **Étape 2 — Dessiner le diagramme de contexte :** Rédigez un bloc `flowchart LR` Mermaid montrant le système comme une boîte noire.
3. **Étape 3 — Modéliser les cas d'utilisation :** Écrivez les cas d'utilisation principaux en Mermaid et reliez-les à vos besoins.

## 4. Pistes de recherche active
- Comment représenter une « boîte noire » centrale entourée d'acteurs externes en Mermaid (`flowchart LR` ou `graph TD`) ?
- Quelle est la différence entre un acteur humain et un système externe sur un diagramme de contexte ?
- Comment relier chaque cas d'utilisation à une User Story du Product Backlog ?

## 5. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/uml/modelisation-uml-contexte-uc/pratique-diagramme-contexte/decouvrir-pratique-diagramme-contexte.md`
- **Critères de validation :**
  - Les diagrammes Mermaid s'affichent sans erreur de syntaxe.
  - La frontière entre le système et les acteurs externes est nette.
  - Les exemples sont ancrés sur votre Projet Technique individuel.

## 6. Glossaire
- **Boîte noire :** Vue d'un système où l'on montre ses entrées et sorties sans montrer son code interne.
- **Acteur :** Utilisateur ou système externe qui interagit avec l'application.
