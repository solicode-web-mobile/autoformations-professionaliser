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
livrable_sprint: "src/app/Models/Article.php"
---

## 1. Contexte & Objectif
La table `articles` existe maintenant dans MySQL. Vous allez créer le modèle PHP `Article` pour lire et enregistrer des articles sans écrire de SQL à la main, puis le tester dans la console.

## 2. Fichiers de départ
- La table `articles` créée par votre migration dans `T.321.121`.

## 3. Notions Essentielles

### 3.1 Qu'est-ce qu'un ORM (*Object-Relational Mapping*) ?
Un **ORM** fait le pont entre les tables d'une base de données relationnelle et des objets PHP :
- chaque table correspond à une classe PHP (ex. table `articles` ➔ classe `Article`),
- chaque ligne de la table devient un objet PHP que l'on lit ou modifie directement.
Dans Laravel, l'ORM intégré s'appelle **Eloquent**.

```mermaid
flowchart LR
    DB[("Base MySQL (tables)")] <--> ORM["ORM Eloquent"]
    ORM <--> PHP["Code PHP (Objets Modèles)"]
```

### 3.2 `#[Fillable]`, `casts()` et Scope local sur un `Article` simplifié
Pour sécuriser et simplifier un modèle `Article` *(exemple minimal à 2 champs)*, on utilise trois mécanismes :
- **`#[Fillable([...])]` :** liste blanche des colonnes autorisées lors d'une création en masse (`Article::create([...])`).
- **`casts()` :** convertit automatiquement les colonnes vers le bon type PHP (ex. `publie` devient `boolean`, `publie_le` devient une date `datetime`).
- **Scope local (`scopePublie`) :** filtre réutilisable pour écrire `Article::publie()->get()` au lieu de répéter `where(...)` partout.

```php
#[Fillable(['titre', 'publie'])]
class Article extends Model
{
    protected function casts(): array
    {
        return ['publie' => 'boolean'];
    }

    public function scopePublie(Builder $query): Builder
    {
        return $query->where('publie', true);
    }
}
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Générer le modèle `Article` :**

```bash
php artisan make:model Article
```

2. **Étape 2 — Compléter `src/app/Models/Article.php` :**
   Ajoutez `#[Fillable]`, `casts()`, `scopePublished()` *(le trait `HasFactory` prépare aussi l'utilisation de la Factory dans le tutoriel suivant `T.321.123`)* :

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

```bash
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
