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
livrable_sprint: "src/app/Http/Controllers/HomeController.php"
---

## 1. Contexte & Objectif
Votre `ArticleService` fonctionne. Vous allez maintenant créer les deux contrôleurs minces (`HomeController` et `ArticleController`) et déclarer les routes dans `routes/web.php` tout en conservant la route `/hello` du Sprint 0.

## 2. Fichiers de départ
- `src/app/Services/ArticleService.php` (créé dans `T.321.131`).
- `src/routes/web.php` (issu du Sprint 0, contenant déjà la route `/hello`).

## 3. Notions Essentielles

### 3.1 L'injection de dépendances expliquée simplement
Normalement, pour utiliser un service, on écrit `$service = new ArticleService();`.
Avec l'**injection de dépendances**, vous écrivez simplement `ArticleService $articleService` dans les paramètres de `__construct(...)`. Laravel crée l'objet automatiquement et le donne au contrôleur à chaque requête.

```mermaid
flowchart LR
    IOC["Conteneur Laravel"] -- "crée et injecte ArticleService" --> CTRL["ArticleController"]
```

### 3.2 Contrôleur mince, routes nommées et `whereNumber('id')`
Sur une version simplifiée pour le Blog :
- Un **contrôleur mince** ne contient aucune requête Eloquent : il appelle le Service et retourne `view(...)`.
- **`->name('articles.detail')` :** donne un nom à l'URL pour ne pas écrire `/articles/...` en dur dans les vues.
- **`->whereNumber('id')` :** accepte uniquement des chiffres pour `{id}` (ex. `/articles/1` passe, `/articles/abc` est refusé).

```php
Route::get('/articles/{id}', [ArticleController::class, 'show'])
    ->whereNumber('id')
    ->name('articles.detail');
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `HomeController` :**

```bash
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
        $articles = $this->articleService->listPublishedArticles();

        return view('home', compact('articles'));
    }
}
```

2. **Étape 2 — Créer `ArticleController` :**

```bash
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

3. **Étape 3 — Mettre à jour `src/routes/web.php` (en gardant `hello`) :**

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

4. **Étape 4 — Vérifier les routes enregistrées :**

```bash
php artisan route:list
```

## 5. Livrable attendu
- **Fichiers créés/modifiés :** `src/app/Http/Controllers/HomeController.php`, `src/app/Http/Controllers/ArticleController.php`, `src/routes/web.php`
- **Résultat vérifié :** `php artisan route:list` affiche les routes `home` (`/`), `articles.show` (`/articles/{id}`) et `hello` (`/hello`).

## 6. Glossaire
- **Injection de dépendances :** mécanisme par lequel Laravel crée et fournit automatiquement les objets demandés dans `__construct(...)`.
- **Contrôleur mince :** contrôleur qui délègue la logique métier au Service et retourne simplement la vue.
- **Route nommée (`->name(...)`) :** identifiant logique donné à une URL pour la générer proprement dans le code et les vues.
- **`whereNumber` :** contrainte de route qui accepte uniquement un paramètre numérique entier.
