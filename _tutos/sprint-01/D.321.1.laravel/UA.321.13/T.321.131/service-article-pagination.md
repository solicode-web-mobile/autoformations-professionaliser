---
layout: tuto
title: "Créer ArticleService (logique métier et pagination)"
sous_titre: "Séparer les requêtes Eloquent des contrôleurs et tester le service dans Tinker"
slug: "service-article-pagination"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/service-article-pagination/
tuto_id: "T.321.131"
version: "normal"
ua: "UA.321.13"
type: "tuto-sequence"
etape: 1080
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Objectif
Dans le Sprint 1, vous avez choisi une architecture en 2 couches : **Contrôleur léger ➔ Service métier**.
Vous allez créer `ArticleService` pour regrouper la lecture des articles et le calcul du temps de lecture, puis tester chaque méthode dans la console.

## 3. Notions Essentielles

### 2.1 Pourquoi créer un Service ?
Un contrôleur doit rester court : il reçoit la demande HTTP et affiche la vue.
La classe **Service** (`app/Services/ArticleService.php`) contient les règles métier et les appels au modèle `Article`.

### 2.2 Les 3 méthodes de `ArticleService`
- **`listPublishedArticles(int $perPage = 9)` :** utilise `Article::query()->published()->latest('published_at')->paginate($perPage)`. Elle retourne un objet `LengthAwarePaginator` qui découpe la liste en pages (9 articles par page).
- **`getPublishedArticleOrFail(int $id)` :** cherche un article publié avec `find($id)`. S'il est absent ou brouillon, elle lance une erreur `ModelNotFoundException`.
- **`calculateReadingTime(string $content)` :** retire les balises HTML (`strip_tags`), compte les mots (`str_word_count`) et divise par 200 mots par minute (`max(1, ...)`).

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/app/Services/ArticleService.php` :**

```php
<?php

namespace App\Services;

use App\Models\Article;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Database\Eloquent\ModelNotFoundException;

class ArticleService
{
    public function listPublishedArticles(int $perPage = 9): LengthAwarePaginator
    {
        return Article::query()
            ->published()
            ->latest('published_at')
            ->paginate($perPage);
    }

    public function getPublishedArticleOrFail(int $id): Article
    {
        $article = Article::query()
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

2. **Étape 2 — Tester `ArticleService` dans la console (`php artisan tinker`) :**
   Vérifiez les 3 méthodes directement dans Tinker avant de créer les contrôleurs :

```powershell
php artisan tinker
```
   Dans Tinker, exécutez :

```php
$service = app(App\Services\ArticleService::class);
$service->listPublishedArticles(9)->count();
$service->getPublishedArticleOrFail(1)->title;
$service->calculateReadingTime('Un texte court de test');
exit
```

## 5. Livrable attendu
- **Fichier créé :** `src/app/Services/ArticleService.php`
- **Résultat vérifié :** les 3 appels dans Tinker retournent le nombre d'articles publiés, le titre de l'article `1` et `1` minute de lecture.

## 6. Glossaire
- **Service métier :** classe PHP qui regroupe les règles métier et les requêtes vers les modèles, hors des contrôleurs.
- **Pagination (`LengthAwarePaginator`) :** découpage d'une longue liste d'éléments en plusieurs pages avec le nombre total de résultats.
- **`ModelNotFoundException` :** exception lancée par Laravel lorsqu'un enregistrement demandé n'existe pas.
