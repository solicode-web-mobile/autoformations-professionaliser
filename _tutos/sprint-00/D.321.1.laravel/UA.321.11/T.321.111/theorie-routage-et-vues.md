---
layout: tuto
title: "Installation Laravel, MySQL et cycle MVC"
sous_titre: "Comprendre l'installation d'un projet Laravel, la configuration MySQL et le cycle d'une requête HTTP"
slug: "routage-fondamentaux"
slug_domaine: "laravel"
slug_ua: "installation-hello-world-laravel"
permalink: /tutos/routage-fondamentaux/
tuto_id: "T.321.111"
version: "normal"
ua: "UA.321.11"
maturite: "lab"
type: "tuto-atelier"
etape: 14
nav_order: 1
simplified: true
en_construction: false
branche: "sprint0"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Avant de développer les pages dynamiques d'une application Web, vous devez préparer un socle technique fiable. Sous **Laravel**, toute requête passe par un point d'entrée unique, traverse le routeur et un contrôleur, puis retourne une vue **Blade** stylisée avec **Tailwind CSS**.

Cet atelier vous guide pour installer un projet Laravel, connecter deux bases de données **MySQL** séparées (développement et tests) et vérifier le fonctionnement complet avec une première route `/hello`.

## 2. Ce que vous devez apprendre
- Identifier les dossiers principaux d'un projet Laravel (`app/`, `config/`, `database/`, `resources/`, `routes/`).
- Comprendre le cycle de vie d'une requête HTTP (`public/index.php` ➔ `routes/web.php` ➔ Contrôleur ➔ Vue Blade).
- Configurer la connexion MySQL dans `.env` (développement) et `.env.testing` (tests).
- Exécuter les migrations initiales avec `php artisan migrate`.
- Créer une route nommée reliée à un contrôleur simple retournant une vue Blade.

## 3. Travail à faire
Effectuez les recherches nécessaires et produisez une fiche de synthèse ainsi qu'un diaporama **Marp** expliquant le cycle HTTP sous Laravel, la configuration MySQL et le rôle des contrôleurs et vues Blade.

Ancrez vos exemples et illustrations sur le sujet de votre **Projet Technique individuel** (ex : page de diagnostic ou d'accueil technique).

## 4. Pistes de recherche active
- Quelle est la commande Composer pour créer un nouveau projet Laravel ?
- À quoi servent les variables `DB_CONNECTION`, `DB_DATABASE`, `DB_USERNAME` et `DB_PASSWORD` dans `.env` ?
- Pourquoi sépare-t-on la base de développement (`.env`) de la base de tests (`.env.testing`) ?
- Comment déclarer une route `GET` nommée vers un contrôleur dans `routes/web.php` ?
- Comment afficher une variable PHP en toute sécurité dans une vue `.blade.php` ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/laravel/installation-hello-world-laravel/routage-fondamentaux/`) :**
  - Fiche de synthèse Markdown (`routage-fondamentaux.md`).
  - Diaporama Marp (`presentation-routage-fondamentaux.md`).
  - Journal des commandes CLI (`routage-fondamentaux.command.md`) sans commandes Git.
- **Critères de validation :**
  - [ ] Le cycle complet Route ➔ Contrôleur ➔ Vue Blade est expliqué clairement.
  - [ ] La séparation `.env` / `.env.testing` sous MySQL est justifiée.
  - [ ] Les exemples sont ancrés sur votre Projet Technique individuel.
