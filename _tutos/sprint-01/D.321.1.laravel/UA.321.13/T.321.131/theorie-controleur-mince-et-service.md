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
type: "tuto-atelier"
etape: 1080
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Enjeux
Une fois les données stockées en base, l'application doit les lire via un **Service métier**, les transmettre à un **Contrôleur mince** par injection de dépendances (IoC), puis les afficher dans des vues **Blade** partageant un gabarit maître (`layouts/app.blade.php`) et une page d'erreur `404`.

Cet atelier vous prépare à assembler ces couches proprement sous Laravel.

## 2. Ce que vous devez apprendre
- Isoler les requêtes Eloquent dans une classe **Service** (`app/Services/`).
- Injecter le Service dans le constructeur d'un contrôleur mince.
- Organiser les vues avec un layout maître Blade (`@extends`, `@yield`, `@section`, `@forelse`).
- Déclencher et personnaliser une erreur HTTP `404` (`abort(404)` ou `firstOrFail()`, vue `resources/views/errors/404.blade.php`).

## 3. Travail à faire
Ancrez vos exemples sur votre **Projet Technique individuel** (la solution de référence du formateur dans `solution-ua-lab/` illustre le cas modèle **TodoList**, sans format Slide).

1. **Étape 1 — Isoler la logique dans un Service :** Expliquez comment une classe Service regroupe les requêtes Eloquent.
2. **Étape 2 — Injecter le Service dans un contrôleur :** Montrez comment le constructeur du contrôleur reçoit le Service sans requête Eloquent directe.
3. **Étape 3 — Structurer Blade et l'erreur 404 :** Illustrez le layout maître (`@extends` / `@section`), la boucle `@forelse` et la vue `resources/views/errors/404.blade.php`.

## 4. Pistes de recherche active
- Comment déclarer un constructeur avec injection de dépendance en PHP moderne dans un contrôleur Laravel ?
- Quelle est la différence entre `@foreach` et `@forelse` dans Blade pour gérer une liste vide ?
- Comment Laravel détecte-t-il automatiquement la vue `resources/views/errors/404.blade.php` ?
- Comment retourner une erreur 404 si un article est à l'état brouillon (`is_published === false`) ?

## 5. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/laravel/services-controleurs-vues-blade/theorie-controleur-mince-et-service/decouvrir-theorie-controleur-mince-et-service.md`
- **Critères de validation :**
  - L'injection du Service dans le contrôleur mince est démontrée.
  - L'héritage de layout Blade (`@extends` / `@section`) et la vue `errors/404.blade.php` sont expliqués.
  - Les exemples sont ancrés sur votre Projet Technique individuel.

## 6. Glossaire
- **Service métier :** Classe PHP qui contient la logique d'accès et de traitement des données.
- **Layout maître :** Gabarit Blade parent partagé par plusieurs pages du site.
