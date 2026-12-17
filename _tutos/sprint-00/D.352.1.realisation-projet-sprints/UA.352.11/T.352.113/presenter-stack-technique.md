---
layout: tuto
title: "Découvrir et présenter le rôle de chaque outil de la stack technique"
sous_titre: "Comprendre le rôle simple de chaque outil du projet : PHP, Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js, PHPUnit et Git"
slug: "presenter-stack-technique"
slug_domaine: "realisation-projet-sprints"
slug_ua: "UA.352.11"
permalink: "/tutos/presenter-stack-technique/"
tuto_id: "T.352.113"
version: "normal"
ua: "UA.352.11"
type: "tuto-tache"
etape: 3
nav_order: 3
branche: "sprint0"
livrable_sprint: "docs/cadrage/stack-technique.md"
---

## 1. Travail à Faire
Découvrez les outils techniques que vous allez apprendre pendant la formation et rédigez une fiche simple dans `docs/cadrage/stack-technique.md` qui explique le rôle de chaque outil du projet.

## 2. Prérequis
- **Base requise :** Connaître les bases du Web (HTML, CSS et notion de serveur).
- **Prérequis de projet :** Note de cadrage rédigée dans `docs/cadrage/note-cadrage.md` (`T.351.212`).

## Rôle de chaque outil de la stack
Voici ce que fait chaque composant que vous allez utiliser dans le projet :

- **PHP & Laravel :** Le moteur côté serveur. Il reçoit les requêtes des utilisateurs, applique les règles du site et renvoie les pages HTML ou les données JSON.
- **MySQL :** La base de données. Elle sauvegarde de façon organisée les articles, les catégories, les tags et les comptes utilisateurs.
- **Tailwind CSS & Preline UI :** Le design du site. Ils permettent de mettre en page les écrans rapidement et de les adapter aux écrans d'ordinateur et de téléphone.
- **Alpine.js :** Les petites interactions dans la page (ouvrir un menu, filtrer une liste, rechercher) sans recharger toute la page.
- **Sécurité native Laravel & Sanctum :** La gestion de la connexion, des permissions (Policies, Gates, rôles utilisateurs) et de la sécurité de l'API JSON.
- **PHPUnit :** Les tests automatiques pour vérifier que chaque fonctionnalité marche sans erreur.
- **Git :** L'outil pour sauvegarder l'historique du code et travailler proprement par étapes.

## 3. Étapes de Réalisation

1. **Étape 1 — Identifier chaque partie de la stack :** Reprenez la liste ci-dessus et vérifiez que vous comprenez le rôle de chaque outil (côté serveur, base de données, interface visuelle, interactions, sécurité, tests et sauvegarde).
2. **Étape 2 — Rédiger `docs/cadrage/stack-technique.md` :** Créez le document unique `docs/cadrage/stack-technique.md` et présentez chaque outil avec une phrase simple expliquant son rôle dans le *Blog des Lauréats*.

## 4. Livrables & Critères de Validation
- **Livrable attendu :** Un seul fichier `docs/cadrage/stack-technique.md`.
- **Critères de validation :**
  - Le fichier présente tous les outils de la stack actuelle (Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js, sécurité native Laravel / Sanctum, PHPUnit et Git).
  - Le rôle de chaque outil est expliqué de manière simple et claire.
