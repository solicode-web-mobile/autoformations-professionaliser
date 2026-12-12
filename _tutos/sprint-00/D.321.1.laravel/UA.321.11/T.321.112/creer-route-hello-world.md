---
layout: tuto
title: "Créer la route /hello et la vue Hello World"
sous_titre: "Comprendre le cycle Route → Contrôleur → Vue Blade et afficher l'état MySQL sur /hello"
slug: "creer-route-hello-world"
slug_domaine: "laravel"
slug_ua: "installation-hello-world-laravel"
permalink: /tutos/creer-route-hello-world/
tuto_id: "T.321.112"
version: "normal"
ua: "UA.321.11"
type: "tuto-sequence"
etape: 15
nav_order: 2
data_code_depart: ""
data_code_solution: ""
---

<script>
  window.pageData = {
    code_depart: {{ page.data_code_depart | jsonify }},
    code_solution: {{ page.data_code_solution | jsonify }}
  };
</script>

## 1. Contexte & Objectif
Maintenant que Laravel et MySQL sont installés dans `src/`, nous allons créer la première page du **Blog des Lauréats** sur l'adresse `/hello`. Elle affichera la version de PHP, la version de Laravel et l'état de la connexion à MySQL.

## 2. Notions Essentielles

### 2.1 Le cycle d'une requête dans Laravel (MVC)
Quand un utilisateur ouvre `/hello` dans son navigateur, Laravel suit 3 étapes simples :
1. **Route (`routes/web.php`) :** lit l'adresse `/hello` et appelle le bon contrôleur.
2. **Contrôleur (`HelloWorldController`) :** prépare les données (versions PHP/Laravel et test MySQL).
3. **Vue Blade (`hello.blade.php`) :** affiche les données dans une page HTML stylisée avec Tailwind CSS.

### 2.2 Envoyer des données du contrôleur vers la vue
Dans un contrôleur, on utilise `return view('hello', [...]);` pour envoyer des variables à la vue. Dans `hello.blade.php`, on affiche une variable avec `{% raw %}{{ $phpVersion }}{% endraw %}`.

## 3. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `HelloWorldController` :**
   La commande `php artisan make:controller` crée automatiquement la classe dans `src/app/Http/Controllers/`. Nous ajoutons ensuite la méthode `index()` pour vérifier la connexion MySQL et envoyer les informations à la vue :

```bash
php artisan make:controller HelloWorldController
```

   Remplacez le contenu de `src/app/Http/Controllers/HelloWorldController.php` par :

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Contracts\View\View;
use Illuminate\Support\Facades\DB;
use Throwable;

class HelloWorldController extends Controller
{
    public function index(): View
    {
        $mysqlConnected = false;

        try {
            DB::connection()->getPdo();
            $mysqlConnected = true;
        } catch (Throwable) {
            $mysqlConnected = false;
        }

        return view('hello', [
            'phpVersion' => PHP_VERSION,
            'laravelVersion' => app()->version(),
            'mysqlConnected' => $mysqlConnected,
            'databaseName' => config('database.connections.mysql.database'),
        ]);
    }
}
```

2. **Étape 2 — Déclarer la route `/hello` :**
   Le fichier `routes/web.php` relie chaque adresse Web à une méthode de contrôleur. En nommant la route `->name('hello')`, nous pourrons facilement y faire référence plus tard dans l'application :

```php
<?php

use App\Http\Controllers\HelloWorldController;
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('welcome');
});

Route::get('/hello', [HelloWorldController::class, 'index'])->name('hello');
```

3. **Étape 3 — Créer la vue `src/resources/views/hello.blade.php` :**
   Les vues Blade sont placées dans `src/resources/views/` et utilisent des accolades doubles pour afficher les variables PHP en sécurité. Créez `src/resources/views/hello.blade.php` pour présenter les 3 cartes (PHP, Laravel, MySQL) avec Tailwind CSS :

```html
{% raw %}
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blog des Lauréats — Hello World (Laravel 13)</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen antialiased">
    <main class="max-w-4xl mx-auto px-4 py-12">
        <div class="bg-white border border-slate-200 rounded-2xl shadow-sm p-8 space-y-6">
            <div class="border-b border-slate-100 pb-6">
                <span class="inline-flex items-center py-1 px-3 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
                    Session 0 • Socle Technique Validé
                </span>
                <h1 class="mt-3 text-3xl font-bold text-slate-900">
                    Blog des Lauréats — Hello World
                </h1>
                <p class="mt-1 text-sm text-slate-600">
                    Vérification de la pile PHP 8.5, Laravel 13, Tailwind CSS et MySQL 8.0.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <div class="p-4 rounded-xl border border-slate-200 bg-slate-50">
                    <p class="text-xs font-semibold uppercase tracking-wide text-slate-500">Runtime PHP</p>
                    <p class="mt-1 text-lg font-bold text-slate-900">PHP {{ $phpVersion }}</p>
                </div>

                <div class="p-4 rounded-xl border border-slate-200 bg-slate-50">
                    <p class="text-xs font-semibold uppercase tracking-wide text-slate-500">Framework</p>
                    <p class="mt-1 text-lg font-bold text-slate-900">Laravel {{ $laravelVersion }}</p>
                </div>

                <div class="p-4 rounded-xl border border-slate-200 bg-slate-50">
                    <p class="text-xs font-semibold uppercase tracking-wide text-slate-500">Base de données MySQL</p>
                    @if($mysqlConnected)
                        <p class="mt-1 text-lg font-bold text-emerald-700">Connecté</p>
                        <p class="mt-1 text-xs text-slate-600">Base : {{ $databaseName }}</p>
                    @else
                        <p class="mt-1 text-lg font-bold text-amber-700">Non connecté</p>
                        <p class="mt-1 text-xs text-slate-600">Base cible : {{ $databaseName }}</p>
                    @endif
                </div>
            </div>
        </div>
    </main>
</body>
</html>
{% endraw %}
```

4. **Étape 4 — Vérifier dans le navigateur :**
   La commande `php artisan serve` démarre un serveur de développement local sur le port 8000. Ouvrez `http://127.0.0.1:8000/hello` dans votre navigateur pour vérifier que les 3 cartes et le statut `Connecté` s'affichent bien :

```bash
php artisan serve
```

## 4. Livrable attendu
- **Code source sous `src/` :**
  - `src/app/Http/Controllers/HelloWorldController.php`
  - `src/routes/web.php`
  - `src/resources/views/hello.blade.php`
- **Résultat de référence du formateur :** [hello.blade.php (solution-imitation-n3)](https://github.com/labs-web/solution-imitation-n3/blob/main/sprint-00/src/resources/views/hello.blade.php)
- **Critères de validation :**
  - La page `/hello` s'affiche avec un statut HTTP 200.
  - Les versions PHP, Laravel et le statut `Connecté` de MySQL apparaissent à l'écran.
