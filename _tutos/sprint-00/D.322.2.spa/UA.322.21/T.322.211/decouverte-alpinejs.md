---
layout: tuto
title: "Découverte d'Alpine.js : État réactif et événements"
sous_titre: "Manipuler les directives x-data, @click et x-show pour animer une interface sans rechargement"
slug: "decouverte-alpinejs"
slug_domaine: "spa"
slug_ua: "initiation-alpine-hello-world"
permalink: /tutos/decouverte-alpinejs/
tuto_id: "T.322.211"
version: "normal"
ua: "UA.322.21"
maturite: "lab"
type: "tuto-atelier"
etape: 16
nav_order: 1
simplified: true
en_construction: false
branche: "sprint0"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Pour rendre une page Web interactive (ouvrir un panneau, incrémenter un compteur, basculer un filtre) sans recharger la page ni installer un framework lourd, **Alpine.js** permet d'écrire la réactivité directement dans le HTML.

Cet atelier vous permet de découvrir l'état réactif local (`x-data`), la gestion des événements (`@click`) et l'affichage conditionnel (`x-show`).

## 2. Ce que vous devez apprendre
- Déclarer un composant réactif avec `x-data`.
- Mettre à jour une variable d'état au clic avec `@click`.
- Afficher ou masquer un bloc HTML dynamiquement avec `x-show`.
- Lier des attributs HTML avec `x-bind` ou des champs de saisie avec `x-model`.

## 3. Travail à faire
Effectuez les recherches nécessaires et réalisez une fiche de synthèse ainsi qu'un diaporama **Marp** expliquant le fonctionnement d'Alpine.js avec un exemple simple (compteur ou panneau dépliable).

Ancrez vos illustrations et exemples sur le sujet de votre **Projet Technique individuel**.

## 4. Pistes de recherche active
- Comment charger Alpine.js dans un gabarit HTML ou Blade ?
- Quelle est la différence entre `x-show` et `x-if` ?
- Comment initialiser plusieurs variables (booléen et compteur) dans `x-data` ?
- Comment réagir à un clic utilisateur avec `@click` ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/spa/initiation-alpine-hello-world/decouverte-alpinejs/`) :**
  - Fiche de synthèse Markdown (`decouverte-alpinejs.md`).
  - Diaporama Marp (`presentation-decouverte-alpinejs.md`).
- **Critères de validation :**
  - [ ] Les directives `x-data`, `@click` et `x-show` sont expliquées avec des exemples valides.
  - [ ] La réactivité s'exécute côté client sans rechargement de page.
  - [ ] Les exemples sont ancrés sur votre Projet Technique individuel.
