---
layout: tuto
title: "Mettre à jour HomeController et déclarer les routes /admin/categories"
sous_titre: "Passer les articles en vedette, les catégories et le filtre actif dans HomeController et configurer web.php"
slug: "home-controller-et-routes-admin"
slug_domaine: "laravel"
slug_ua: "crud-categories-filtrage-preline"
permalink: /tutos/home-controller-et-routes-admin/
tuto_id: "T.321.153"
version: "normal"
ua: "UA.321.15"
type: "tuto-sequence"
etape: 2102
nav_order: 3
branche: "sprint2"
livrable_sprint: "src/routes/web.php"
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
Les services et le contrôleur admin des catégories sont écrits.

Vous allez mettre à jour `HomeController` pour alimenter la page d'accueil (carrousel, liste des catégories et grille filtrée), puis déclarer les routes `/admin/categories` dans `src/routes/web.php`.

## 2. Fichiers de départ
- `src/app/Http/Controllers/HomeController.php` et `src/routes/web.php` (Sprint 1).
- `src/app/Services/CategoryService.php` et `src/app/Http/Controllers/Admin/CategoryController.php` (Sprint 2).

## 3. Notions Essentielles

### 3.1 Injection de dépendances multiple et `Request::query()`
Un contrôleur peut recevoir **plusieurs Services** dans son constructeur (`ArticleService` et `CategoryService`).
Pour lire un filtre passé dans l'URL (comme `/?category=laravel`), on utilise `$request->query('category')`. Si le paramètre est absent ou vide, on garde `null`.

**Exemple simplifié (Blog) :**

```php
public function __construct(
    private readonly ArticleService $articleService,
    private readonly CategoryService $categoryService
) {
}

public function index(Request $request): View
{
    $slug = $request->query('category');
    // ...
}
```

### 3.2 `Route::prefix()`, `name()` et `Route::resource(...)->except(['show'])`
Plutôt que d'écrire 6 lignes de routes manuelles pour le CRUD d'administration :
- **`Route::prefix('admin')->name('admin.')->group(...)`** préfixe toutes les URLs par `/admin/` et tous les noms de routes par `admin.`.
- **`Route::resource('categories', ...)->except(['show'])`** génère d'un coup les `6` routes CRUD (`index`, `create`, `store`, `edit`, `update`, `destroy`) sans la route `show` qui est inutile ici.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Mettre à jour `src/app/Http/Controllers/HomeController.php` :** Injectez `CategoryService` aux côtés d'`ArticleService`, lisez `?category=...` et transmettez `featuredArticles`, `categories`, `articles` et `activeCategorySlug` à la vue `home` :

```php
<?php

namespace App\Http\Controllers;

use App\Services\ArticleService;
use App\Services\CategoryService;
use Illuminate\Contracts\View\View;
use Illuminate\Http\Request;

class HomeController extends Controller
{
    public function __construct(
        private readonly ArticleService $articleService,
        private readonly CategoryService $categoryService
    ) {
    }

    public function index(Request $request): View
    {
        $rawCategory = $request->query('category');
        $activeCategorySlug = is_string($rawCategory) && trim($rawCategory) !== ''
            ? trim($rawCategory)
            : null;

        $featuredArticles = $this->articleService->getFeaturedArticles(3);
        $categories = $this->categoryService->listCategoriesForPublicFilter();
        $articles = $this->articleService->listPublishedArticles(9, $activeCategorySlug);

        return view('home', compact(
            'featuredArticles',
            'categories',
            'articles',
            'activeCategorySlug'
        ));
    }
}
```

2. **Étape 2 — Déclarer les routes `/admin/categories` dans `src/routes/web.php` :** Importez `Admin\CategoryController` avec l'alias `AdminCategoryController` et ajoutez le groupe `admin.` :

```php
<?php

use App\Http\Controllers\Admin\CategoryController as AdminCategoryController;
use App\Http\Controllers\ArticleController;
use App\Http\Controllers\HelloWorldController;
use App\Http\Controllers\HomeController;
use Illuminate\Support\Facades\Route;

Route::get('/', [HomeController::class, 'index'])->name('home');
Route::get('/articles/{id}', [ArticleController::class, 'show'])
    ->whereNumber('id')
    ->name('articles.show');
Route::get('/hello', [HelloWorldController::class, 'index'])->name('hello');

Route::prefix('admin')->name('admin.')->group(function (): void {
    Route::resource('categories', AdminCategoryController::class)->except(['show']);
});
```

3. **Étape 3 — Vérifier immédiatement les routes déclarées :** Depuis `src/`, exécutez :

```bash
php artisan route:list
```

Vérifiez que les routes publiques (`home`, `articles.show`, `hello`) et les `6` routes `admin.categories.index`, `create`, `store`, `edit`, `update`, `destroy` apparaissent bien.

## 5. Livrable attendu
- **Fichiers mis à jour :**
  - `src/app/Http/Controllers/HomeController.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/app/Http/Controllers/HomeController.php))
  - `src/routes/web.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/routes/web.php))

## 6. Glossaire
- **`Request::query()` :** Méthode pour lire un paramètre passé après `?` dans l'URL (query string).
- **`Route::prefix` / `name` :** Regroupe plusieurs routes pour partager un préfixe d'URL et un préfixe de nom.
- **`Route::resource(...)->except(['show'])` :** Génère les 6 routes CRUD standard sans la route d'affichage unitaire `show`.
