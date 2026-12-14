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
etape: 1040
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
Ancrez vos diagrammes et exemples sur votre **Projet Technique individuel** *(cet atelier ne contient pas de solution formateur)*.

1. **Étape 1 — Identifier les acteurs :** Listez les acteurs primaires et secondaires de votre Projet Technique.
2. **Étape 2 — Dessiner le diagramme de contexte (`usecase-beta`) :** Utilisez la syntaxe officielle [Mermaid Use Case (`usecase-beta`)](https://mermaid.js.org/syntax/usecase.html) en représentant le système comme un rectangle `[...]` et les messages sur les liens (`Acteur -- Message -- Systeme`) :

```mermaid
usecase-beta
actor Visiteur("Visiteur")
Blog[Blog des Lauréats]
Visiteur -- Consulte les articles -- Blog
```

3. **Étape 3 — Modéliser les cas d'utilisation (`usecase-beta`) :** Écrivez les cas d'utilisation principaux entre parenthèses `(...)` (`Cas(Libellé)`) reliés à vos besoins :

```mermaid
usecase-beta
actor Visiteur("Visiteur")
Lire(Consulter la liste des articles)
Visiteur -- Demande la page -- Lire
```

## 4. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/uml/modelisation-uml-contexte-uc/pratique-diagramme-contexte/decouvrir-pratique-diagramme-contexte.md`
- **Critères de validation :**
  - Les diagrammes Mermaid s'affichent sans erreur de syntaxe.
  - La frontière entre le système et les acteurs externes est nette.
  - Les exemples sont ancrés sur votre Projet Technique individuel.

## 5. Glossaire
- **Boîte noire :** Vue d'un système où l'on montre ses entrées et sorties sans montrer son code interne.
- **Acteur :** Utilisateur ou système externe qui interagit avec l'application.
