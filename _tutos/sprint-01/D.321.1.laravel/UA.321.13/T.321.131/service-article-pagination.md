---
layout: tuto
title: "Créer ArticleService (Eloquent, query() et lecture des articles)"
sous_titre: "Comprendre Eloquent, query(), isoler les requêtes sans pagination et tester dans Tinker"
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
Vous allez comprendre comment **Eloquent** exécute des requêtes avec `query()`, puis créer une première version simple de `ArticleService` (sans pagination pour le moment) et la tester dans Tinker *(la pagination sera ajoutée à la fin dans `T.321.136`)*.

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

### 3.2 Comment fonctionne Eloquent et à quoi sert `Article::query()` (`query()`) ?
**Eloquent** transforme vos appels de méthodes PHP en requêtes SQL préparées (sécurisées contre les injections SQL), exécute le SQL dans MySQL et vous renvoie des objets PHP.

Pour construire une requête étape par étape sur une version simplifiée d'`ArticleService`, on utilise **`Article::query()`** :
- **`Article::query()` :** démarre un **constructeur de requête** (*Query Builder*) vide et propre sur la table du modèle `Article`. On peut ainsi enchaîner plusieurs filtres proprement.
- **`->publie()` :** applique le scope local `scopePublie()` défini sur le modèle.
- **`->latest('publie_le')` :** trie les résultats du plus récent au plus ancien (`ORDER BY publie_le DESC`).
- **`->get()` :** exécute enfin la requête SQL et retourne une **`Collection`** (liste) d'objets `Article`.
- **`->find($id)` :** exécute la requête pour **une seule ligne** par son `id` (retourne l'objet `Article`, ou `null` si absent).
- **`ModelNotFoundException` :** si l'objet est `null` ou non publié, le service lance cette exception pour signaler l'absence.

```php
class ArticleService
{
    public function listPublies(): Collection
    {
        return Article::query()
            ->publie()
            ->latest('publie_le')
            ->get();
    }

    public function getPublieOrFail(int $id): Article
    {
        $article = Article::query()
            ->publie()
            ->find($id);

        if ($article === null) {
            throw (new ModelNotFoundException())->setModel(Article::class, [$id]);
        }

        return $article;
    }
}
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/app/Services/ArticleService.php` :**
   Ajoutez les 3 méthodes (`listPublishedArticles()`, `getPublishedArticleOrFail(int $id)` et `calculateReadingTime(string $content)` à 200 mots/min) :

```php
<?php

namespace App\Services;

use App\Models\Article;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Database\Eloquent\ModelNotFoundException;

class ArticleService
{
    public function listPublishedArticles(): Collection
    {
        return Article::query()
            ->published()
            ->latest('published_at')
            ->get();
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
$service->listPublishedArticles()->count();
$service->getPublishedArticleOrFail(1)->title;
$service->calculateReadingTime('Un texte court de test');
exit
```

## 5. Livrable attendu
- **Fichier créé :** `src/app/Services/ArticleService.php`
- **Résultat vérifié :** les 3 appels dans Tinker retournent `5` articles publiés, le titre de l'article `1` et `1` minute de lecture.

## 6. Glossaire
- **Service métier :** classe PHP qui regroupe les règles métier et les requêtes vers les modèles, hors des contrôleurs.
- **Query Builder (`query()`) :** constructeur Eloquent qui permet d'enchaîner des filtres et des tris avant d'exécuter la requête SQL.
- **Collection Eloquent :** liste d'objets modèles retournée par `get()`.
- **`ModelNotFoundException` :** exception lancée par Laravel lorsqu'un enregistrement demandé n'existe pas ou n'est pas accessible.
