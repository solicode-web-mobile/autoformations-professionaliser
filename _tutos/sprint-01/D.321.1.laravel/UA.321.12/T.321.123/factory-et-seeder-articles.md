---
layout: tuto
title: "Générer des articles avec ArticleFactory et ArticleSeeder"
sous_titre: "Remplir la base MySQL avec des données de test réalistes"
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
---

## 1. Contexte & Objectif
Votre modèle `Article` fonctionne. Pour afficher des articles sur le site et écrire des tests plus tard, vous devez remplir la table `articles` avec des données réalistes.

## 3. Notions Essentielles

### 2.1 Différence entre Factory et Seeder
- **Factory (`ArticleFactory`) :** fabrique de fausses données générées automatiquement avec `fake()`. On ajoute aussi une méthode `draft()` (`$this->state(...)`) pour créer facilement un brouillon.
- **Seeder (`ArticleSeeder`) :** script qui insère les données de démarrage dans la base locale (des articles réalistes + des brouillons).

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `ArticleFactory` :**

```powershell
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

```powershell
php artisan make:seeder ArticleSeeder
```

   Dans `src/database/seeders/ArticleSeeder.php`, insérez au moins 3 articles publiés et 1 brouillon (voir [ArticleSeeder.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/database/seeders/ArticleSeeder.php)), puis appelez `$this->call(ArticleSeeder::class);` dans `DatabaseSeeder.php`.

3. **Étape 3 — Exécuter le Seeder et tester en console :**

```powershell
php artisan db:seed
php artisan tinker --execute="echo 'Total: ' . App\Models\Article::count() . ' | Publiés: ' . App\Models\Article::published()->count();"
```

## 5. Livrable attendu
- **Fichiers créés :** `src/database/factories/ArticleFactory.php`, `src/database/seeders/ArticleSeeder.php`, `src/database/seeders/DatabaseSeeder.php`
- **Résultat vérifié :** la commande Tinker affiche les articles enregistrés et sépare bien le total des articles publiés.

## 6. Glossaire
- **Factory :** classe qui génère automatiquement de fausses données réalistes pour les tests ou le développement.
- **Seeder :** script qui insère un jeu de données initiales dans la base de données locale.
- **State (`draft()`) :** variante d'une Factory qui modifie certains champs (par exemple pour créer un brouillon).
