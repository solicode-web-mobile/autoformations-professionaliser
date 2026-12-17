---
layout: tuto
title: "Faire évoluer le diagramme de classes statique : Category et Article (Itération 2)"
sous_titre: "Modéliser la relation 1 à 0..* entre Category et Article dans docs/conception/uml-classes-iteration-2.md"
slug: "uml-classes-iteration-2"
slug_domaine: "uml"
slug_ua: "modelisation-uml-iteration-2"
permalink: /tutos/uml-classes-iteration-2/
tuto_id: "T.311.222"
version: "normal"
ua: "UA.311.22"
type: "tuto-sequence"
etape: 2061
nav_order: 2
branche: "sprint2"
livrable_sprint: "docs/conception/uml-classes-iteration-2.md"
data_code_depart: ""
data_code_solution: ""
---

<script>
  window.pageData = {
    code_depart: {{ page.data_code_depart | jsonify }},
    code_solution: {{ page.data_code_solution | jsonify }}
  };
</script>

## 1. Contexte & Objectif
Les cas d'utilisation du Sprint 2 sont prêts. Vous passez maintenant à la sous-phase **Conception** pour faire évoluer le modèle de données du **Blog des Lauréats**.

Vous allez créer l'**Itération 2** du **diagramme de classes statique** en ajoutant l'entité `Category` et sa relation `1` à `0..*` vers `Article`, sans toucher au fichier de l'Itération 1.

## 2. Fichiers de départ
- `docs/conception/uml-classes-iteration-1.md` *(modèle statique initial de `Article`, à conserver intact)*.
- `docs/analyse/uml-cas-sprint-2-iteration-2.md` *(cas d'utilisation `UC2.1` et `UC2.2` du Sprint 2)*.

## 3. Notions Essentielles

### 3.1 Association `1` vers `0..*` entre deux classes statiques
Une **association** relie deux entités métier. Les **multiplicités** indiquent combien d'objets sont liés de chaque côté :
- **`1`** du côté `Category` : un article appartient à une seule catégorie.
- **`0..*`** du côté `Article` : une catégorie peut classer zéro article (au début) ou plusieurs articles.

**Exemple simplifié (Blog — 2 ou 3 attributs) :**

```mermaid
classDiagram
    class Categorie {
        +int id
        +string nom
    }

    class Article {
        +int id
        +int categorie_id
        +string titre
    }

    Categorie "1" --> "0..*" Article : classe
```

### 3.2 Clé étrangère conceptuelle et règle de blocage (`restrictOnDelete`)
Pour relier les deux entités, la classe enfant (`Article`) porte l'attribut de référence (`category_id`).
En base de données, la règle **`restrictOnDelete`** protège les données : on interdit de supprimer une catégorie tant qu'au moins un article y est encore rattaché.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `docs/conception/uml-classes-iteration-2.md` :** Laissez `uml-classes-iteration-1.md` intact et créez le nouveau fichier de Conception `docs/conception/uml-classes-iteration-2.md` en indiquant la phase (**Conception**), l'**Itération 2** et le lien relatif vers `./uml-classes-iteration-1.md` et `../architecture/adr-01-consultation-article.md`.
2. **Étape 2 — Tracer `Category` et `Article` (`classDiagram`) :** Déclarez la classe `Category` (`id`, `name`, `slug`, `color`, `description`), ajoutez `+int category_id` dans `Article` et reliez-les avec `Category "1" --> "0..*" Article : classe` :

```mermaid
classDiagram
    class Category {
        +int id
        +string name
        +string slug
        +string color
        +string description
    }

    class Article {
        +int id
        +int category_id
        +string title
        +string slug
        +text excerpt
        +longText content
        +string author_name
        +int reading_time
        +boolean is_published
        +datetime published_at
    }

    Category "1" --> "0..*" Article : classe
```

3. **Étape 3 — Documenter les règles d'intégrité :** Ajoutez la section `## Règles de Cardinalité & Intégrité (Itération 2)` précisant la relation `1` à `0..*`, l'attribut `category_id` et l'interdiction de suppression d'une catégorie liée (`restrictOnDelete`).
4. **Étape 4 — Vérifier immédiatement dans VS Code :** Ouvrez l'aperçu Markdown (`Ctrl+Shift+V`) et vérifiez que le diagramme `classDiagram` s'affiche sans erreur et reste 100 % statique (aucune classe `Service` ou `Controller`).

## 5. Livrable attendu
- **Fichier créé :** `docs/conception/uml-classes-iteration-2.md`.
- **Résultat de référence :** [uml-classes-iteration-2.md]({{ site.depot_imitation_url }}/blob/main/sprint-02/docs/conception/uml-classes-iteration-2.md).

## 6. Glossaire
- **Association UML :** Lien structurel entre deux entités métier dans un diagramme de classes statique.
- **Multiplicité (`1` / `0..*`) :** Nombre minimal et maximal d'objets pouvant être reliés à un autre objet.
- **`restrictOnDelete` :** Règle d'intégrité qui bloque la suppression d'un parent tant que des enfants y sont rattachés.
