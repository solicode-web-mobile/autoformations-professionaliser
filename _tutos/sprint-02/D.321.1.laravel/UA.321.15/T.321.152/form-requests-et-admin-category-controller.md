---
layout: tuto
title: "Valider avec FormRequest et créer Admin\\CategoryController"
sous_titre: "Créer StoreCategoryRequest, UpdateCategoryRequest et les 6 actions CRUD avec messages flash"
slug: "form-requests-et-admin-category-controller"
slug_domaine: "laravel"
slug_ua: "crud-categories-filtrage-preline"
permalink: /tutos/form-requests-et-admin-category-controller/
tuto_id: "T.321.152"
version: "normal"
ua: "UA.321.15"
type: "tuto-sequence"
etape: 2101
nav_order: 2
branche: "sprint2"
livrable_sprint: "src/app/Http/Controllers/Admin/CategoryController.php"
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
La logique métier des catégories est isolée dans `CategoryService`.

Vous allez maintenant sortir la validation des formulaires dans deux classes **FormRequest** (`StoreCategoryRequest` et `UpdateCategoryRequest`), puis créer le contrôleur mince `Admin\CategoryController` pour gérer les 6 actions CRUD et afficher des alertes claires.

## 2. Fichiers de départ
- `src/app/Services/CategoryService.php` et `src/app/Models/Category.php`.

## 3. Notions Essentielles

### 3.1 `FormRequest` et règles `Rule::unique` / `Rule::in`
Un **FormRequest** est une classe dédiée à la validation d'un formulaire avant même d'entrer dans la méthode du contrôleur :
- **`authorize()` :** retourne `true` si l'utilisateur a le droit d'envoyer la requête.
- **`rules()` :** définit les règles sur chaque champ (`required`, `unique:...`, `Rule::in(...)`).
- **`Rule::in($liste)` :** vérifie que la valeur envoyée fait partie d'une liste fermée autorisée.

En **modification (`update`)**, la règle d'unicité doit ignorer la ligne en cours de modification, sinon Laravel refuserait d'enregistrer la catégorie sans changer son nom :

```php
Rule::unique('categories', 'name')->ignore($this->route('category'))
```

### 3.2 Contrôleur mince, Route Model Binding et messages flash
Avec le **Route Model Binding**, Laravel retrouve automatiquement la `Category` à partir de l'URL et l'injecte en paramètre (`edit(Category $category)`).
Si une suppression échoue à cause de `DomainException`, le contrôleur attrape l'exception (`try / catch`) et redirige avec un message flash `->with('error', $exception->getMessage())`.

**Exemple simplifié (Blog) :**

```php
public function store(StoreCategoryRequest $request): RedirectResponse
{
    $this->categoryService->createCategory($request->validated());

    return redirect()->route('admin.categories.index')->with('success', 'Enregistré.');
}
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Générer `StoreCategoryRequest` et `UpdateCategoryRequest` :** Depuis `src/`, exécutez :

```bash
php artisan make:request StoreCategoryRequest
php artisan make:request UpdateCategoryRequest
```

2. **Étape 2 — Écrire `src/app/Http/Requests/StoreCategoryRequest.php` :**

```php
<?php

namespace App\Http\Requests;

use App\Models\Category;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StoreCategoryRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:100', 'unique:categories,name'],
            'color' => ['required', 'string', Rule::in(array_keys(Category::ALLOWED_COLORS))],
            'description' => ['nullable', 'string', 'max:500'],
        ];
    }
}
```

3. **Étape 3 — Écrire `src/app/Http/Requests/UpdateCategoryRequest.php` :** Ajoutez `->ignore($this->route('category'))` sur `name` :

```php
<?php

namespace App\Http\Requests;

use App\Models\Category;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdateCategoryRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'name' => [
                'required',
                'string',
                'max:100',
                Rule::unique('categories', 'name')->ignore($this->route('category')),
            ],
            'color' => ['required', 'string', Rule::in(array_keys(Category::ALLOWED_COLORS))],
            'description' => ['nullable', 'string', 'max:500'],
        ];
    }
}
```

4. **Étape 4 — Générer et écrire `src/app/Http/Controllers/Admin/CategoryController.php` :**

```bash
php artisan make:controller Admin/CategoryController
```

Complétez le contrôleur avec les 6 actions (`index`, `create`, `store`, `edit`, `update`, `destroy`) :

```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Http\Requests\StoreCategoryRequest;
use App\Http\Requests\UpdateCategoryRequest;
use App\Models\Category;
use App\Services\CategoryService;
use DomainException;
use Illuminate\Contracts\View\View;
use Illuminate\Http\RedirectResponse;

class CategoryController extends Controller
{
    public function __construct(
        private readonly CategoryService $categoryService
    ) {
    }

    public function index(): View
    {
        $categories = $this->categoryService->listCategoriesWithArticleCount();

        return view('admin.categories.index', compact('categories'));
    }

    public function create(): View
    {
        return view('admin.categories.create', [
            'colors' => Category::ALLOWED_COLORS,
        ]);
    }

    public function store(StoreCategoryRequest $request): RedirectResponse
    {
        $this->categoryService->createCategory($request->validated());

        return redirect()
            ->route('admin.categories.index')
            ->with('success', 'Catégorie créée avec succès.');
    }

    public function edit(Category $category): View
    {
        return view('admin.categories.edit', [
            'category' => $category,
            'colors' => Category::ALLOWED_COLORS,
        ]);
    }

    public function update(UpdateCategoryRequest $request, Category $category): RedirectResponse
    {
        $this->categoryService->updateCategory($category, $request->validated());

        return redirect()
            ->route('admin.categories.index')
            ->with('success', 'Catégorie mise à jour avec succès.');
    }

    public function destroy(Category $category): RedirectResponse
    {
        try {
            $this->categoryService->deleteCategory($category);

            return redirect()
                ->route('admin.categories.index')
                ->with('success', 'Catégorie supprimée avec succès.');
        } catch (DomainException $exception) {
            return redirect()
                ->route('admin.categories.index')
                ->with('error', $exception->getMessage());
        }
    }
}
```

5. **Étape 5 — Vérifier immédiatement la syntaxe PHP :**

```bash
php -l app/Http/Requests/StoreCategoryRequest.php
php -l app/Http/Requests/UpdateCategoryRequest.php
php -l app/Http/Controllers/Admin/CategoryController.php
```

Chaque commande doit afficher `No syntax errors detected`.

## 5. Livrable attendu
- **Fichiers créés :**
  - `src/app/Http/Requests/StoreCategoryRequest.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/app/Http/Requests/StoreCategoryRequest.php))
  - `src/app/Http/Requests/UpdateCategoryRequest.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/app/Http/Requests/UpdateCategoryRequest.php))
  - `src/app/Http/Controllers/Admin/CategoryController.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/app/Http/Controllers/Admin/CategoryController.php))

## 6. Glossaire
- **`FormRequest` :** Classe Laravel dédiée à l'autorisation et à la validation des données d'une requête HTTP.
- **`Rule::unique` / `Rule::in` :** Règles de validation pour vérifier l'unicité en base (avec `ignore()` en édition) ou l'appartenance à une liste fermée.
- **Route Model Binding :** Injection automatique du modèle Eloquent correspondant au paramètre de la route.
- **Message flash (`with`) :** Message temporaire stocké en session pour s'afficher une seule fois après une redirection.
