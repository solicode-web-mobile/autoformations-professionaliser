---
layout: tuto
title: "Découvrir Blade, créer le Layout maître et compiler les assets"
sous_titre: "Comprendre Blade, le Layout (schéma SVG), npm run build et créer app.blade.php"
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
livrable_sprint: "src/resources/views/layouts/app.blade.php"
---

## 1. Contexte & Objectif
Les contrôleurs appellent des vues `.blade.php`. Avant de créer la page d'accueil (`T.321.134`), vous allez découvrir **Blade**, comprendre le rôle d'un **Layout maître** et savoir pourquoi exécuter `npm run build`.

Vous allez ensuite créer l'icône du site et le layout maître, puis compiler les styles.

## 2. Fichiers de départ
- `docs/conception/maquettes/index.html` et `docs/conception/ui-kit.md` (design de référence du Sprint 0).

## 3. Notions Essentielles

### 3.1 C'est quoi Blade et pourquoi l'utiliser ?
**Blade** est le moteur de gabarits (vues) intégré à Laravel.
En PHP pur, afficher un titre et tester une condition oblige à écrire du code lourd au milieu du HTML. Avec Blade, on utilise des raccourcis propres :

**Exemple simplifié (comparaison PHP brut vs Blade sur un article) :**

```php
<!-- PHP brut : long à écrire et à lire -->
<h1><?php echo htmlspecialchars($article->titre, ENT_QUOTES, 'UTF-8'); ?></h1>
<?php if ($article->publie): ?>
    <span>Publié</span>
<?php endif; ?>
```

```html
{% raw %}
<!-- Avec Blade : court, lisible et sécurisé -->
<h1>{{ $article->titre }}</h1>
@if ($article->publie)
    <span>Publié</span>
@endif
{% endraw %}
```

- `{% raw %}{{ $article->titre }}{% endraw %}` remplace `echo htmlspecialchars(...)` : il affiche la valeur **et** protège automatiquement contre les scripts dangereux.
- `@if (...) ... @endif` remplace `<?php if (...): ?> ... <?php endif; ?>`.
- Laravel compile ensuite vos fichiers `.blade.php` en PHP rapide en arrière-plan.

### 3.2 C'est quoi un Layout et pourquoi l'utiliser ?
Un **Layout** (*gabarit maître*) est une page HTML commune qui contient les zones partagées par tout le site : `<head>`, menu de navigation et pied de page.
- **Pourquoi l'utiliser ?** Pour éviter de copier-coller le même en-tête et le même pied de page dans chaque vue. Si vous changez le menu, vous le modifiez **à un seul endroit**.
- Dans le layout, `@yield('content')` réserve un emplacement libre.
- Dans chaque vue enfant, `@extends('layouts.app')` et `@section('content')` remplissent cet emplacement :

![Héritage d'un Layout maître Blade]({{ '/images-tutos/laravel/T.321.133/layout-blade-heritage.svg' | relative_url }})

### 3.3 Pourquoi exécuter `npm run build` ?
Dans Laravel, le design utilise **Tailwind CSS** et l'outil **Vite**.
- Les classes Tailwind écrites dans vos fichiers Blade doivent être analysées pour fabriquer un seul fichier CSS final propre et léger.
- **Vite** s'occupe de ce travail : `npm run build` lit vos vues, génère les fichiers finaux optimisés et les place dans `public/build/`. Sans cette commande, la page s'affiche sans vos nouveaux styles Tailwind.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter l'icône du site `src/public/favicon.svg` :**

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
  <rect width="64" height="64" rx="14" fill="#4f46e5"/>
  <text x="50%" y="54%" dominant-baseline="middle" text-anchor="middle" fill="#ffffff" font-family="system-ui, -apple-system, sans-serif" font-size="28" font-weight="800">BL</text>
</svg>
```

2. **Étape 2 — Créer `src/resources/views/layouts/app.blade.php` :**
   Créez le layout maître contenant `<link rel="icon" ...>`, `@vite(...)`, l'en-tête, `@yield('content')` et le pied de page :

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

3. **Étape 3 — Compiler les assets avec `npm run build` :**

```bash
npm run build
```

   Vérifiez que la commande se termine sans erreur et génère les fichiers dans `src/public/build/`.

## 5. Livrable attendu
- **Fichiers créés :** `src/public/favicon.svg`, `src/resources/views/layouts/app.blade.php`
- **Résultat vérifié :** `npm run build` compile les fichiers CSS et JS dans `src/public/build/` sans erreur.

## 6. Glossaire
- **Blade :** moteur de gabarits de Laravel qui simplifie l'écriture des vues HTML avec des directives `@...` et `{% raw %}{{ ... }}{% endraw %}`.
- **Layout maître Blade :** gabarit HTML commun (en-tête, navigation, pied de page) réutilisé par toutes les pages via `@yield` et `@extends`.
- **Vite (`npm run build`) :** outil qui compile et optimise les styles Tailwind CSS et scripts JavaScript dans `public/build/`.
