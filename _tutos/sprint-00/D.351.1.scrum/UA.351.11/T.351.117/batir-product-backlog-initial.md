---
layout: tuto
title: "Bâtir le Product Backlog initial du Blog"
sous_titre: "Structurer et ordonner les User Stories INVEST selon la méthode MoSCoW"
slug: "batir-product-backlog-initial"
slug_domaine: "scrum"
slug_ua: "UA.351.11"
permalink: "/tutos/batir-product-backlog-initial/"
tuto_id: "T.351.117"
version: "normal"
ua: "UA.351.11"
type: "tuto-tache"
etape: 9
nav_order: 7
branche: "sprint0"
livrable_sprint: "scrum/product-backlog.md"
---

## 1. Travail à Faire
Construisez le **Product Backlog initial** du *Blog des Lauréats* dans `scrum/product-backlog.md` avec votre **formateur (Product Owner)** :
- Regrouper les besoins en grands blocs (*Epics*) : Lecture & Recherche, Auteurs & Profils, Rédaction & Modération, Administration & API.
- Rédiger les **User Stories** au format *« En tant que… je veux… afin de… »* selon les critères **INVEST**.
- Estimer chaque User Story en **Story Points** (suite de Fibonacci : `1, 2, 3, 5, 8`).
- Classer et ordonner le backlog selon la méthode **MoSCoW** (*Must Have*, *Should Have*, *Could Have*, *Won't Have*).

## 2. Prérequis
- **Base requise :** Rédaction de User Stories INVEST, estimation en Story Points et méthode MoSCoW (`T.351.112`, `T.351.113`).
- **Prérequis de projet :** Note de cadrage (`docs/cadrage/note-cadrage.md`), Vision Produit (`docs/produit/vision-produit.md`) et Personas (`docs/analyse/personas.md`) validés sur la branche `sprint0`.

## 3. Étapes de Réalisation

1. **Étape 1 — Définir les règles et les Epics dans `scrum/product-backlog.md` :** Rappelez le format User Story, les critères INVEST, la méthode MoSCoW et listez les 4 Epics du blog.
2. **Étape 2 — Rédiger les User Stories prioritaires (*Must Have*) :** Couvrez les fonctionnalités essentielles avec le formateur (Product Owner) :
   - `US-01` : Lire un article complet.
   - `US-02` : Voir les derniers articles sur l'accueil.
   - `US-03` : Filtrer par catégorie et gérer les catégories.
   - `US-04` : Se connecter et modifier son profil lauréat.
   - `US-05` : Rédiger et modifier un article avec des tags.
   - `US-06` : Gérer le cycle de validation d'un article (`brouillon -> en attente -> publié -> archivé`).
   - `US-07` : Rechercher et filtrer sans recharger la page.
   - `US-08` : Modérer les articles et gérer les rôles avec les permissions natives Laravel (Policies, Gates, rôles).
3. **Étape 3 — Compléter (*Should Have* / *Could Have*) et estimer :** Ajoutez les fonctionnalités secondaires (`US-09` à `US-12` : annuaire des lauréats, temps de lecture, API JSON Sanctum, partage) et attribuez les Story Points.
4. **Étape 4 — Valider l'ordre avec le formateur :** Confirmez la priorité des User Stories *Must Have* pour les prochains sprints.

## 4. Livrables & Critères de Validation
- **Livrable attendu :** `scrum/product-backlog.md`.
- **Critères de validation :**
  - Les User Stories respectent le format *« En tant que… je veux… afin de… »* et les critères INVEST.
  - Chaque User Story est estimée en Story Points (Fibonacci) et classée selon MoSCoW.
  - Le Product Backlog est validé avec le formateur (Product Owner).
