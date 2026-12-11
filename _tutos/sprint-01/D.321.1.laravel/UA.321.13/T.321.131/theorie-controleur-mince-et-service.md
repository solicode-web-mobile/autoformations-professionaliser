---
layout: tuto
title: "Services, Contrôleurs minces, Blade & Erreur 404"
sous_titre: "Structurer les couches applicatives, l'héritage de gabarits Blade et la gestion 404"
slug: "theorie-controleur-mince-et-service"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/theorie-controleur-mince-et-service/
tuto_id: "T.321.131"
version: "normal"
ua: "UA.321.13"
maturite: "lab"
type: "tuto-atelier"
etape: 1009
nav_order: 1
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Une fois les données stockées en base, l'application doit les lire via un **Service métier**, les transmettre à un **Contrôleur mince** grâce à l'injection de dépendances (IoC), puis les afficher dans des vues **Blade** partageant un gabarit maître (`layouts/app.blade.php`) et une page d'erreur `404` personnalisée.

Cet atelier vous prépare à assembler ces couches proprement sous Laravel.

## 2. Ce que vous devez apprendre
- Isoler les requêtes Eloquent dans une classe **Service** (`app/Services/`).
- Injecter le Service dans le constructeur d'un contrôleur mince.
- Organiser les vues avec un layout maître Blade (`@extends`, `@yield`, `@section`, `@forelse`).
- Déclencher et personnaliser une erreur HTTP `404` (`abort(404)` ou `firstOrFail()`, vue `resources/views/errors/404.blade.php`).

## 3. Travail à faire
Effectuez les recherches nécessaires et rédigez une fiche de synthèse ainsi qu'un diaporama **Marp** illustrant l'injection d'un Service dans un contrôleur mince, l'héritage Blade et la personnalisation de l'erreur 404.

Ancrez vos exemples sur le sujet de votre **Projet Technique individuel**.

## 4. Pistes de recherche active
- Comment déclarer un constructeur avec injection de dépendance en PHP moderne dans un contrôleur Laravel ?
- Quelle est la différence entre `@foreach` et `@forelse` dans Blade pour gérer une liste vide ?
- Comment Laravel détecte-t-il automatiquement la vue `resources/views/errors/404.blade.php` ?
- Comment retourner une erreur 404 si un article est à l'état brouillon (`is_published === false`) ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/laravel/services-controleurs-vues-blade/theorie-controleur-mince-et-service/`) :**
  - Fiche de synthèse Markdown (`theorie-controleur-mince-et-service.md`).
  - Diaporama Marp (`presentation-theorie-controleur-mince-et-service.md`).
- **Critères de validation :**
  - [ ] L'injection du Service dans le contrôleur mince est démontrée.
  - [ ] L'héritage de layout Blade (`@extends` / `@section`) et la vue `errors/404.blade.php` sont expliqués.
  - [ ] Les exemples sont ancrés sur votre Projet Technique individuel.
