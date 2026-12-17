---
layout: tuto
title: "Créer la page d'accueil avec @forelse et route()"
sous_titre: "Afficher la grille d'articles sur / (sans pagination) et tester dans le navigateur"
slug: "page-accueil-forelse-route"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/page-accueil-forelse-route/
tuto_id: "T.321.134"
version: "normal"
ua: "UA.321.13"
type: "tuto-sequence"
etape: 1083
nav_order: 4
branche: "sprint1"
livrable_sprint: "src/resources/views/home.blade.php"
---

## 1. Contexte & Objectif
Le layout maître `layouts/app.blade.php` est prêt (`T.321.133`). Vous allez maintenant créer la page d'accueil `home.blade.php` pour afficher la liste des articles publiés *(sans pagination pour l'instant ; elle sera ajoutée dans `T.321.136`)*.

## 2. Fichiers de départ
- `src/resources/views/layouts/app.blade.php` (créé dans `T.321.133`).
- `src/app/Http/Controllers/HomeController.php` (créé dans `T.321.132`).

## 3. Notions Essentielles

### 3.1 Boucle `@forelse / @empty` et `route()` sur un exemple simplifié du Blog
Souvent, une liste d'articles peut être **vide** (aucun résultat en base).
En Blade, **`@forelse ... @empty ... @endforelse`** combine une boucle `@foreach` et une condition `@if ($liste->isEmpty())` en un seul bloc lisible :

```html
{% raw %}
<section>
    @forelse ($listeArticles as $art)
        <article>
            <h2>{{ $art->titre }}</h2>
            <p>Auteur : {{ $art->auteur }}</p>
            <a href="{{ route('articles.detail', $art->id) }}">
                Lire l'article
            </a>
        </article>
    @empty
        <p>Aucun article disponible pour le moment.</p>
    @endforelse
</section>
{% endraw %}
```

Explication ligne par ligne :
- **`@forelse ($listeArticles as $art)` :** si `$listeArticles` contient des éléments, répète le bloc `<article>...</article>` pour chaque `$art`.
- **`{% raw %}{{ route('articles.detail', $art->id) }}{% endraw %}` :** cherche la route nommée `articles.detail` (déclarée sur `/articles/{id}`), remplace `{id}` par `$art->id` (ex. `5`) et génère l'URL `/articles/5`.
- **`@empty` :** s'affiche uniquement lorsque la liste `$listeArticles` est vide.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/resources/views/home.blade.php` (sans pagination) :**
   Héritez du layout avec `@extends('layouts.app')` et `@section('content')`, puis affichez chaque carte d'article avec `@forelse ($articles as $article)` et son lien `{% raw %}{{ route('articles.show', $article->id) }}{% endraw %}` *(sans pagination à cette étape)*. Référence : [home.blade.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/resources/views/home.blade.php).
2. **Étape 2 — Compiler les styles et lancer le serveur :**

```bash
npm run build
php artisan serve
```

3. **Étape 3 — Tester dans le navigateur :**
   Ouvrez `http://127.0.0.1:8000/` : la page affiche l'en-tête du layout, l'icône `BL` dans l'onglet et la grille des 5 articles publiés (sans le brouillon).

## 5. Livrable attendu
- **Fichier créé :** `src/resources/views/home.blade.php`
- **Résultat vérifié :** `http://127.0.0.1:8000/` affiche les 5 articles publiés avec un lien valide vers chaque article et masque le brouillon.

## 6. Glossaire
- **Directive `@forelse` :** boucle Blade qui parcourt une liste et affiche automatiquement le bloc `@empty` si elle est vide.
- **Helper `route()` :** fonction Laravel qui génère une URL à partir du nom d'une route et de ses paramètres.
