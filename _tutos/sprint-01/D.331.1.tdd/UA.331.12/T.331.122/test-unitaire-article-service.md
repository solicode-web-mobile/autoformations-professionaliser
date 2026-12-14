---
layout: tuto
title: "Écrire le test unitaire ArticleServiceTest"
sous_titre: "Tester les méthodes de ArticleService avec Factory et expectException"
slug: "test-unitaire-article-service"
slug_domaine: "tdd"
slug_ua: "tests-unitaires-feature-couches"
permalink: /tutos/test-unitaire-article-service/
tuto_id: "T.331.122"
version: "normal"
ua: "UA.331.12"
type: "tuto-sequence"
etape: 1101
nav_order: 2
branche: "sprint1"
---

## 1. Contexte & Objectif
Vous allez écrire un **test unitaire** pour `ArticleService` afin de prouver qu'il retourne uniquement les articles publiés, qu'il rejette les brouillons et qu'il calcule bien le temps de lecture.

## 3. Notions Essentielles

### 2.1 Préparer chaque test avec `setUp()`
La méthode `setUp()` s'exécute automatiquement avant chaque méthode de test. On y crée `$this->articleService = new ArticleService();` pour éviter de le répéter.

### 2.2 Tester une erreur attendue avec `expectException`
Si l'on demande un brouillon ou un ID inexistant à `getPublishedArticleOrFail()`, le service doit lancer `ModelNotFoundException`.
On écrit `$this->expectException(ModelNotFoundException::class);` juste avant l'appel pour vérifier que l'erreur est bien déclenchée.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Générer le test unitaire :**

```powershell
php artisan make:test ArticleServiceTest --unit
```

2. **Étape 2 — Compléter `src/tests/Unit/ArticleServiceTest.php` :**
   Utilisez `RefreshDatabase`, `Article::factory()->create(...)` et `Article::factory()->draft()->create()` pour tester les 3 méthodes de `ArticleService` (voir [ArticleServiceTest.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/tests/Unit/ArticleServiceTest.php)) :

```php
<?php

namespace Tests\Unit;

use App\Models\Article;
use App\Services\ArticleService;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ArticleServiceTest extends TestCase
{
    use RefreshDatabase;

    private ArticleService $articleService;

    protected function setUp(): void
    {
        parent::setUp();
        $this->articleService = new ArticleService();
    }

    public function test_it_returns_published_article_when_found(): void
    {
        $article = Article::factory()->create([
            'title' => 'Article Test',
            'is_published' => true,
            'published_at' => now()->subHour(),
        ]);

        $result = $this->articleService->getPublishedArticleOrFail($article->id);

        $this->assertSame('Article Test', $result->title);
    }

    public function test_it_throws_exception_when_article_is_missing_or_unpublished(): void
    {
        $draft = Article::factory()->draft()->create();

        $this->expectException(ModelNotFoundException::class);
        $this->articleService->getPublishedArticleOrFail($draft->id);
    }
}
```

3. **Étape 3 — Exécuter le test unitaire :**

```powershell
php artisan test --filter=ArticleServiceTest
```

## 5. Livrable attendu
- **Fichier créé :** `src/tests/Unit/ArticleServiceTest.php`
- **Résultat vérifié :** tous les tests de `ArticleServiceTest` passent au vert (`PASS`).

## 6. Glossaire
- **`setUp()` :** méthode exécutée automatiquement avant chaque test pour préparer les objets nécessaires.
- **`expectException(...)` :** assertion PHPUnit qui vérifie qu'une erreur précise est bien lancée.
- **Assertion (`assertSame`) :** vérification qui compare la valeur obtenue avec la valeur attendue.
