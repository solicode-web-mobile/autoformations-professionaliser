---
layout: tuto
title: "Écrire le test Feature ArticleConsultationTest"
sous_titre: "Tester les pages /, /articles/{id} et les erreurs 404 avec PHPUnit"
slug: "test-feature-article-consultation"
slug_domaine: "tdd"
slug_ua: "tests-unitaires-feature-couches"
permalink: /tutos/test-feature-article-consultation/
tuto_id: "T.331.123"
version: "normal"
ua: "UA.331.12"
type: "tuto-sequence"
etape: 1102
nav_order: 3
branche: "sprint1"
livrable_sprint: "src/tests/Feature/ArticleConsultationTest.php"
---

## 1. Contexte & Objectif
Le test unitaire du Service passe (`T.331.122`). Vous allez maintenant écrire un **test Feature** (`ArticleConsultationTest`) pour vérifier toute la chaîne HTTP : route, contrôleur, service et vue Blade sur `/` et `/articles/{id}`.

## 2. Fichiers de départ
- `src/routes/web.php` (routes publiques et route nommée `articles.show`).
- `src/app/Http/Controllers/HomeController.php` et `src/app/Http/Controllers/ArticleController.php`.
- `src/database/factories/ArticleFactory.php` (pour créer des articles publiés ou brouillons pendant les tests).

## 3. Notions Essentielles

### 3.1 Simuler une requête HTTP avec `$this->get()` et `route()`
Dans un test Feature, `$this->get(...)` appelle une URL comme le ferait un visiteur dans son navigateur. Sur une version simplifiée du Blog, on peut passer une URL directe ou le helper `route()` :

```php
$article = Article::factory()->create(['titre' => 'Découvrir Laravel']);

$reponseAccueil = $this->get('/');
$reponseDetail = $this->get(route('articles.detail', $article->id));
```

### 3.2 Vérifier le statut HTTP et le contenu HTML affiché
Une fois la réponse reçue dans `$response`, on enchaîne les assertions :

```php
$response->assertStatus(200);
$response->assertSee('Découvrir Laravel');
$response->assertDontSee('Brouillon Privé');
```

- **`assertStatus(200)` / `assertStatus(404)` :** vérifie que la page répond bien (`200 OK`) ou bloque l'accès (`404 Not Found` pour un brouillon ou un ID absent).
- **`assertSee($texte)` :** vérifie que le texte attendu apparaît bien dans le HTML retourné.
- **`assertDontSee($texte)` :** vérifie qu'une donnée privée (ex. un brouillon) n'apparaît **pas** dans la page.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Générer `src/tests/Feature/ArticleConsultationTest.php` :**

```bash
php artisan make:test ArticleConsultationTest
```

2. **Étape 2 — Écrire les 4 scénarios de test Feature :**
   Complétez `src/tests/Feature/ArticleConsultationTest.php` avec `use RefreshDatabase;` pour tester l'accueil, la page détail, un brouillon (`404`) et un ID inconnu (`404`) (référence : [ArticleConsultationTest.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/tests/Feature/ArticleConsultationTest.php)) :

```php
<?php

namespace Tests\Feature;

use App\Models\Article;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ArticleConsultationTest extends TestCase
{
    use RefreshDatabase;

    public function test_home_page_displays_only_published_articles(): void
    {
        $published = Article::factory()->create([
            'title' => 'Article Publié Visible',
            'is_published' => true,
            'published_at' => now()->subDay(),
        ]);

        $draft = Article::factory()->draft()->create([
            'title' => 'Brouillon Masqué',
        ]);

        $response = $this->get('/');

        $response->assertStatus(200);
        $response->assertSee($published->title);
        $response->assertDontSee($draft->title);
    }

    public function test_visitor_can_read_a_published_article_detail_page(): void
    {
        $article = Article::factory()->create([
            'title' => 'Comprendre Architecture Couches',
            'author_name' => 'Sara Benjelloun',
            'reading_time' => 5,
            'is_published' => true,
            'published_at' => now()->subDay(),
        ]);

        $response = $this->get(route('articles.show', $article->id));

        $response->assertStatus(200);
        $response->assertSee('Comprendre Architecture Couches');
        $response->assertSee('Sara Benjelloun');
        $response->assertSee('5 min de lecture');
    }

    public function test_unpublished_article_returns_404(): void
    {
        $draft = Article::factory()->draft()->create([
            'title' => 'Article Non Publié',
        ]);

        $response = $this->get('/articles/' . $draft->id);

        $response->assertStatus(404);
    }

    public function test_unknown_article_id_returns_404(): void
    {
        $response = $this->get('/articles/999999');

        $response->assertStatus(404);
    }
}
```

3. **Étape 3 — Exécuter toute la suite de tests du Sprint 1 :**

```bash
php artisan test
```

## 5. Livrable attendu
- **Fichier créé :** `src/tests/Feature/ArticleConsultationTest.php`
- **Résultat vérifié :** `php artisan test` passe à 100 % au vert (`11 passed` : `ExampleTest`, `HelloWorldTest`, `ArticleServiceTest` et `ArticleConsultationTest`).

## 6. Glossaire
- **`$this->get(...)` :** méthode PHPUnit/Laravel qui simule une requête HTTP `GET` sur une route.
- **`assertStatus(200 / 404)` :** assertion qui vérifie le code HTTP retourné par l'application.
- **`assertSee` / `assertDontSee` :** assertions qui vérifient qu'un texte est présent ou absent dans le HTML généré.
