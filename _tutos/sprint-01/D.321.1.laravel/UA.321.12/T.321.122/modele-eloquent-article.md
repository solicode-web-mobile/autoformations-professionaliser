---
layout: tuto
title: "Créer le modèle Eloquent Article (ORM, Fillable, Casts, Scope)"
sous_titre: "Manipuler la table articles en PHP avec Eloquent et filtrer les articles publiés"
slug: "modele-eloquent-article"
slug_domaine: "laravel"
slug_ua: "eloquent-migrations-seeder"
permalink: /tutos/modele-eloquent-article/
tuto_id: "T.321.122"
version: "normal"
ua: "UA.321.12"
type: "tuto-sequence"
etape: 1061
nav_order: 2
branche: "sprint1"
---

## 1. Contexte & Objectif
La table `articles` existe maintenant dans MySQL. Vous allez créer le modèle PHP `Article` pour lire et enregistrer des articles sans écrire de SQL à la main, puis le tester dans la console.

## 3. Notions Essentielles

### 2.1 Qu'est-ce qu'un ORM (*Object-Relational Mapping*) ?
Un **ORM** fait le pont entre votre base de données relationnelle (MySQL) et vos objets PHP.
- Chaque table devient une classe PHP (ex. `articles` ➔ `Article`).
- Chaque ligne de la table devient un objet PHP.
- Dans Laravel, l'ORM s'appelle **Eloquent**.

### 2.2 `#[Fillable]`, `casts()` et `scopePublished()`
- **`#[Fillable([...])]` (Mass Assignment) :** liste les colonnes autorisées lors d'un `Article::create([...])`. Cela protège l'application contre les modifications non voulues.
- **`casts()` :** convertit automatiquement les données lues depuis MySQL (`is_published` devient un `boolean`, `published_at` devient un objet date `datetime`, `reading_time` devient un `integer`).
- **`scopePublished(Builder $query)` :** filtre réutilisable qui garde uniquement les articles publiés (`is_published = true`, `published_at` non nul et déjà atteint).

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Générer le modèle `Article` :**

```powershell
php artisan make:model Article
```

2. **Étape 2 — Compléter `src/app/Models/Article.php` :**

```php
<?php

namespace App\Models;

use Database\Factories\ArticleFactory;
use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

#[Fillable([
    'title',
    'slug',
    'excerpt',
    'content',
    'author_name',
    'reading_time',
    'is_published',
    'published_at',
])]
class Article extends Model
{
    /** @use HasFactory<ArticleFactory> */
    use HasFactory;

    protected function casts(): array
    {
        return [
            'is_published' => 'boolean',
            'published_at' => 'datetime',
            'reading_time' => 'integer',
        ];
    }

    public function scopePublished(Builder $query): Builder
    {
        return $query->where('is_published', true)
            ->whereNotNull('published_at')
            ->where('published_at', '<=', now());
    }
}
```

3. **Étape 3 — Tester le modèle dans la console (`php artisan tinker`) :**
   Ouvrez Tinker pour vérifier que votre modèle crée et filtre un article :

```powershell
php artisan tinker
```
   Dans la console Tinker, tapez :

```php
$a = App\Models\Article::create([
    'title' => 'Test Tinker',
    'slug' => 'test-tinker',
    'excerpt' => 'Résumé court',
    'content' => 'Contenu de test',
    'author_name' => 'Youssef',
    'reading_time' => 1,
    'is_published' => true,
    'published_at' => now(),
]);
App\Models\Article::published()->count();
$a->delete();
exit
```

## 5. Livrable attendu
- **Fichier créé :** `src/app/Models/Article.php`
- **Résultat vérifié :** `Article::published()->count()` retourne `1` dans Tinker avant suppression de la ligne de test.

## 6. Glossaire
- **ORM (*Object-Relational Mapping*) :** outil qui relie les tables d'une base de données aux classes PHP pour manipuler les données comme des objets.
- **Eloquent :** l'ORM intégré à Laravel.
- **`#[Fillable]` :** attribut qui définit la liste des colonnes autorisées lors d'une insertion ou mise à jour en masse.
- **Scope (`scopePublished`) :** filtre réutilisable défini sur un modèle Eloquent.
