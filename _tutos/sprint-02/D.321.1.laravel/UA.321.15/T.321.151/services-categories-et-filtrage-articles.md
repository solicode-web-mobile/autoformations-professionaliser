---
layout: tuto
title: "Créer CategoryService et étendre ArticleService (carrousel et filtrage)"
sous_titre: "Expliquer with, withCount, when, whereHas, limit, withQueryString et DomainException puis tester dans Tinker"
slug: "services-categories-et-filtrage-articles"
slug_domaine: "laravel"
slug_ua: "crud-categories-filtrage-preline"
permalink: /tutos/services-categories-et-filtrage-articles/
tuto_id: "T.321.151"
version: "normal"
ua: "UA.321.15"
type: "tuto-sequence"
etape: 2100
nav_order: 1
branche: "sprint2"
livrable_sprint: "src/app/Services/CategoryService.php"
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
Les modèles `Category` et `Article` sont prêts en base de données.

Selon l'architecture **MVC + Couche Service**, vous allez créer `CategoryService` (gestion des catégories, slug unique et protection contre la suppression liée) et enrichir `ArticleService` (carrousel des 3 derniers articles et filtrage par catégorie).

## 2. Fichiers de départ
- `src/app/Models/Category.php` et `src/app/Models/Article.php` (Sprint 2).
- `src/app/Services/ArticleService.php` (Sprint 1).
- `docs/architecture/adr-01-consultation-article.md` *(rôle de la couche Service métier)*.

## 3. Notions Essentielles

### 3.1 Chargement anticipé `->with()` (éviter le problème $N+1$)
Quand on affiche `10` articles avec leur catégorie, sans précaution Eloquent exécute `1` requête pour les articles puis `10` requêtes en plus pour chaque catégorie (**problème $N+1$**).
`->with('category')` charge toutes les catégories nécessaires en **2 requêtes au total** dès le départ.

```php
$articles = Article::query()->with('category')->get();
```

### 3.2 Comptage relationnel `->withCount()`
`->withCount('articles')` ajoute automatiquement un attribut `articles_count` sur chaque catégorie, sans charger tous les articles en mémoire. On peut aussi filtrer ce compteur avec une fonction anonyme :

```php
$categories = Category::query()
    ->withCount(['articles' => fn ($q) => $q->published()])
    ->get();
```

### 3.3 Filtrage conditionnel `->when()`, `->whereHas()`, `->limit()` et `->withQueryString()`
- **`->when($condition, $callback)` :** applique le filtre seulement si `$condition` est vraie *(ex. si un slug de catégorie est fourni)*.
- **`->whereHas('category', fn ($q) => ...)` :** garde uniquement les articles dont la catégorie liée respecte une condition *(ex. son `slug`)*.
- **`->limit(3)` :** limite la requête aux `3` résultats demandés (utile pour un carrousel).
- **`->withQueryString()` :** conserve les paramètres de l'URL (`?category=laravel`) sur les liens de pagination (`?category=laravel&page=2`).

**Exemple simplifié (Blog) :**

```php
$articles = Article::query()
    ->with('category')
    ->when($slug, fn ($q) => $q->whereHas('category', fn ($c) => $c->where('slug', $slug)))
    ->limit(3)
    ->get();
```

### 3.4 Garde métier `exists()` et `DomainException`
Avant de supprimer une catégorie, le Service vérifie s'il reste des articles rattachés avec `$category->articles()->exists()`. Si c'est vrai, il lève une **`DomainException`** avec un message clair plutôt que de laisser MySQL lancer une erreur SQL brute.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/app/Services/CategoryService.php` :** Créez le fichier `src/app/Services/CategoryService.php` avec les méthodes de liste, création/édition (avec génération de slug unique) et suppression sécurisée :

```php
<?php

namespace App\Services;

use App\Models\Category;
use DomainException;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Support\Str;

class CategoryService
{
    public function listCategoriesWithArticleCount(): Collection
    {
        return Category::query()
            ->withCount('articles')
            ->orderBy('name')
            ->get();
    }

    public function listCategoriesForPublicFilter(): Collection
    {
        return Category::query()
            ->withCount(['articles' => fn ($query) => $query->published()])
            ->orderBy('name')
            ->get();
    }

    public function createCategory(array $data): Category
    {
        return Category::query()->create([
            'name' => trim($data['name']),
            'slug' => $this->generateUniqueSlug($data['name']),
            'color' => $data['color'],
            'description' => $data['description'] ?? null,
        ]);
    }

    public function updateCategory(Category $category, array $data): Category
    {
        $category->update([
            'name' => trim($data['name']),
            'slug' => $this->generateUniqueSlug($data['name'], $category->id),
            'color' => $data['color'],
            'description' => $data['description'] ?? null,
        ]);

        return $category->refresh();
    }

    public function deleteCategory(Category $category): void
    {
        if ($category->articles()->exists()) {
            throw new DomainException(
                'Suppression impossible : cette catégorie contient des articles associés.'
            );
        }

        $category->delete();
    }

    private function generateUniqueSlug(string $name, ?int $ignoreId = null): string
    {
        $baseSlug = Str::slug($name);
        $slug = $baseSlug !== '' ? $baseSlug : 'categorie';
        $counter = 2;

        while (
            Category::query()
                ->where('slug', $slug)
                ->when($ignoreId !== null, fn ($query) => $query->where('id', '!=', $ignoreId))
                ->exists()
        ) {
            $slug = ($baseSlug !== '' ? $baseSlug : 'categorie') . '-' . $counter;
            $counter++;
        }

        return $slug;
    }
}
```

2. **Étape 2 — Mettre à jour `src/app/Services/ArticleService.php` :** Ajoutez `getFeaturedArticles(int $limit = 3)`, ajoutez le paramètre optionnel `?string $categorySlug = null` avec `when`/`whereHas`/`withQueryString` dans `listPublishedArticles()`, et ajoutez `->with('category')` dans `getPublishedArticleOrFail()` :

```php
<?php

namespace App\Services;

use App\Models\Article;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Database\Eloquent\ModelNotFoundException;

class ArticleService
{
    public function getFeaturedArticles(int $limit = 3): Collection
    {
        return Article::query()
            ->with('category')
            ->published()
            ->latest('published_at')
            ->limit($limit)
            ->get();
    }

    public function listPublishedArticles(int $perPage = 9, ?string $categorySlug = null): LengthAwarePaginator
    {
        return Article::query()
            ->with('category')
            ->published()
            ->when(
                $categorySlug !== null && $categorySlug !== '',
                fn ($query) => $query->whereHas(
                    'category',
                    fn ($categoryQuery) => $categoryQuery->where('slug', $categorySlug)
                )
            )
            ->latest('published_at')
            ->paginate($perPage)
            ->withQueryString();
    }

    public function getPublishedArticleOrFail(int $id): Article
    {
        $article = Article::query()
            ->with('category')
            ->published()
            ->find($id);

        if ($article === null) {
            throw (new ModelNotFoundException())->setModel(Article::class, [$id]);
        }

        return $article;
    }

    public function calculateReadingTime(string $content): int
    {
        $wordCount = str_word_count(strip_tags($content));

        return max(1, (int) ceil($wordCount / 200));
    }
}
```

3. **Étape 3 — Vérifier immédiatement dans `php artisan tinker` :**

```bash
php artisan tinker
```

Exécutez dans Tinker :

```php
$as = app(\App\Services\ArticleService::class);
$as->getFeaturedArticles(3)->count();
// Résultat attendu : 3

$as->listPublishedArticles(9, 'architecture')->total();
// Résultat attendu : 2

$cs = app(\App\Services\CategoryService::class);
$cs->listCategoriesWithArticleCount()->pluck('articles_count', 'slug');
// Vérifie le compteur d'articles par slug

$arch = \App\Models\Category::where('slug', 'architecture')->first();
$cs->deleteCategory($arch);
// Doit lever DomainException : "Suppression impossible : cette catégorie contient des articles associés."
```

## 5. Livrable attendu
- **Fichiers créés ou mis à jour :**
  - `src/app/Services/CategoryService.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/app/Services/CategoryService.php))
  - `src/app/Services/ArticleService.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/app/Services/ArticleService.php))

## 6. Glossaire
- **Eager Loading (`with`) :** Chargement anticipé des relations en une seule requête supplémentaire pour éviter le problème $N+1$.
- **`withCount` :** Compte le nombre d'enregistrements liés sans charger les objets complets.
- **`when` / `whereHas` :** Méthodes Eloquent pour appliquer un filtre conditionnel et filtrer selon une relation.
- **`withQueryString()` :** Conserve les paramètres actuels de l'URL sur les liens de pagination.
