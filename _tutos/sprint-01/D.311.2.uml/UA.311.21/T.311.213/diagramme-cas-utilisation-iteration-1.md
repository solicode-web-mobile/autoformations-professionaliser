---
layout: tuto
title: "Organiser les cas d'utilisation par Acteur et par Sprint (Itération 1 — Sprint 1)"
sous_titre: "Créer les diagrammes Visiteur et Sprint 1 dans docs/analyse/uml-cas-*-iteration-1.md"
slug: "diagramme-cas-utilisation-iteration-1"
slug_domaine: "uml"
slug_ua: "modelisation-uml-contexte-uc"
permalink: /tutos/diagramme-cas-utilisation-iteration-1/
tuto_id: "T.311.213"
version: "normal"
ua: "UA.311.21"
type: "tuto-sequence"
etape: 1042
nav_order: 3
branche: "sprint1"
livrable_sprint: "docs/analyse/uml-cas-visiteur-iteration-1.md"
---

## 1. Contexte & Objectif
Vous avez délimité les acteurs externes du **Blog des Lauréats** dans l'Itération 1 du diagramme de contexte (`T.311.212`).

Vous allez maintenant poursuivre la phase **Analyse** en modélisant les **cas d'utilisation** du Sprint 1 selon deux vues : **par Acteur** et **par Sprint**.

## 2. Fichiers de départ (à compléter)
- Appuyez-vous sur `docs/analyse/uml-contexte-iteration-1.md` *(qui reste inchangé)* et sur le périmètre fonctionnel du Sprint 1 (`sprints/sprint-1.md`).

## 3. Notions Essentielles

### 3.1 Cas d'utilisation : vue par Acteur et vue par Sprint
Un **cas d'utilisation** (*use case*) décrit une action précise qu'un acteur réalise avec le système pour obtenir un résultat.
Pour garder des schémas clairs au fil des sprints, on sépare deux vues :
1. **Diagramme par Acteur :** regroupe les actions d'un seul acteur. À chaque sprint où cet acteur gagne de nouvelles actions, on crée une nouvelle itération sans effacer la précédente.
2. **Diagramme par Sprint :** regroupe uniquement les fonctionnalités à développer pendant le sprint en cours.

### 3.2 Relation `extend` sur un exemple simplifié
Quand un cas optionnel complète un cas principal, on utilise la relation **`extend`**.

**Exemple simplifié (Bibliothèque) :**
Le *Lecteur* peut *Rechercher un livre*, et depuis un résultat il peut *Consulter la fiche du livre* (`extend`).

```mermaid
usecase-beta
actor Lecteur("Lecteur")

systemBoundary "Cas d'utilisation : Lecteur (Exemple)"
    UC_A("Rechercher un livre")
    UC_B("Consulter la fiche du livre")
end

Lecteur -- UC_A
Lecteur -- UC_B
UC_B ..> : extend UC_A
```

En syntaxe Mermaid `usecase-beta`, les cas s'écrivent entre parenthèses `(...)` dans un bloc `systemBoundary`, reliés à l'acteur par `--`.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer la vue par Acteur `docs/analyse/uml-cas-visiteur-iteration-1.md` :**
   Placez ce livrable d'Analyse dans `docs/analyse/` avec le suffixe `-iteration-1.md`, puis modélisez les deux actions du `Visiteur` au Sprint 1 (voir [uml-cas-visiteur-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-cas-visiteur-iteration-1.md)) :

```mermaid
usecase-beta
actor Visiteur("Visiteur / Apprenant (Youssef)")

systemBoundary "Cas d'utilisation : Visiteur (Itération 1)"
    UC1_1("UC1.1 : Consulter la liste des articles publiés")
    UC1_2("UC1.2 : Lire un article publié complet")
end

Visiteur -- UC1_1
Visiteur -- UC1_2
UC1_2 ..> : extend UC1_1
```

2. **Étape 2 — Créer la vue du Sprint `docs/analyse/uml-cas-sprint-1-iteration-1.md` :**
   Créez le fichier dédié au périmètre fonctionnel à développer au Sprint 1 avec un `systemBoundary "Périmètre : Sprint 1"` (voir [uml-cas-sprint-1-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-cas-sprint-1-iteration-1.md)).
3. **Étape 3 — Vérifier le rendu dans VS Code :**
   Prévisualisez les deux schémas et vérifiez la présence de `-iteration-1.md` dans leurs noms.

## 5. Livrable attendu
- **Fichiers créés :**
  - `docs/analyse/uml-cas-visiteur-iteration-1.md` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-cas-visiteur-iteration-1.md))
  - `docs/analyse/uml-cas-sprint-1-iteration-1.md` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-cas-sprint-1-iteration-1.md))

## 6. Glossaire
- **Cas d'utilisation :** action précise réalisée par un acteur pour obtenir un résultat du système.
- **Diagramme par Acteur :** vue regroupant les cas d'utilisation d'un même acteur à une itération donnée.
- **Diagramme par Sprint :** vue regroupant uniquement les cas d'utilisation à développer pendant un sprint précis.
- **Relation `extend` :** lien qui indique qu'un cas d'utilisation étend ou complète un autre cas de base.
