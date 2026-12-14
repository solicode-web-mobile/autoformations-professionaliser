---
layout: tuto
title: "Écrire le test Feature ArticleConsultationTest"
sous_titre: "Vérifier les pages /, /articles/{id} et l'erreur 404 de bout en bout"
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
---

## 1. Contexte & Objectif
`ArticleServiceTest` vérifie votre Service. Vous allez maintenant écrire un **test Feature** (`ArticleConsultationTest`) pour vérifier les vraies pages HTML retournées par `/` et `/articles/{id}`.

## 3. Notions Essentielles

### 2.1 Vérifier ce qui est visible et ce qui est caché
- **`$response->assertSee($titre)` :** vérifie que l'article publié apparaît dans le HTML.
- **`$response->assertDontSee($brouillon)` :** vérifie qu'un article brouillon n'apparaît **pas** sur la page d'accueil.
- **`$response->assertStatus(404)` :** vérifie qu'un brouillon ou un ID inconnu renvoie bien une erreur `404`.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Générer le test Feature :**

```powershell
php artisan make:test ArticleConsultationTest
```

2. **Étape 2 — Compléter `src/tests/Feature/ArticleConsultationTest.php` :**
   Écrivez les tests pour la page d'accueil `/`, la page de détail `route('articles.show', $article->id)`, un brouillon (`404`) et un ID inconnu (`404`) (voir [ArticleConsultationTest.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/tests/Feature/ArticleConsultationTest.php)) :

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

    public function test_unpublished_article_returns_404(): void
    {
        $draft = Article::factory()->draft()->create();

        $this->get(route('articles.show', $draft->id))
            ->assertStatus(404);
    }
}
```

3. **Étape 3 — Exécuter toute la suite de tests du Sprint 1 :**

```powershell
php artisan test
```

## 5. Livrable attendu
- **Fichier créé :** `src/tests/Feature/ArticleConsultationTest.php`
- **Résultat vérifié :** `php artisan test` passe à 100 % au vert (`HelloWorldTest`, `ArticleServiceTest`, `ArticleConsultationTest`). Vous avez obtenu le résultat complet du Sprint 1.

## 6. Glossaire
- **`$this->get(...)` :** méthode PHPUnit/Laravel qui simule une requête HTTP `GET` sur une route.
- **`assertSee` / `assertDontSee` :** assertions qui vérifient qu'un texte est présent ou absent dans le HTML généré.
- **`assertStatus(404)` :** assertion qui vérifie le code de réponse HTTP retourné par l'application.
