---
layout: tuto
title: "Écrire le test unitaire ArticleServiceTest"
sous_titre: "Tester les méthodes de ArticleService avec Tests\\TestCase, Factory et expectException"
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
livrable_sprint: "src/tests/Unit/ArticleServiceTest.php"
---

## 1. Contexte & Objectif
La base de test est isolée (`T.331.121`). Vous allez maintenant écrire le **test unitaire** de `ArticleService` pour prouver que ses 3 méthodes fonctionnent dans les cas normaux et les cas d'erreur.

## 2. Fichiers de départ
- `src/app/Services/ArticleService.php` (Service métier à tester).
- `src/database/factories/ArticleFactory.php` (Factory et état `draft()` utilisés pour créer des données de test).
- `src/.env.testing` (configuré dans `T.331.121`).

## 3. Notions Essentielles

### 3.1 Pourquoi étendre `Tests\TestCase` et non `PHPUnit\Framework\TestCase` ?
Par défaut, la commande `--unit` crée une classe qui étend `PHPUnit\Framework\TestCase`. Cette classe est légère mais **ne démarre pas Laravel** : ni Eloquent, ni `Factory`, ni `now()`, ni `RefreshDatabase` ne fonctionnent.
Dès qu'un test unitaire utilise la base de données ou les outils Laravel, on importe et on étend **`Tests\TestCase`** :

```php
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ArticleServiceTest extends TestCase
{
    use RefreshDatabase;
}
```

### 3.2 Préparer chaque test avec `setUp()`
La méthode `setUp()` s'exécute automatiquement avant **chaque** méthode de test. On appelle toujours `parent::setUp()` en premier pour démarrer Laravel, puis on crée le service à tester :

```php
private ArticleService $service;

protected function setUp(): void
{
    parent::setUp();
    $this->service = new ArticleService();
}
```

### 3.3 Créer des articles de test avec une `Factory` et `now()`
Pour tester un tri par date ou un brouillon sans dépendre de la base de développement, chaque test fabrique ses propres articles *(exemple simplifié à 2 champs)* :

```php
$ancien = Article::factory()->create([
    'titre' => 'Ancien Article',
    'publie_le' => now()->subDays(5),
]);
$brouillon = Article::factory()->brouillon()->create();
```

- `now()->subDays(5)` retourne une date de 5 jours dans le passé (et `now()->subHour()` une heure dans le passé).
- `draft()` applique l'état « brouillon » défini dans la Factory.

### 3.4 Vérifier valeurs, exceptions et pagination (`assertSame`, `expectException`)
- **`$this->assertSame('Attendu', $obtenu)` :** vérifie que les deux valeurs sont identiques (même valeur et même type).
- **`$this->expectException(ModelNotFoundException::class)` :** annonce avant l'appel que la méthode **doit** lancer une exception précise ; si aucune exception n'est lancée, le test échoue.
- **Contrôler un paginateur :** `$paginator->total()` donne le nombre total d'éléments publiés, et `$paginator->items()[0]` donne le premier élément de la page.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Générer la classe `ArticleServiceTest` :**

```bash
php artisan make:test ArticleServiceTest --unit
```

2. **Étape 2 — Compléter `src/tests/Unit/ArticleServiceTest.php` :**
   Remplacez `use PHPUnit\Framework\TestCase;` par `use Tests\TestCase;`, activez `use RefreshDatabase;` et écrivez les 5 tests correspondant aux comportements de `ArticleService` (référence : [ArticleServiceTest.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/tests/Unit/ArticleServiceTest.php)) :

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

    public function test_it_throws_exception_when_article_id_does_not_exist(): void
    {
        $this->expectException(ModelNotFoundException::class);
        $this->articleService->getPublishedArticleOrFail(999999);
    }

    public function test_it_lists_only_published_articles_ordered_by_latest(): void
    {
        $older = Article::factory()->create([
            'title' => 'Ancien Article',
            'published_at' => now()->subDays(5),
        ]);
        $newer = Article::factory()->create([
            'title' => 'Nouvel Article',
            'published_at' => now()->subDay(),
        ]);
        Article::factory()->draft()->create([
            'title' => 'Brouillon Caché',
        ]);

        $paginator = $this->articleService->listPublishedArticles(9);

        $this->assertSame(2, $paginator->total());
        $this->assertSame($newer->id, $paginator->items()[0]->id);
        $this->assertSame($older->id, $paginator->items()[1]->id);
    }

    public function test_it_calculates_reading_time_at_200_words_per_minute(): void
    {
        $shortContent = implode(' ', array_fill(0, 50, 'laravel'));
        $longContent = implode(' ', array_fill(0, 450, 'laravel'));

        $this->assertSame(1, $this->articleService->calculateReadingTime($shortContent));
        $this->assertSame(3, $this->articleService->calculateReadingTime($longContent));
    }
}
```

3. **Étape 3 — Exécuter le test unitaire :**

```bash
php artisan test --filter=ArticleServiceTest
```

## 5. Livrable attendu
- **Fichier créé :** `src/tests/Unit/ArticleServiceTest.php`
- **Résultat vérifié :** `php artisan test --filter=ArticleServiceTest` passe à 100 % au vert (`5 passed`).

## 6. Glossaire
- **`Tests\TestCase` :** classe de base des tests Laravel qui démarre l'application, Eloquent et `RefreshDatabase`.
- **`setUp()` :** méthode exécutée automatiquement avant chaque test pour préparer les objets nécessaires.
- **Factory de test :** outil Laravel qui crée rapidement des enregistrements réalistes et isolés pendant un test.
- **`assertSame(...)` :** assertion PHPUnit qui compare deux valeurs et leurs types.
- **`expectException(...)` :** assertion PHPUnit qui vérifie qu'une exception précise est bien lancée.
