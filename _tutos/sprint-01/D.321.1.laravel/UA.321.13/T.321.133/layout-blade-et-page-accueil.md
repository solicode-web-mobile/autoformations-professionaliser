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
---

## 1. Contexte & Objectif
Les contrôleurs appellent les vues `home` et `articles.show`. Au lieu de copier l'en-tête et le pied de page dans chaque fichier, vous allez créer un **layout maître** (`layouts/app.blade.php`) puis la page d'accueil (`home.blade.php`).

## 3. Notions Essentielles

### 2.1 Héritage Blade (`@yield`, `@extends`, `@section`)
- **`@yield('content')`** dans `layouts/app.blade.php` : définit une zone vide qui sera remplie par chaque page enfant.
- **`@extends('layouts.app')`** et **`@section('content')`** dans `home.blade.php` : réutilisent le menu et le pied de page communs.

### 2.2 Boucle `@forelse` et pagination
- **`@forelse ($articles as $article) ... @empty ... @endforelse` :** parcourt les articles et affiche un message si la liste est vide.
- **`{% raw %}{{ $articles->links() }}{% endraw %}` :** génère automatiquement les boutons *Précédent / Suivant*.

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

4. **Étape 4 — Tester dans le navigateur :**
   Compilez les styles et lancez le serveur :

```powershell
npm run build
php artisan serve
```
   Ouvrez `http://127.0.0.1:8000/` : la liste des articles publiés s'affiche avec l'icône `BL` dans l'onglet.

## 5. Livrable attendu
- **Fichiers créés :** `src/public/favicon.svg`, `src/resources/views/layouts/app.blade.php`, `src/resources/views/home.blade.php`
- **Résultat vérifié :** la page `/` affiche les articles publiés sans les brouillons.

## 6. Glossaire
- **Layout maître (`layouts/app.blade.php`) :** gabarit HTML commun (en-tête, navigation, pied de page) réutilisé par toutes les pages.
- **`@yield` / `@section` :** directives Blade qui définissent une zone dans le layout (`@yield`) et son contenu dans la vue enfant (`@section`).
- **`@forelse` :** boucle Blade qui gère directement le cas où la liste est vide avec `@empty`.
