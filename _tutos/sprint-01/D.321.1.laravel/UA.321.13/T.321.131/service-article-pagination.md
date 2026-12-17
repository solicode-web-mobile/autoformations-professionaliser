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
livrable_sprint: "src/app/Services/ArticleService.php"
---

## 1. Contexte & Objectif
Dans le Sprint 1, vous avez choisi l'architecture **MVC + Couche Service**.
Vous allez créer `ArticleService` pour regrouper la lecture des articles et le calcul du temps de lecture, puis tester chaque méthode dans la console.

## 2. Fichiers de départ
- `docs/architecture/adr-01-consultation-article.md` (rôle de la couche Service métier).
- `src/app/Models/Article.php` (créé dans `T.321.122`).

## 3. Notions Essentielles

### 3.1 Pourquoi créer un Service métier ?
Dans MVC, un contrôleur doit rester court : il reçoit la demande HTTP et renvoie une vue.
La classe **Service métier** regroupe les règles métier et les appels aux modèles pour garder le contrôleur léger et facile à tester.

```mermaid
flowchart LR
    CTRL["Contrôleur mince"] --> SVC["Service métier (règles + requêtes)"]
    SVC --> MOD["Modèle Eloquent"]
```

### 3.2 Pagination et gestion d'absence sur un exemple simplifié (`LivreService`)
- **Pagination (`LengthAwarePaginator`) :** découpe une liste avec `paginate($perPage)` pour afficher quelques éléments par page (ex. 9 par page).
- **Élément absent (`ModelNotFoundException`) :** si une recherche ne trouve rien (ou trouve un élément non autorisé), le service lance explicitement une exception `ModelNotFoundException`.

```php
class LivreService
{
    public function listDisponibles(int $perPage = 9): LengthAwarePaginator
    {
        return Livre::query()->disponible()->paginate($perPage);
    }

    public function getDisponibleOrFail(int $id): Livre
    {
        $livre = Livre::query()->disponible()->find($id);

        if ($livre === null) {
            throw (new ModelNotFoundException())->setModel(Livre::class, [$id]);
        }

        return $livre;
    }
}
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/app/Services/ArticleService.php` :**
   Ajoutez les 3 méthodes (`listPublishedArticles(int $perPage = 9)`, `getPublishedArticleOrFail(int $id)` et `calculateReadingTime(string $content)` à 200 mots/min) :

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

```bash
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
- **Résultat vérifié :** les 3 appels dans Tinker retournent `5` articles publiés, le titre de l'article `1` et `1` minute de lecture.

## 6. Glossaire
- **Service métier :** classe PHP qui regroupe les règles métier et les requêtes vers les modèles, hors des contrôleurs.
- **Pagination (`LengthAwarePaginator`) :** découpage d'une longue liste d'éléments en plusieurs pages avec le nombre total de résultats.
- **`ModelNotFoundException` :** exception lancée par Laravel lorsqu'un enregistrement demandé n'existe pas ou n'est pas accessible.
