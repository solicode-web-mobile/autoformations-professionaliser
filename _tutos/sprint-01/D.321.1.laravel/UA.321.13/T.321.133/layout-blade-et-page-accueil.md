---
layout: tuto
title: "Créer le layout maître app.blade.php et la page d'accueil"
sous_titre: "Partager la structure HTML avec @extends/@yield et afficher la liste paginée sur /"
slug: "layout-blade-et-page-accueil"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/layout-blade-et-page-accueil/
tuto_id: "T.321.133"
version: "normal"
ua: "UA.321.13"
type: "tuto-sequence"
etape: 1082
nav_order: 3
branche: "sprint1"
livrable_sprint: "src/resources/views/home.blade.php"
---

## 1. Contexte & Objectif
Les contrôleurs appellent les vues `home` et `articles.show`. Vous allez d'abord comprendre ce que sont **Blade** et un **Layout**, puis ajouter l'icône du site, créer le layout maître (`layouts/app.blade.php`) et la page d'accueil (`home.blade.php`).

## 2. Fichiers de départ
- `docs/conception/maquettes/index.html` et `docs/conception/ui-kit.md` (design de référence du Sprint 0).
- `src/app/Http/Controllers/HomeController.php` (créé dans `T.321.132`).

## 3. Notions Essentielles

### 3.1 C'est quoi Blade et pourquoi l'utiliser ?
**Blade** est le moteur de gabarits (vues) intégré à Laravel.
Sans Blade, il faut mélanger des balises `<?php echo ...; ?>` et des boucles `<?php foreach (...) { ?>` au milieu du HTML, ce qui rend la page difficile à lire.
Avec Blade :
- on écrit `{% raw %}{{ $titre }}{% endraw %}` pour afficher une variable simplement et en sécurité,
- on utilise des directives claires qui commencent par `@` (`@if`, `@forelse`, `@extends`),
- Laravel compile ensuite ces vues en PHP rapide en arrière-plan.

### 3.2 C'est quoi un Layout et pourquoi l'utiliser ?
Un **Layout** (*gabarit maître*) est une page HTML commune qui contient les zones partagées par tout le site : `<head>`, menu de navigation et pied de page.
- **Pourquoi l'utiliser ?** Pour éviter de copier-coller le même en-tête et le même pied de page dans chaque vue. Si vous changez le menu, vous le modifiez **à un seul endroit**.
- Dans le layout, `@yield('content')` réserve une zone vide.
- Dans chaque page enfant, `@extends('layouts.app')` et `@section('content')` remplissent cette zone.

```mermaid
flowchart LR
    LAY["Layout maître : en-tête + @yield('content') + pied de page"] --> V1["Vue Accueil (@extends + @section)"]
    LAY --> V2["Vue Détail (@extends + @section)"]
```

### 3.3 Directives `@forelse`, `route()` et pagination sur un exemple simplifié
Sur un exemple de liste `$livres` :
- **`@forelse ($livres as $livre) ... @empty ... @endforelse` :** affiche chaque carte et prévoit un message clair si la liste est vide.
- **`{% raw %}{{ route('livres.show', $livre->id) }}{% endraw %}` :** génère l'URL à partir du nom de la route.
- **`{% raw %}{{ $livres->links() }}{% endraw %}` :** affiche automatiquement les boutons *Précédent / Suivant*.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter l'icône du site `src/public/favicon.svg` :**

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
  <rect width="64" height="64" rx="14" fill="#4f46e5"/>
  <text x="50%" y="54%" dominant-baseline="middle" text-anchor="middle" fill="#ffffff" font-family="system-ui, -apple-system, sans-serif" font-size="28" font-weight="800">BL</text>
</svg>
```

2. **Étape 2 — Créer `src/resources/views/layouts/app.blade.php` :**

```html
{% raw %}
<!DOCTYPE html>
<html lang="fr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title', 'Blog des Lauréats — Solicode Tanger')</title>
    <link rel="icon" type="image/svg+xml" href="{{ asset('favicon.svg') }}">
    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
<body class="bg-slate-50 text-slate-900 font-sans antialiased min-h-screen flex flex-col">
    <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/95 backdrop-blur-md">
        <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
            <a href="{{ route('home') }}" class="flex items-center gap-3 font-bold text-slate-900 hover:text-indigo-600 transition">
                <span class="inline-flex items-center justify-center w-9 h-9 rounded-lg bg-indigo-600 text-white text-sm font-extrabold">BL</span>
                <span>Blog des Lauréats</span>
            </a>
            <div class="flex items-center gap-4 text-sm font-medium">
                <a href="{{ route('home') }}" class="text-slate-700 hover:text-indigo-600 transition">Accueil</a>
                <a href="{{ route('hello') }}" class="text-slate-500 hover:text-indigo-600 transition">Diagnostic</a>
            </div>
        </nav>
    </header>

    <main class="flex-1">
        @yield('content')
    </main>

    <footer class="bg-slate-900 text-slate-300 py-10 border-t border-slate-800 mt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm">
            <p class="font-semibold text-white">Blog des Lauréats — Solicode Tanger</p>
            <p class="text-slate-400">Retours d'expérience et guides techniques • Laravel 13 &amp; MySQL 8.0</p>
        </div>
    </footer>
</body>
</html>
{% endraw %}
```

3. **Étape 3 — Créer `src/resources/views/home.blade.php` :**
   Utilisez `@extends('layouts.app')` et `@forelse ($articles as $article)` pour afficher chaque carte d'article avec son lien `{% raw %}{{ route('articles.show', $article->id) }}{% endraw %}` et `{% raw %}{{ $articles->links() }}{% endraw %}` (voir [home.blade.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/resources/views/home.blade.php)).

4. **Étape 4 — Compiler les styles et tester dans le navigateur :**

```bash
npm run build
php artisan serve
```

   Ouvrez `http://127.0.0.1:8000/` : la liste des 5 articles publiés s'affiche (sans le brouillon) avec l'icône `BL` dans l'onglet.

## 5. Livrable attendu
- **Fichiers créés :** `src/public/favicon.svg`, `src/resources/views/layouts/app.blade.php`, `src/resources/views/home.blade.php`
- **Résultat vérifié :** la page `/` affiche les articles publiés avec l'icône `favicon.svg` et masque les brouillons.

## 6. Glossaire
- **Blade :** moteur de gabarits de Laravel qui simplifie l'écriture des vues HTML avec des directives `@...` et `{% raw %}{{ ... }}{% endraw %}`.
- **Layout maître (`layouts/app.blade.php`) :** gabarit HTML commun (en-tête, navigation, pied de page) réutilisé par toutes les pages.
- **Directive `@forelse` :** boucle Blade qui gère directement le cas où une liste est vide grâce à `@empty`.
- **Pagination Blade :** liens de navigation générés automatiquement par `links()`.
