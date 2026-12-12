---
layout: default
title: "Solution — Découvrir le Product Backlog, l'estimation et MoSCoW"
nav_exclude: true
---

# Solution de référence : Product Backlog, Epics, Estimation et MoSCoW

## 1. Contexte & Objectif
Cette fiche explique comment regrouper les User Stories en **Epics**, estimer leur effort et les classer dans le **Product Backlog**, avec l'exemple **TodoList**.

## 2. Notions Essentielles

### 2.1 Epics (Grands blocs) et Product Backlog
- **Epic :** un grand bloc qui regroupe plusieurs User Stories liées au même thème (ex. *Gestion des tâches*, *Connexion utilisateur*).
- **Product Backlog :** la liste ordonnée de toutes les User Stories à réaliser pour le projet.

### 2.2 Estimation en Story Points (Fibonacci)
On mesure l'effort relatif d'une User Story (pas en heures) avec la suite : **1, 2, 3, 5, 8**.
- `1` ou `2` : tâche très simple.
- `3` ou `5` : tâche moyenne.
- `8` : tâche complexe (souvent à découper).

### 2.3 Priorisation MoSCoW
On classe les User Stories par priorité :
- **Must Have :** indispensable dès le début.
- **Should Have :** utile, à faire juste après.
- **Could Have :** confort (si on a le temps).
- **Won't Have :** exclu pour le moment.

## 3. Exemple sur TodoList
- **Epic 1 — Gestion des tâches :**
  - *US-01 (2 pts, Must Have) :* Voir la liste des tâches.
  - *US-02 (2 pts, Must Have) :* Ajouter une nouvelle tâche.
  - *US-03 (3 pts, Should Have) :* Filtrer les tâches terminées.
  - *US-04 (1 pt, Could Have) :* Choisir une couleur par tâche.

## 4. Glossaire
- **Epic :** grand thème regroupant plusieurs User Stories.
- **Product Backlog :** liste priorisée des besoins du produit.
- **Story Points :** unité d'effort relatif pour estimer une User Story.
- **MoSCoW :** méthode de classement des priorités (*Must, Should, Could, Won't*).
