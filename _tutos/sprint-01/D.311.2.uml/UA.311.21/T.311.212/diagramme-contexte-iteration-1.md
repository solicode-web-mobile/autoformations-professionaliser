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
Vous démarrez la phase **Analyse** pour le **Blog des Lauréats**.

À partir des fiches personas du Sprint 0, vous allez tracer l'**Itération 1** du **diagramme de contexte** du Blog.

## 2. Fichiers de départ (à compléter)
- Consultez `docs/analyse/personas.md` et `scrum/product-backlog.md` issus du Sprint 0 pour identifier les acteurs externes du système.

## 3. Notions Essentielles

### 3.1 Le diagramme de contexte (boîte noire) et les acteurs
Le **diagramme de contexte** montre l'application au centre comme une **boîte noire** : on voit avec qui elle échange, sans montrer son code interne.
Tout autour, on place les **acteurs** externes (utilisateurs humains ou autres systèmes) qui dialoguent avec elle.

**Exemple simplifié (Bibliothèque) :**
Dans une bibliothèque en ligne, deux acteurs échangent avec le système : le *Lecteur* (qui consulte le catalogue) et le *Bibliothécaire* (qui ajoute les livres).

```mermaid
usecase-beta
actor Lecteur("Lecteur")
actor Biblio("Bibliothécaire")
Sys[Système Bibliothèque]

Lecteur -- Recherche et emprunte des livres -- Sys
Biblio -- Ajoute et gère les livres -- Sys
```

### 3.2 Itérations et syntaxe Mermaid (`usecase-beta`)
- Ce diagramme suit la règle **numéro d'itération = numéro de Sprint** : créé au Sprint 1, il porte le numéro **Itération 1**. S'il ne change pas au Sprint 2, on ne crée pas d'Itération 2 ; si un nouvel acteur externe arrive au Sprint 5, on créera directement l'**Itération 5**.
- En syntaxe Mermaid ([documentation `usecase-beta`](https://mermaid.js.org/syntax/usecase.html)) :
  - Le système s'écrit entre crochets : `Nom[Libellé du système]`.
  - Chaque acteur se déclare avec `actor Identifiant("Libellé")`.
  - Un échange s'écrit avec `Identifiant -- Message -- Nom`.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Identifier les acteurs du Blog des Lauréats :**
   D'après `docs/analyse/personas.md`, relevez les 3 acteurs du système : **Visiteur / Apprenant (*Youssef*)**, **Lauréat Auteur (*Sara*)** et **Modérateur / Admin (*Karim*)**.
2. **Étape 2 — Créer le livrable d'Analyse `docs/analyse/uml-contexte-iteration-1.md` :**
   Comme le diagramme de contexte appartient à l'**Analyse**, placez le fichier dans `docs/analyse/` avec le suffixe `-iteration-1.md`. Ajoutez un en-tête (**Phase : Analyse**, **Itération 1**) puis le diagramme du Blog (voir [uml-contexte-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-contexte-iteration-1.md)) :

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

3. **Étape 3 — Vérifier le rendu dans VS Code :**
   Ouvrez l'aperçu Markdown et vérifiez que le système `Blog[Blog des Lauréats]` est bien séparé des 3 acteurs externes sans erreur de syntaxe.

## 5. Livrable attendu
- **Fichier créé :** `docs/analyse/uml-contexte-iteration-1.md`
- **Résultat de référence :** [uml-contexte-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-contexte-iteration-1.md)

## 6. Glossaire
- **Analyse :** sous-phase de la modélisation dédiée aux besoins, aux acteurs et aux actions attendues du système.
- **Diagramme de contexte :** schéma qui délimite le système en boîte noire face à ses acteurs externes.
- **Boîte noire :** représentation d'un système par ses échanges externes sans montrer son fonctionnement interne.
- **Acteur :** personne ou système externe qui interagit avec l'application.
