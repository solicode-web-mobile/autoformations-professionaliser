---
layout: tuto
title: "Générer des articles avec ArticleFactory et ArticleSeeder"
sous_titre: "Peupler la base MySQL avec des données de test et vérifier dans Tinker"
slug: "factory-et-seeder-articles"
slug_domaine: "laravel"
slug_ua: "eloquent-migrations-seeder"
permalink: /tutos/factory-et-seeder-articles/
tuto_id: "T.321.123"
version: "normal"
ua: "UA.321.12"
type: "tuto-sequence"
etape: 1062
nav_order: 3
branche: "sprint1"
livrable_sprint: "src/database/seeders/ArticleSeeder.php"
---

## 1. Contexte & Objectif
Votre modèle `Article` fonctionne. Pour afficher des articles sur le site et écrire des tests automatisés plus tard, vous devez préparer une **Factory** (pour les tests) et un **Seeder** (pour peupler la base locale).

## 2. Fichiers de départ
- `src/app/Models/Article.php` (issu de `T.321.122`).
- `src/database/seeders/DatabaseSeeder.php` (à compléter pour appeler `ArticleSeeder`).

## 3. Notions Essentielles

### 3.1 Différence entre Factory et Seeder
- **Factory :** fabrique de fausses données générées automatiquement avec `fake()`, utilisée surtout dans les tests automatisés. Une méthode d'état (`state`) permet de créer une variante en une ligne.
- **Seeder :** script qui insère le jeu de données initial dans la base de développement. En utilisant `updateOrCreate(...)`, on peut relancer le Seeder sans créer de doublons.

```mermaid
flowchart LR
    F["Factory (fake() + state)"] --> T["Tests automatisés"]
    S["Seeder (updateOrCreate)"] --> D["Base de développement locale"]
```

**Exemple simplifié (Factory et Seeder pour un `Article` minimal) :**

```php
// Dans une Factory : état personnalisé pour un article brouillon
public function brouillon(): static
{
    return $this->state(fn () => ['publie' => false]);
}

// Dans un Seeder : insertion sans doublon sur le slug
Article::query()->updateOrCreate(
    ['slug' => 'premier-article'],
    ['titre' => 'Premier article du blog', 'publie' => true]
);
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `ArticleFactory` :**

```bash
php artisan make:factory ArticleFactory --model=Article
```

   Remplacez `src/database/factories/ArticleFactory.php` par :

```php
<?php

namespace Database\Factories;

use App\Models\Article;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Str;

/**
 * @extends Factory<Article>
 */
class ArticleFactory extends Factory
{
    public function definition(): array
    {
        $title = fake()->unique()->sentence(6);
        $content = implode("\n\n", fake()->paragraphs(5));

        return [
            'title' => $title,
            'slug' => Str::slug($title) . '-' . Str::lower(Str::random(4)),
            'excerpt' => fake()->paragraph(2),
            'content' => $content,
            'author_name' => fake()->name(),
            'reading_time' => max(1, (int) ceil(str_word_count($content) / 200)),
            'is_published' => true,
            'published_at' => now()->subDays(fake()->numberBetween(1, 30)),
        ];
    }

    public function draft(): static
    {
        return $this->state(fn (array $attributes) => [
            'is_published' => false,
            'published_at' => null,
        ]);
    }
}
```

2. **Étape 2 — Créer `ArticleSeeder` et l'appeler dans `DatabaseSeeder` :**

```bash
php artisan make:seeder ArticleSeeder
```

   Dans `src/database/seeders/ArticleSeeder.php`, insérez 5 articles publiés et 1 brouillon avec `Article::query()->updateOrCreate(['slug' => ...], $article)` (voir [ArticleSeeder.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/database/seeders/ArticleSeeder.php)), puis appelez `$this->call(ArticleSeeder::class);` dans `DatabaseSeeder.php`.

3. **Étape 3 — Exécuter le Seeder et vérifier en console :**

```bash
php artisan db:seed
php artisan tinker --execute="echo 'Total: ' . App\Models\Article::count() . ' | Publiés: ' . App\Models\Article::published()->count();"
```

## 5. Livrable attendu
- **Fichiers créés/modifiés :** `src/database/factories/ArticleFactory.php`, `src/database/seeders/ArticleSeeder.php`, `src/database/seeders/DatabaseSeeder.php`
- **Résultat vérifié :** la commande Tinker affiche `Total: 6 | Publiés: 5`.

## 6. Glossaire
- **Factory :** classe qui génère automatiquement de fausses données réalistes pour les tests automatisés.
- **Seeder :** script qui insère un jeu de données initiales dans la base de données locale.
- **State (`draft()`) :** variante d'une Factory qui modifie certains champs (par exemple pour créer un brouillon).
