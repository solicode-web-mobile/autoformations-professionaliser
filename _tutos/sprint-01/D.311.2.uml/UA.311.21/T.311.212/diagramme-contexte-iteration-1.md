---
layout: tuto
title: "Délimiter le système avec le diagramme de contexte (Itération 1)"
sous_titre: "Tracer la boîte noire du Blog et ses acteurs externes dans docs/analyse/uml-contexte-iteration-1.md"
slug: "diagramme-contexte-iteration-1"
slug_domaine: "uml"
slug_ua: "modelisation-uml-contexte-uc"
permalink: /tutos/diagramme-contexte-iteration-1/
tuto_id: "T.311.212"
version: "normal"
ua: "UA.311.21"
type: "tuto-sequence"
etape: 1041
nav_order: 2
branche: "sprint1"
livrable_sprint: "docs/analyse/uml-contexte-iteration-1.md"
---

## 1. Contexte & Objectif
Vous démarrez la phase **Analyse** de la modélisation du **Blog des Lauréats**.

À partir des fiches personas créées au Sprint 0, vous allez tracer l'**Itération 1** du **diagramme de contexte** dans `docs/analyse/uml-contexte-iteration-1.md`.

## 2. Fichiers de départ (à compléter)
- Consultez `docs/analyse/personas.md` et `scrum/product-backlog.md` issus du Sprint 0 pour identifier les acteurs externes du système.

## 3. Notions Essentielles

### 3.1 Le diagramme de contexte (boîte noire)
Le **diagramme de contexte** place l'application au centre comme une **boîte noire** (on ne montre pas son code interne).
Tout autour, on place les **acteurs externes** (utilisateurs humains ou systèmes tiers) qui échangent avec elle.
- Dans `docs/analyse/personas.md`, vous avez déjà identifié 3 acteurs : **Visiteur / Apprenant (*Youssef*)**, **Lauréat Auteur (*Sara*)** et **Modérateur / Admin (*Karim*)**.
- Placer le fichier dans `docs/analyse/` montre qu'il s'agit d'un livrable d'**Analyse** (et non de conception technique).

### 3.2 Traçabilité avec le numéro d'itération (`-iteration-1.md`)
Le fichier s'appelle **`uml-contexte-iteration-1.md`** car **numéro d'itération = numéro de Sprint** (`Sprint 1` ➔ `iteration-1`).
- S'il n'y a pas de nouvel acteur externe au Sprint 2, vous ne créez pas de fichier `iteration-2` : vous gardez `uml-contexte-iteration-1.md`.
- Si un nouvel acteur externe apparaît plus tard au Sprint 5 (par exemple un client mobile API), vous créerez directement `uml-contexte-iteration-5.md` sans créer `iteration-2..4` et sans supprimer `iteration-1`.

### 3.3 Réaliser le diagramme avec la syntaxe Mermaid (`usecase-beta`)
En Markdown, on utilise Mermaid ([documentation `usecase-beta`](https://mermaid.js.org/syntax/usecase.html)) :
- Le système est écrit entre crochets : `Blog[Blog des Lauréats]`.
- Chaque acteur est déclaré avec `actor Nom("Libellé")`.
- Les échanges s'écrivent avec `Acteur -- Message -- Blog`.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `docs/analyse/uml-contexte-iteration-1.md` :**
   Ajoutez l'en-tête indiquant la phase (**Analyse**) et le numéro d'itération (**Itération 1**), puis tracez le bloc suivant (voir [uml-contexte-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-contexte-iteration-1.md)) :

```mermaid
usecase-beta
actor Visiteur("Visiteur / Apprenant (Youssef)")
actor Laureat("Lauréat Auteur (Sara)")
actor Moderateur("Modérateur / Admin (Karim)")
Blog[Blog des Lauréats]

Visiteur -- Consulte les articles -- Blog
Laureat -- Rédige et suit ses articles -- Blog
Moderateur -- Modère les articles et catégories -- Blog
```

2. **Étape 2 — Vérifier le rendu dans VS Code :**
   Ouvrez l'aperçu Markdown et vérifiez que le bloc `Blog[Blog des Lauréats]` est bien séparé des 3 acteurs externes sans erreur de syntaxe.

## 5. Livrable attendu
- **Fichier créé :** `docs/analyse/uml-contexte-iteration-1.md`
- **Résultat de référence :** [uml-contexte-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-contexte-iteration-1.md)

## 6. Glossaire
- **Analyse :** sous-phase de la modélisation dédiée aux besoins, aux acteurs et aux actions attendues du système.
- **Diagramme de contexte :** schéma qui délimite le système en boîte noire face à ses acteurs externes.
- **Boîte noire :** représentation d'un système par ses échanges externes sans montrer son fonctionnement interne.
- **Acteur :** personne ou système externe qui interagit avec l'application.
