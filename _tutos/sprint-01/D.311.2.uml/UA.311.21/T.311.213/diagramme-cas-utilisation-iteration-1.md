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
Dans `T.311.212`, vous avez créé l'**Itération 1** du diagramme de contexte (`docs/analyse/uml-contexte-iteration-1.md`).

Vous allez maintenant poursuivre la phase **Analyse** en créant l'**Itération 1** des **diagrammes de cas d'utilisation** pour les fonctionnalités du Sprint 1, organisés **par Acteur** et **par Sprint**.

## 2. Fichiers de départ (à compléter)
- Appuyez-vous sur `docs/analyse/uml-contexte-iteration-1.md` *(qui reste inchangé)* et sur le périmètre fonctionnel du Sprint 1 (`sprints/sprint-1.md`).

## 3. Notions Essentielles

### 3.1 Pourquoi deux vues : par Acteur et par Sprint ?
Un **cas d'utilisation** (*use case*) représente une action concrète qu'un acteur réalise avec le système.
Pour garder des diagrammes lisibles quand le projet grandit, on utilise deux fichiers complémentaires dans `docs/analyse/` :
1. **Un diagramme par Acteur (`uml-cas-visiteur-iteration-1.md`) :** rassemble toutes les actions d'un même acteur. Au Sprint 2, on gardera `iteration-1` intact et on créera `uml-cas-visiteur-iteration-2.md` pour ses nouvelles actions.
2. **Un diagramme par Sprint (`uml-cas-sprint-1-iteration-1.md`) :** montre uniquement les fonctionnalités à développer dans le Sprint en cours.

### 3.2 Relation `extend` et syntaxe Mermaid (`usecase-beta`)
- Dans `usecase-beta`, chaque cas d'utilisation s'écrit entre parenthèses : `UC1_1("UC1.1 : ...")` à l'intérieur d'un bloc `systemBoundary`.
- Un lien simple entre acteur et cas s'écrit `Visiteur -- UC1_1`.
- La relation **`extend`** (`UC1_2 ..> : extend UC1_1`) montre qu'un cas complète un autre cas (on ouvre un article complet depuis la liste des articles).

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `docs/analyse/uml-cas-visiteur-iteration-1.md` :**
   Tracez le diagramme des cas de l'acteur `Visiteur` pour le périmètre du Sprint 1 (voir [uml-cas-visiteur-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-cas-visiteur-iteration-1.md)) :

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

2. **Étape 2 — Créer `docs/analyse/uml-cas-sprint-1-iteration-1.md` :**
   Créez le fichier dédié au périmètre actif du Sprint 1 avec le même bloc dans un `systemBoundary "Périmètre : Sprint 1"` (voir [uml-cas-sprint-1-iteration-1.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-cas-sprint-1-iteration-1.md)).
3. **Étape 3 — Vérifier le rendu dans VS Code :**
   Prévisualisez les deux fichiers et vérifiez qu'ils portent bien `-iteration-1.md` dans `docs/analyse/`.

## 5. Livrable attendu
- **Fichiers créés :**
  - `docs/analyse/uml-cas-visiteur-iteration-1.md` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-cas-visiteur-iteration-1.md))
  - `docs/analyse/uml-cas-sprint-1-iteration-1.md` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/analyse/uml-cas-sprint-1-iteration-1.md))

## 6. Glossaire
- **Cas d'utilisation :** action précise réalisée par un acteur pour obtenir un résultat du système.
- **Diagramme par Acteur :** vue regroupant tous les cas d'utilisation d'un même acteur à une itération donnée.
- **Diagramme par Sprint :** vue regroupant uniquement les cas d'utilisation à développer pendant un sprint précis.
- **Relation `extend` :** lien qui indique qu'un cas d'utilisation étend ou complète un autre cas de base.
