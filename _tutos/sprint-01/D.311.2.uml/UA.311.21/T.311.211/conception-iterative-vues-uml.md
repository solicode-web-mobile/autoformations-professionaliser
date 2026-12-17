---
layout: tuto
title: "Comprendre la modélisation itérative (Analyse et Conception)"
sous_titre: "Distinguer Analyse et Conception, et gérer les itérations par numéro de Sprint"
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
- la différence entre **Analyse** et **Conception** dans la phase **Modélisation**,
- le rôle du langage **UML**,
- comment gérer les **itérations** avec la règle « **numéro d'itération = numéro de Sprint** ».

## 3. Notions Essentielles

### 3.1 Phase « Modélisation » (Analyse + Conception) et rôle de l'UML
**UML** (*Unified Modeling Language*) n'est **pas** une méthode de conception : c'est un **langage visuel** utilisé pour dessiner des schémas clairs.
La phase **Modélisation** regroupe deux activités complémentaires :
- **Analyse (comprendre le besoin) :** qui utilise l'application et quelles actions sont attendues ? *(Diagramme de contexte, Diagrammes de cas d'utilisation)*.
- **Conception (organiser la solution) :** comment structurer les données et les composants internes ? *(Diagramme de classes, Diagramme de séquence)*.

```mermaid
flowchart LR
    MOD["Phase Modélisation (langage UML)"] --> ANA["Analyse : Acteurs & Besoins"]
    MOD --> CON["Conception : Structure & Fonctionnement"]
```

### 3.2 Modélisation itérative : numéro d'itération = numéro de Sprint
Dans un projet agile, chaque sprint ajoute de nouvelles fonctionnalités. On fait donc évoluer les diagrammes de façon **itérative et incrémentale** selon trois règles simples :
1. **Numéro d'itération = Numéro de Sprint :** `Sprint 1` ➔ `Itération 1`, `Sprint 2` ➔ `Itération 2`, `Sprint 3` ➔ `Itération 3`…
2. **Création uniquement si le diagramme change :** si un diagramme ne change pas au Sprint 2, on ne crée pas de version pour l'Itération 2. S'il change ensuite au Sprint 3, on passe directement à l'**Itération 3** tout en gardant l'**Itération 1**.
3. **Aucun diagramme n'est marqué « Terminé » :** un diagramme peut toujours évoluer si un futur sprint apporte un nouveau besoin.

**Exemple simplifié (projet Bibliothèque) :**
- *Sprint 1 (Itération 1) :* on crée le diagramme des acteurs (*Lecteur*, *Bibliothécaire*).
- *Sprint 2 :* on ajoute seulement une recherche par catégorie pour le *Lecteur* ➔ aucun nouvel acteur, donc le diagramme des acteurs reste à l'**Itération 1** (rien à créer au Sprint 2).
- *Sprint 3 (Itération 3) :* un *Fournisseur* externe apparaît ➔ on crée directement l'**Itération 3** du diagramme des acteurs sans créer d'Itération 2.

```mermaid
flowchart LR
    S1["Sprint 1 : Itération 1 créée"] --> S2["Sprint 2 : Inchangé (pas d'Itération 2)"]
    S2 --> S3["Sprint 3 : Modifié -> Itération 3 créée"]
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Classer les questions du Sprint 1 :**
   Pour le **Blog des Lauréats**, vérifiez si chaque question relève de l'**Analyse** ou de la **Conception** :
   - Qui utilise le Blog ? ➔ **Analyse** (*Diagramme de contexte — Itération 1*).
   - Que fait le Visiteur au Sprint 1 ? ➔ **Analyse** (*Cas d'utilisation — Itération 1*).
   - Quelles données porte un article ? ➔ **Conception** (*Diagramme de classes — Itération 1*).
2. **Étape 2 — Appliquer la règle des itérations sur le Blog :**
   Vérifiez mentalement le cas suivant : si le diagramme de contexte ne change pas au Sprint 2, vous ne créez pas de version `Itération 2`. Si un nouvel acteur externe arrive plus tard au Sprint 5, vous créerez directement l'**Itération 5** en conservant l'**Itération 1**.

## 5. Livrable attendu
- **Validation des notions :** vous savez distinguer **Analyse** et **Conception**, expliquer le rôle d'**UML** et appliquer la règle **numéro d'itération = numéro de Sprint**.

## 6. Glossaire
- **Modélisation :** phase regroupant l'**Analyse** (besoins, acteurs) et la **Conception** (structure des données et composants).
- **UML :** langage graphique standard utilisé pour représenter l'analyse et la conception d'un logiciel.
- **Itération de diagramme :** version numérotée selon le Sprint (`Itération 1`, `Itération 2`…) créée uniquement lorsque le diagramme évolue.
