---
layout: tuto
title: "Mettre à jour home.blade.php (Carrousel, filtres, état vide) et show.blade.php"
sous_titre: "Afficher le carrousel Preline UI, la barre de filtres par catégorie, l'état vide et le badge catégorie"
slug: "vues-accueil-carrousel-et-filtres"
slug_domaine: "laravel"
slug_ua: "crud-categories-filtrage-preline"
permalink: /tutos/vues-accueil-carrousel-et-filtres/
tuto_id: "T.321.154"
version: "normal"
ua: "UA.321.15"
type: "tuto-sequence"
etape: 2103
nav_order: 4
branche: "sprint2"
livrable_sprint: "src/resources/views/home.blade.php"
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
Le back-end fournit maintenant `$featuredArticles`, `$categories`, `$articles` et `$activeCategorySlug`.

Vous allez intégrer dans `home.blade.php` le carrousel Preline UI des 3 derniers articles, la barre de filtres par catégorie, le panneau d'état vide, et afficher le badge de catégorie cliquable sur `articles/show.blade.php`.

## 2. Fichiers de départ
- `docs/conception/maquettes-iteration-2/sprint-2-accueil.html` *(maquette validée au début du Sprint 2)*.
- `src/resources/views/home.blade.php` et `src/resources/views/articles/show.blade.php` (Sprint 1).

## 3. Notions Essentielles

### 3.1 Carrousel Preline UI (`hs-carousel`)
Preline UI fournit un composant carrousel léger piloté uniquement par des attributs HTML et ses classes CSS (`data-hs-carousel`, `hs-carousel-body`, `hs-carousel-slide`, `hs-carousel-prev`, `hs-carousel-next`), déjà initialisé par le JavaScript du projet.

### 3.2 Lien de filtre GET `route('home', ['category' => ...])` et état actif
Passer un tableau en 2e argument de `route()` ajoute automatiquement un paramètre d'URL (`/?category=laravel`). On compare ensuite `$activeCategorySlug` pour appliquer le style actif au bouton choisi :

```blade
<a href="{{ route('home', ['category' => $category->slug]) }}"
   class="{{ $activeCategorySlug === $category->slug ? 'bg-indigo-600 text-white' : 'bg-white text-slate-700' }}">
    {{ $category->name }} ({{ $category->articles_count }})
</a>
```

### 3.3 Opérateur null-safe (`?->`) et état vide
Un article pourrait ne pas avoir de catégorie (`category_id` est nullable). Pour éviter une erreur si `$article->category` vaut `null`, on utilise l'opérateur **`?->`** (`$article->category?->badgeClasses()`). Si la liste filtrée est vide (`$articles->isEmpty()`), on affiche un message clair avec un bouton de retour vers `route('home')`.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter le carrousel et la barre de filtres dans `src/resources/views/home.blade.php` :** Remplacez le contenu de `src/resources/views/home.blade.php` en intégrant :
   - Le carrousel Preline UI sur `$featuredArticles` (avec boutons `Précédent` et `Suivant`).
   - La barre de filtres (`Tous` + chaque `$category` avec `{{ $category->articles_count }}` et mise en surbrillance de `$activeCategorySlug`).
   - L'état vide (`@if($articles->isEmpty())`) affichant *« Aucun article publié dans cette catégorie pour le moment. »* et le bouton *« Voir tous les articles »* si un filtre est actif.
   - Le badge coloré sur chaque carte (`$article->category?->badgeClasses()`).

```blade
@extends('layouts.app')

@section('title', 'Accueil — Blog des Lauréats')

@section('content')
<section class="bg-white border-b border-slate-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 lg:py-14">
        <span class="inline-flex items-center gap-1.5 py-1 px-3 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
            Communauté Solicode Tanger
        </span>
        <h1 class="mt-4 text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
            Les retours d'expérience de nos lauréats en entreprise
        </h1>
        <p class="mt-3 text-base text-slate-600 max-w-2xl">
            Découvrez des conseils concrets sur les entretiens techniques, l'architecture Laravel et l'insertion professionnelle.
        </p>

        @if($featuredArticles->isNotEmpty())
            <div data-hs-carousel='{"loadingClasses": "opacity-0", "isAutoPlay": false}' class="relative mt-8">
                <div class="flex items-center justify-between gap-4 mb-3">
                    <h2 class="text-sm font-bold uppercase tracking-wider text-indigo-600">
                        À la une — Derniers articles publiés
                    </h2>
                    @if($featuredArticles->count() > 1)
                        <div class="flex items-center gap-2">
                            <button type="button" class="hs-carousel-prev px-3 py-1.5 rounded-lg border border-slate-200 bg-white text-xs font-semibold text-slate-700 hover:bg-slate-50 transition">
                                &larr; Précédent
                            </button>
                            <button type="button" class="hs-carousel-next px-3 py-1.5 rounded-lg border border-slate-200 bg-white text-xs font-semibold text-slate-700 hover:bg-slate-50 transition">
                                Suivant &rarr;
                            </button>
                        </div>
                    @endif
                </div>

                <div class="hs-carousel relative overflow-hidden w-full rounded-2xl border border-indigo-100 bg-gradient-to-br from-indigo-50/70 via-white to-slate-50">
                    <div class="hs-carousel-body flex flex-nowrap transition-transform duration-500">
                        @foreach($featuredArticles as $featured)
                            <div class="hs-carousel-slide w-full shrink-0 p-6 sm:p-8">
                                <div class="flex flex-wrap items-center gap-3 text-xs text-slate-500">
                                    @if($featured->category)
                                        <span class="inline-flex items-center px-2.5 py-0.5 font-semibold rounded-full border {{ $featured->category->badgeClasses() }}">
                                            {{ $featured->category->name }}
                                        </span>
                                    @endif
                                    <span>{{ $featured->reading_time }} min de lecture</span>
                                    <span>&bull;</span>
                                    <span>{{ $featured->published_at?->format('d/m/Y') }}</span>
                                </div>

                                <h3 class="mt-3 text-xl sm:text-2xl font-bold text-slate-900">
                                    <a href="{{ route('articles.show', $featured->id) }}" class="hover:text-indigo-600 transition">
                                        {{ $featured->title }}
                                    </a>
                                </h3>

                                <p class="mt-2 text-sm text-slate-600 max-w-3xl">
                                    {{ $featured->excerpt }}
                                </p>

                                <div class="mt-4 flex flex-wrap items-center justify-between gap-4 text-xs">
                                    <span class="font-semibold text-slate-800">Par {{ $featured->author_name }}</span>
                                    <a href="{{ route('articles.show', $featured->id) }}" class="inline-flex items-center gap-1 font-semibold text-indigo-600 hover:text-indigo-700">
                                        Lire l'article &rarr;
                                    </a>
                                </div>
                            </div>
                        @endforeach
                    </div>
                </div>
            </div>
        @endif
    </div>
</section>

<section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
    <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
        <h2 class="text-2xl font-bold text-slate-900">Tous les articles</h2>
        <span class="text-sm text-slate-500">{{ $articles->total() }} article(s)</span>
    </div>

    @if($categories->isNotEmpty())
        <div class="flex flex-wrap items-center gap-2 mb-8" aria-label="Filtrer par catégorie">
            <a href="{{ route('home') }}"
               class="px-3.5 py-1.5 rounded-full text-xs font-semibold border transition {{ $activeCategorySlug === null ? 'bg-indigo-600 text-white border-indigo-600' : 'bg-white text-slate-700 border-slate-200 hover:bg-slate-50' }}">
                Tous
            </a>
            @foreach($categories as $category)
                <a href="{{ route('home', ['category' => $category->slug]) }}"
                   class="px-3.5 py-1.5 rounded-full text-xs font-semibold border transition {{ $activeCategorySlug === $category->slug ? 'bg-indigo-600 text-white border-indigo-600' : 'bg-white text-slate-700 border-slate-200 hover:bg-slate-50' }}">
                    {{ $category->name }} ({{ $category->articles_count }})
                </a>
            @endforeach
        </div>
    @endif

    @if($articles->isEmpty())
        <div class="bg-white border border-slate-200 rounded-xl p-10 text-center space-y-4">
            <p class="text-slate-700 font-medium">
                @if($activeCategorySlug !== null)
                    Aucun article publié dans cette catégorie pour le moment.
                @else
                    Aucun article publié pour le moment.
                @endif
            </p>
            @if($activeCategorySlug !== null)
                <a href="{{ route('home') }}" class="inline-flex items-center px-4 py-2 rounded-lg bg-indigo-600 text-white text-xs font-semibold hover:bg-indigo-700 transition">
                    Voir tous les articles
                </a>
            @endif
        </div>
    @else
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            @foreach($articles as $article)
                <article class="flex flex-col bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md hover:-translate-y-0.5 transition duration-200">
                    <div class="p-6 flex-1 flex flex-col">
                        <div class="flex items-center justify-between gap-2 text-xs text-slate-500">
                            @if($article->category)
                                <span class="inline-flex items-center px-2.5 py-0.5 font-semibold rounded-full border {{ $article->category->badgeClasses() }}">
                                    {{ $article->category->name }}
                                </span>
                            @else
                                <span class="inline-flex items-center px-2.5 py-0.5 font-semibold rounded-full bg-slate-100 text-slate-700 border border-slate-200">
                                    Général
                                </span>
                            @endif
                            <span>{{ $article->reading_time }} min de lecture</span>
                        </div>

                        <h3 class="mt-3 text-lg font-bold text-slate-900 hover:text-indigo-600 transition">
                            <a href="{{ route('articles.show', $article->id) }}">
                                {{ $article->title }}
                            </a>
                        </h3>

                        <p class="mt-2 text-sm text-slate-600 flex-1 line-clamp-3">
                            {{ $article->excerpt }}
                        </p>

                        <div class="pt-4 mt-5 border-t border-slate-100 flex items-center justify-between text-xs">
                            <div>
                                <p class="font-semibold text-slate-900">{{ $article->author_name }}</p>
                                <p class="text-slate-400">{{ $article->published_at?->format('d/m/Y') }}</p>
                            </div>
                            <a href="{{ route('articles.show', $article->id) }}" class="font-semibold text-indigo-600 hover:text-indigo-700">
                                Lire &rarr;
                            </a>
                        </div>
                    </div>
                </article>
            @endforeach
        </div>

        <div class="mt-8">
            {{ $articles->links() }}
        </div>
    @endif
</section>
@endsection
```

2. **Étape 2 — Afficher le badge de catégorie cliquable dans `src/resources/views/articles/show.blade.php` :** En haut de la fiche détail, remplacez le badge statique par :

```blade
@if($article->category)
    <a href="{{ route('home', ['category' => $article->category->slug]) }}"
       class="inline-flex items-center px-2.5 py-0.5 font-semibold rounded-full border {{ $article->category->badgeClasses() }}">
        {{ $article->category->name }}
    </a>
@else
    <span class="inline-flex items-center px-2.5 py-0.5 font-semibold rounded-full bg-indigo-50 text-indigo-700 border border-indigo-200">
        Article publié
    </span>
@endif
```

3. **Étape 3 — Compiler les assets et vérifier immédiatement dans le navigateur :**

```bash
npm run build
php artisan serve
```

Testez les URLs suivantes (en desktop et mobile `375px`) :
- `http://127.0.0.1:8000/` (carrousel des 3 articles récents, bouton *Suivant*, filtres visibles).
- `http://127.0.0.1:8000/?category=architecture` (`2` articles affichés, badge surligné).
- `http://127.0.0.1:8000/?category=devops` (état vide et bouton *Voir tous les articles*).

## 5. Livrable attendu
- **Fichiers mis à jour :**
  - `src/resources/views/home.blade.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/resources/views/home.blade.php))
  - `src/resources/views/articles/show.blade.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/resources/views/articles/show.blade.php))

## 6. Glossaire
- **Carrousel Preline UI (`hs-carousel`) :** Composant d'interface permettant de faire défiler plusieurs cartes horizontalement.
- **Query string `route('home', ['category' => ...])` :** Construction propre d'une URL contenant un paramètre de filtre.
- **Opérateur null-safe (`?->`) :** Opérateur PHP évitant une erreur lorsqu'une relation ou propriété vaut `null`.
