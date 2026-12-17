---
layout: tuto
title: "Comprendre la modélisation itérative (Analyse, Conception et vue statique)"
sous_titre: "Distinguer Analyse et Conception, numéroter les itérations par diagramme et séparer vue statique et vue dynamique"
slug: "conception-iterative-vues-uml"
slug_domaine: "uml"
slug_ua: "modelisation-uml-contexte-uc"
permalink: /tutos/conception-iterative-vues-uml/
tuto_id: "T.311.211"
version: "normal"
ua: "UA.311.21"
type: "tuto-sequence"
etape: 1040
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Objectif
Avant de dessiner les schémas du **Blog des Lauréats**, vous devez comprendre comment organiser votre travail de **modélisation** au fil des sprints.

Ce tutoriel vous explique :
- le rôle de la phase **Modélisation** (*Analyse* puis *Conception*) et du langage **UML**,
- comment gérer les **itérations** de chaque diagramme sans tout réécrire,
- la différence entre un **diagramme de classes statique** et un **diagramme de séquence dynamique**.

## 3. Notions Essentielles

### 3.1 Phase « Modélisation » (Analyse + Conception) et rôle de l'UML
**UML** (*Unified Modeling Language*) n'est **pas** une méthode de conception : c'est un **langage visuel** utilisé pour dessiner des schémas clairs.
La phase **Modélisation** regroupe deux activités :
- **Analyse (ce que fait l'application et pour qui) :**
  - *Diagramme de contexte* : montre les acteurs autour du système.
  - *Diagrammes de cas d'utilisation* : listent les actions des acteurs.
- **Conception (comment l'application est structurée) :**
  - *Diagramme de classes statique* : décrit les entités métier et leurs données.
  - *Diagramme de séquence dynamique* : décrit les échanges de messages entre composants (quand un flux est complexe).

### 3.2 Modélisation itérative : des itérations propres à chaque diagramme
Dans un projet agile, on avance de façon **itérative et incrémentale**. Attention à trois règles importantes :
1. **Numéro d'itération = Numéro de Sprint :** `Sprint 1` ➔ `Itération 1`, `Sprint 2` ➔ `Itération 2`, `Sprint 3` ➔ `Itération 3`…
2. **Création uniquement si modification dans le Sprint :** si un diagramme ne change pas dans le Sprint 2, on ne crée pas de fichier `iteration-2`. S'il change ensuite au Sprint 3, on crée directement le fichier **`...-iteration-3.md`** sans créer `iteration-2`, et sans supprimer `iteration-1`.
3. **Aucun diagramme n'est marqué « Terminé » :** un diagramme peut toujours évoluer si un futur sprint l'exige. Mais s'il ne change pas dans un sprint, on ne crée aucun fichier ni tutoriel pour lui.

### 3.3 Vue statique (Classes) vs Vue dynamique (Séquence)
- **Diagramme de classes statique :** représente uniquement les **entités métier** du domaine (ex. `Article`) et leurs attributs. On **ne dessine pas** de « diagramme de classes dynamique ».
- **Diagramme de séquence dynamique :** sert à montrer dans le temps comment les composants s'échangent des messages (Contrôleur ➔ Service ➔ Modèle ➔ Vue).

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Classer les diagrammes du Sprint 1 :**
   Pour chaque besoin du Sprint 1, vérifiez s'il appartient à l'**Analyse** ou à la **Conception** :
   - Qui utilise le Blog ? ➔ **Analyse** (*Diagramme de contexte — Itération 1*).
   - Que fait le Visiteur au Sprint 1 ? ➔ **Analyse** (*Cas d'utilisation — Itération 1*).
   - Quelles données porte un `Article` ? ➔ **Conception statique** (*Diagramme de classes — Itération 1*).
2. **Étape 2 — Anticiper une évolution sans créer d'itération inutile :**
   Imaginez que le *Diagramme de contexte* ne change pas au Sprint 2, mais qu'un nouvel acteur externe arrive au Sprint 3 :
   - Au Sprint 2, vous gardez `uml-contexte-iteration-1.md` tel quel (**pas** de fichier `iteration-2`).
   - Au Sprint 3, vous créez directement **`uml-contexte-iteration-3.md`** (numéro d'itération = Sprint 3) tout en conservant `uml-contexte-iteration-1.md`.
   - Pour le *Diagramme de classes* qui évolue au Sprint 2, vous créez `uml-classes-iteration-2.md` tout en gardant `uml-classes-iteration-1.md`.

## 5. Livrable attendu
- **Validation des notions :** vous savez distinguer **Analyse** et **Conception**, gérer les numéros d'**itération** par diagramme et séparer la vue **statique** de la vue **dynamique**.

## 6. Glossaire
- **Modélisation :** phase regroupant l'**Analyse** (besoins, acteurs) et la **Conception** (structure des données et échanges).
- **UML :** langage graphique standard utilisé pour représenter l'analyse et la conception d'un logiciel.
- **Itération de diagramme :** version numérotée d'un schéma (`iteration-1`, `iteration-2`…) créée uniquement lorsque ce schéma évolue.
- **Diagramme de classes statique :** schéma qui décrit les entités métier et leurs relations structurelles sans logique dynamique.
- **Diagramme de séquence dynamique :** schéma qui montre l'ordre des messages échangés entre les composants d'une application.
