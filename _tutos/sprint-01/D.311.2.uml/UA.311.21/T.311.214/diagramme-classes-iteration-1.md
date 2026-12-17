---
layout: tuto
title: "Modéliser le diagramme de classes statique du Blog (Itération 1)"
sous_titre: "Représenter l'entité métier Article dans docs/conception/uml-classes-iteration-1.md"
slug: "diagramme-classes-iteration-1"
slug_domaine: "uml"
slug_ua: "modelisation-uml-contexte-uc"
permalink: /tutos/diagramme-classes-iteration-1/
tuto_id: "T.311.214"
version: "normal"
ua: "UA.311.21"
type: "tuto-sequence"
etape: 1043
nav_order: 4
branche: "sprint1"
livrable_sprint: "docs/conception/uml-classes-iteration-1.md"
---

## 1. Contexte & Objectif
Les livrables d'**Analyse** (`docs/analyse/uml-*-iteration-1.md`) sont prêts. Vous passez maintenant à la **Conception** pour structurer les données du Blog.

Vous allez créer l'**Itération 1** du **diagramme de classes statique** dans `docs/conception/uml-classes-iteration-1.md`.

## 2. Fichiers de départ (à compléter)
- Appuyez-vous sur les fonctionnalités définies dans `docs/analyse/uml-cas-sprint-1-iteration-1.md` pour lister les données d'un article.

## 3. Notions Essentielles

### 3.1 Le diagramme de classes statique en phase Conception
En phase **Conception**, le **diagramme de classes statique** décrit les **entités métier** du projet et leurs attributs.
- Ici, le Blog a besoin d'une seule entité métier au Sprint 1 : **`Article`**.
- Comme vu dans `T.311.211`, ce diagramme reste **100 % statique** : n'y placez pas les classes techniques de service (`ArticleService`), car les échanges dynamiques entre composants relèvent du diagramme de séquence.
- Le fichier est rangé dans `docs/conception/` et nommé **`uml-classes-iteration-1.md`** *(quand l'entité `Category` arrivera plus tard, vous créerez `uml-classes-iteration-2.md` sans toucher `iteration-1`)*.

### 3.2 Syntaxe Mermaid (`classDiagram`)
En Markdown, on déclare une classe avec le bloc `classDiagram` et ses attributs `+type nom` :

```mermaid
classDiagram
    class Article {
        +int id
        +string title
    }
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Identifier les attributs de `Article` :**
   D'après le Sprint 1, un article contient : `id`, `title`, `slug`, `excerpt`, `content`, `author_name`, `reading_time`, `is_published` et `published_at`.
2. **Étape 2 — Créer `docs/conception/uml-classes-iteration-1.md` :**
   Ajoutez l'en-tête (**Phase : Conception**, **Itération 1**), puis tracez la classe `Article` et ses règles structurelles (voir [uml-classes-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/conception/uml-classes-iteration-1.md)) :

```mermaid
classDiagram
    class Article {
        +int id
        +string title
        +string slug
        +text excerpt
        +longText content
        +string author_name
        +int reading_time
        +boolean is_published
        +datetime published_at
    }
```

3. **Étape 3 — Vérifier le rendu dans VS Code :**
   Prévisualisez le schéma `classDiagram` pour vérifier qu'il s'affiche sans erreur et qu'il ne contient aucune classe de service.

## 5. Livrable attendu
- **Fichier créé :** `docs/conception/uml-classes-iteration-1.md`
- **Résultat de référence :** [uml-classes-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/conception/uml-classes-iteration-1.md)

## 6. Glossaire
- **Conception :** sous-phase de la modélisation qui définit la structure des données et des composants du système.
- **Diagramme de classes statique :** schéma UML décrivant les entités métier, leurs attributs et leurs relations structurelles.
- **Entité métier :** objet central du domaine (ex. `Article`) qui porte les données de l'application.
- **Attribut :** propriété d'une classe avec son type (ex. `+string title`).
