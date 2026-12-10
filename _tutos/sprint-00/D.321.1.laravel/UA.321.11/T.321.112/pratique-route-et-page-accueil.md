---
layout: tuto
title: "Installer le socle Laravel, MySQL et la route /hello"
sous_titre: "Créer l'application dans src/, configurer MySQL et livrer la page Hello World"
slug: "pratique-route-et-page-accueil"
slug_domaine: "laravel"
slug_ua: "installation-hello-world-laravel"
permalink: /tutos/pratique-route-et-page-accueil/
tuto_id: "T.321.112"
version: "normal"
ua: "UA.321.11"
maturite: "projet"
type: "tuto-tache"
etape: 15
nav_order: 2
simplified: true
en_construction: false
branche: "sprint0"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** PHP, Composer et MySQL actifs sur votre poste Windows (PowerShell).
- **Prérequis de projet :** Dépôt du **Blog des Lauréats** initialisé sur la branche `sprint0` avec la maquette HTML validée dans `docs/conception/maquettes/index.html`.

## 2. Travail à Faire
Installez le socle **Laravel** dans le dossier `src/` du Blog des Lauréats, configurez les deux bases MySQL (`blog_laureats` et `blog_laureats_test`), exécutez les migrations par défaut et créez la route `/hello` avec `HelloWorldController` et la vue `hello.blade.php`.

## 3. Étapes de Réalisation
1. **Étape 1 — Créer le projet Laravel dans `src/` :**
   Ouvrez PowerShell à la racine du dépôt et lancez l'installation dans `src/` :

```bash
composer create-project laravel/laravel src
cd src
php -v
php artisan --version
```

2. **Étape 2 — Configurer les deux bases MySQL (`.env` et `.env.testing`) :**
   Créez les bases `blog_laureats` et `blog_laureats_test` dans MySQL, puis configurez `src/.env` (`DB_CONNECTION=mysql`, `DB_DATABASE=blog_laureats`) et créez `src/.env.testing` (`DB_DATABASE=blog_laureats_test`).

```bash
php artisan migrate
php artisan migrate --env=testing
```

3. **Étape 3 — Créer le contrôleur `HelloWorldController` :**
   Générez le contrôleur et implémentez la méthode `index()` qui vérifie la connexion MySQL (`DB::connection()->getPdo()`) et passe les versions PHP/Laravel à la vue :

```bash
php artisan make:controller HelloWorldController
```

4. **Étape 4 — Déclarer la route et la vue `hello.blade.php` :**
   Déclarez la route nommée dans `src/routes/web.php` et créez `src/resources/views/hello.blade.php` avec Tailwind CSS :

```php
use App\Http\Controllers\HelloWorldController;

Route::get('/hello', [HelloWorldController::class, 'index'])->name('hello');
```

5. **Étape 5 — Vérifier le rendu dans le navigateur :**
   Démarrez le serveur local et ouvrez `http://127.0.0.1:8000/hello` :

```bash
php artisan serve
```

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `src/app/Http/Controllers/HelloWorldController.php`
  - `src/routes/web.php`
  - `src/resources/views/hello.blade.php`
  - `src/.env.testing`
- **Critères de validation :**
  - [ ] La route `/hello` répond avec un statut HTTP 200.
  - [ ] La page affiche les versions PHP, Laravel et l'état de connexion MySQL.
  - [ ] Les migrations s'exécutent sans erreur sur `blog_laureats` et `blog_laureats_test`.
