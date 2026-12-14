---
layout: tuto
title: "Créer HomeController, ArticleController et les routes"
sous_titre: "Utiliser l'injection de dépendances et déclarer les routes nommées du blog"
slug: "controleurs-minces-et-routes"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/controleurs-minces-et-routes/
tuto_id: "T.321.132"
version: "normal"
ua: "UA.321.13"
type: "tuto-sequence"
etape: 1081
nav_order: 2
branche: "sprint1"
---

## 1. Contexte & Objectif
Votre `ArticleService` fonctionne. Vous allez maintenant créer les deux contrôleurs minces (`HomeController` et `ArticleController`) et configurer les routes dans `routes/web.php`.

## 3. Notions Essentielles

### 2.1 L'injection de dépendances expliquée simplement
Normalement, pour utiliser une classe, on écrit `$service = new ArticleService();`.
Avec l'**injection de dépendances**, vous écrivez simplement `ArticleService $articleService` dans les paramètres de `__construct(...)`. Laravel crée automatiquement l'objet et le « donne » au contrôleur quand une page est demandée.

### 2.2 Routes nommées et contrainte numérique
- **`->name('articles.show')` :** donne un nom à l'URL pour ne pas écrire `/articles/...` en dur dans les vues.
- **`->whereNumber('id')` :** accepte uniquement des chiffres pour `{id}` (ex. `/articles/1` est valide, `/articles/abc` est refusé).

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `HomeController` :**

```powershell
php artisan make:controller HomeController
```

   Remplacez `src/app/Http/Controllers/HomeController.php` par :

```php
<?php

namespace App\Http\Controllers;

use App\Services\ArticleService;
use Illuminate\Contracts\View\View;

class HomeController extends Controller
{
    public function __construct(
        private readonly ArticleService $articleService
    ) {
    }

    public function index(): View
    {
        $articles = $this->articleService->listPublishedArticles(9);

        return view('home', compact('articles'));
    }
}
```

2. **Étape 2 — Créer `ArticleController` :**

```powershell
php artisan make:controller ArticleController
```

   Remplacez `src/app/Http/Controllers/ArticleController.php` par :

```php
<?php

namespace App\Http\Controllers;

use App\Services\ArticleService;
use Illuminate\Contracts\View\View;

class ArticleController extends Controller
{
    public function __construct(
        private readonly ArticleService $articleService
    ) {
    }

    public function show(int $id): View
    {
        $article = $this->articleService->getPublishedArticleOrFail($id);

        return view('articles.show', compact('article'));
    }
}
```

3. **Étape 3 — Mettre à jour `src/routes/web.php` :**

```php
<?php

use App\Http\Controllers\ArticleController;
use App\Http\Controllers\HelloWorldController;
use App\Http\Controllers\HomeController;
use Illuminate\Support\Facades\Route;

Route::get('/', [HomeController::class, 'index'])->name('home');
Route::get('/articles/{id}', [ArticleController::class, 'show'])
    ->whereNumber('id')
    ->name('articles.show');
Route::get('/hello', [HelloWorldController::class, 'index'])->name('hello');
```

4. **Étape 4 — Tester les routes enregistrées :**

```powershell
php artisan route:list
```

## 5. Livrable attendu
- **Fichiers créés/modifiés :** `HomeController.php`, `ArticleController.php`, `routes/web.php`
- **Résultat vérifié :** `php artisan route:list` affiche les routes `home` (`/`), `articles.show` (`/articles/{id}`) et `hello` (`/hello`).

## 6. Glossaire
- **Contrôleur mince :** contrôleur qui délègue le travail au Service métier et retourne simplement la vue.
- **Injection de dépendances :** mécanisme par lequel Laravel crée et fournit automatiquement les objets demandés dans `__construct(...)`.
- **Route nommée (`->name(...)`) :** identifiant logique donné à une URL pour la générer proprement dans le code et les vues.
