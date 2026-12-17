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
L'Analyse fonctionnelle du Sprint 1 est terminée. Vous passez maintenant à la sous-phase **Conception** pour structurer les données du **Blog des Lauréats**.

Vous allez apprendre la différence entre **vue statique** et **vue dynamique**, puis créer l'**Itération 1** du **diagramme de classes statique**.

## 2. Fichiers de départ (à compléter)
- Appuyez-vous sur les fonctionnalités décrites dans `docs/analyse/uml-cas-sprint-1-iteration-1.md` pour identifier les données métier à modéliser.

## 3. Notions Essentielles

### 3.1 Vue statique (Diagramme de classes) vs Vue dynamique (Diagramme de séquence)
En Conception UML, on sépare deux vues différentes :
- **Vue statique — Diagramme de classes :** montre les **entités métier** du domaine et leurs attributs, indépendamment du temps. On **ne dessine pas** de « diagramme de classes dynamique » ni de classes techniques de service dedans.
- **Vue dynamique — Diagramme de séquence :** montre dans le temps l'ordre des messages échangés entre les composants de l'application *(ex. Contrôleur ➔ Service ➔ Modèle ➔ Vue)*.

```mermaid
flowchart LR
    C["Conception UML"] --> S["Vue Statique : Diagramme de classes (entités et données)"]
    C --> D["Vue Dynamique : Diagramme de séquence (échanges de messages)"]
```

### 3.2 Syntaxe d'une classe sur un exemple simplifié (`classDiagram`)
Un **diagramme de classes** déclare chaque entité métier avec son nom et la liste de ses attributs (`+type nom`).

**Exemple simplifié (Bibliothèque) :**

```mermaid
classDiagram
    class Livre {
        +int id
        +string titre
        +string auteur
        +boolean disponible
    }
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Identifier les attributs de `Article` pour le Sprint 1 :**
   À partir des cas `UC1.1` et `UC1.2`, relevez les données d'un article : `id`, `title`, `slug`, `excerpt`, `content`, `author_name`, `reading_time`, `is_published` et `published_at`.
2. **Étape 2 — Créer le livrable de Conception `docs/conception/uml-classes-iteration-1.md` :**
   Comme ce diagramme relève de la **Conception**, créez le fichier dans `docs/conception/` avec le suffixe `-iteration-1.md` *(numéro d'itération = Sprint 1 ; au Sprint 2 vous créerez `uml-classes-iteration-2.md` sans toucher `iteration-1`)*. Tracez uniquement la classe statique `Article` (voir [uml-classes-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/conception/uml-classes-iteration-1.md)) :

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
   Prévisualisez `uml-classes-iteration-1.md` pour vérifier qu'il s'affiche sans erreur et qu'il reste 100 % statique (aucune classe de service).

## 5. Livrable attendu
- **Fichier créé :** `docs/conception/uml-classes-iteration-1.md`
- **Résultat de référence :** [uml-classes-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/conception/uml-classes-iteration-1.md)

## 6. Glossaire
- **Conception :** sous-phase de la modélisation qui définit la structure des données et des composants du système.
- **Diagramme de classes statique :** schéma UML décrivant les entités métier, leurs attributs et leurs relations structurelles.
- **Diagramme de séquence dynamique :** schéma UML montrant dans le temps les messages échangés entre les composants.
- **Entité métier :** objet central du domaine qui porte les données de l'application.
- **Attribut :** propriété d'une classe avec son type (ex. `+string titre`).
