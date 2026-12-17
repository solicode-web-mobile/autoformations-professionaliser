---
layout: tuto
title: "Créer le modèle Category, relier Article (1:N) et peupler la base"
sous_titre: "Coder hasMany/belongsTo, CategoryFactory, CategorySeeder et tester les relations dans Tinker"
slug: "modele-category-relations-seeders"
slug_domaine: "laravel"
slug_ua: "migrations-relations-eloquent-categories"
permalink: /tutos/modele-category-relations-seeders/
tuto_id: "T.321.142"
version: "normal"
ua: "UA.321.14"
type: "tuto-sequence"
etape: 2081
nav_order: 2
branche: "sprint2"
livrable_sprint: "src/app/Models/Category.php"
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
Les tables `categories` et `articles` sont reliées dans MySQL.

Vous allez créer le modèle Eloquent `Category`, déclarer la relation **1:N** dans `Category` (`hasMany`) et `Article` (`belongsTo`), puis créer les Factories et Seeders afin de peupler `5` catégories et `6` articles prêts pour les services et vues du Sprint 2.

## 2. Fichiers de départ
- Les 2 migrations créées dans `T.321.141` (`create_categories_table` et `add_category_id_to_articles_table`).
- `src/app/Models/Article.php`, `src/database/factories/ArticleFactory.php` et `src/database/seeders/ArticleSeeder.php` (Sprint 1).

## 3. Notions Essentielles

### 3.1 Relations Eloquent `1:N` (`hasMany` et `belongsTo`)
Une relation **`1:N`** (*un à plusieurs*) lie un modèle parent (`Category`) à plusieurs modèles enfants (`Article`) :
- Côté parent, `hasMany()` permet de récupérer tous les articles d'une catégorie (`$category->articles`).
- Côté enfant, `belongsTo()` permet de retrouver la catégorie d'un article (`$article->category`).

**Exemple simplifié (Blog — relation entre `Category` et `Article`) :**

```php
// Dans Category.php
public function articles(): HasMany
{
    return $this->hasMany(Article::class);
}

// Dans Article.php
public function category(): BelongsTo
{
    return $this->belongsTo(Category::class);
}
```

### 3.2 Constante de modèle (`ALLOWED_COLORS`) et helper visuel
Placer une **constante** sur le modèle centralise la liste des valeurs autorisées (par exemple les couleurs d'un badge) entre la base, la validation et l'affichage Blade.

```php
public const ALLOWED_COLORS = [
    'indigo' => 'Indigo',
    'sky' => 'Ciel',
];
```

### 3.3 Méthode Eloquent `pluck()` et `Factory` liée
Quand on veut relier des articles seedés à des catégories déjà créées sans charger tous leurs champs, on utilise **`pluck('id', 'slug')`** :
- `Category::query()->pluck('id', 'slug')` retourne un tableau associatif simple `[ 'laravel' => 1, 'devops' => 5 ]`.
- Dans une Factory enfant, `'category_id' => Category::factory()` crée automatiquement une catégorie parent si aucune n'est fournie pendant un test.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/app/Models/Category.php` :** Générez le modèle avec sa factory et son seeder depuis `src/` :

```bash
php artisan make:model Category -f -s
```

Écrivez ensuite `src/app/Models/Category.php` :

```php
<?php

namespace App\Models;

use Database\Factories\CategoryFactory;
use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

#[Fillable([
    'name',
    'slug',
    'color',
    'description',
])]
class Category extends Model
{
    /** @use HasFactory<CategoryFactory> */
    use HasFactory;

    public const ALLOWED_COLORS = [
        'indigo' => 'Indigo',
        'emerald' => 'Émeraude',
        'amber' => 'Ambre',
        'sky' => 'Ciel',
        'purple' => 'Violet',
    ];

    private const BADGE_CLASSES = [
        'indigo' => 'bg-indigo-50 text-indigo-700 border-indigo-200',
        'emerald' => 'bg-emerald-50 text-emerald-700 border-emerald-200',
        'amber' => 'bg-amber-50 text-amber-700 border-amber-200',
        'sky' => 'bg-sky-50 text-sky-700 border-sky-200',
        'purple' => 'bg-purple-50 text-purple-700 border-purple-200',
    ];

    public function articles(): HasMany
    {
        return $this->hasMany(Article::class);
    }

    public function badgeClasses(): string
    {
        return self::BADGE_CLASSES[$this->color] ?? self::BADGE_CLASSES['indigo'];
    }
}
```

2. **Étape 2 — Mettre à jour `src/app/Models/Article.php` :** Ajoutez `'category_id'` dans `#[Fillable([...])]` et la relation `category(): BelongsTo` :

```php
// À ajouter en haut avec les imports
use Illuminate\Database\Eloquent\Relations\BelongsTo;

// À ajouter dans #[Fillable([...])]
'category_id',

// À ajouter dans la classe Article
public function category(): BelongsTo
{
    return $this->belongsTo(Category::class);
}
```

3. **Étape 3 — Compléter `CategoryFactory.php` et `ArticleFactory.php` :** Dans `src/database/factories/CategoryFactory.php`, générez un nom unique, un slug, une couleur parmi `Category::ALLOWED_COLORS` et une description. Dans `src/database/factories/ArticleFactory.php`, ajoutez `'category_id' => Category::factory()` dans `definition()`.
4. **Étape 4 — Compléter `CategorySeeder.php`, `ArticleSeeder.php` et `DatabaseSeeder.php` :**
   - Dans `CategorySeeder.php`, insérez les `5` catégories (`Laravel`, `Entretiens`, `Architecture`, `Carrière`, `DevOps`) avec `Category::query()->updateOrCreate(['slug' => $category['slug']], $category)`.
   - Dans `ArticleSeeder.php`, récupérez `$categoriesBySlug = Category::query()->pluck('id', 'slug');`, associez chaque article de démonstration (sauf `DevOps`, qui reste à `0` article pour tester l'état vide), puis créez les `6` articles.
   - Dans `DatabaseSeeder.php`, appelez `CategorySeeder::class` **avant** `ArticleSeeder::class`.
5. **Étape 5 — Peupler la base et vérifier immédiatement dans Tinker :** Exécutez la réinitialisation avec seeders, puis testez les deux sens de la relation dans `php artisan tinker` :

```bash
php artisan migrate:fresh --seed
php artisan tinker
```

Dans la console Tinker, exécutez ces commandes de vérification :

```php
\App\Models\Category::count();
// Résultat attendu : 5

$art = \App\Models\Article::first();
$art->category->name;
// Résultat attendu : "Entretiens"

$arch = \App\Models\Category::where('slug', 'architecture')->first();
$arch->articles->count();
// Résultat attendu : 2
```

## 5. Livrable attendu
- **Fichiers créés ou mis à jour :**
  - `src/app/Models/Category.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/app/Models/Category.php))
  - `src/app/Models/Article.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/app/Models/Article.php))
  - `src/database/factories/CategoryFactory.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/database/factories/CategoryFactory.php))
  - `src/database/factories/ArticleFactory.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/database/factories/ArticleFactory.php))
  - `src/database/seeders/CategorySeeder.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/database/seeders/CategorySeeder.php))
  - `src/database/seeders/ArticleSeeder.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/database/seeders/ArticleSeeder.php))
  - `src/database/seeders/DatabaseSeeder.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/database/seeders/DatabaseSeeder.php))

## 6. Glossaire
- **`hasMany` :** Méthode Eloquent indiquant qu'un modèle parent possède plusieurs modèles enfants.
- **`belongsTo` :** Méthode Eloquent indiquant qu'un modèle enfant appartient à un modèle parent.
- **`ALLOWED_COLORS` :** Constante du modèle listant les codes couleurs officiels autorisés.
- **`pluck()` :** Méthode Eloquent extrayant une colonne clé et une colonne valeur en tableau associatif sans charger tout le modèle.
