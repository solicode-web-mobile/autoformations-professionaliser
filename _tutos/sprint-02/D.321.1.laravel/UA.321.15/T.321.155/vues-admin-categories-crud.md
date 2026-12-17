---
layout: tuto
title: "Créer les vues d'administration admin/categories/"
sous_titre: "Concevoir index, create, edit, le partiel _form et afficher les messages succès/erreur dans app.blade.php"
slug: "vues-admin-categories-crud"
slug_domaine: "laravel"
slug_ua: "crud-categories-filtrage-preline"
permalink: /tutos/vues-admin-categories-crud/
tuto_id: "T.321.155"
version: "normal"
ua: "UA.321.15"
type: "tuto-sequence"
etape: 2104
nav_order: 5
branche: "sprint2"
livrable_sprint: "src/resources/views/admin/categories/index.blade.php"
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
La partie publique du Blog est terminée.

Vous allez maintenant ajouter le lien d'administration et les alertes flash dans le layout maître `layouts/app.blade.php`, puis créer les 4 vues CRUD de gestion des catégories dans `src/resources/views/admin/categories/`.

## 2. Fichiers de départ
- `docs/conception/maquettes-iteration-2/admin/categories.html` *(maquette admin S2 validée)*.
- `src/resources/views/layouts/app.blade.php` (Sprint 1).
- `src/app/Http/Controllers/Admin/CategoryController.php` (Sprint 2).

## 3. Notions Essentielles

### 3.1 Partiel Blade (`@include`)
Quand les écrans **Créer** et **Modifier** utilisent exactement les mêmes champs de formulaire, on évite la duplication en plaçant les champs dans un **partiel** (`_form.blade.php`), puis on l'appelle avec `@include('admin.categories._form')`.

### 3.2 Directives `@csrf`, `@method`, `old()` et `@error`
- **`@csrf` :** ajoute un jeton caché obligatoire dans tout formulaire `POST`, `PUT` ou `DELETE` pour protéger contre les attaques CSRF.
- **`@method('PUT')` / `@method('DELETE')` :** les navigateurs ne supportent que `GET` et `POST` en HTML ; Laravel simule donc `PUT` et `DELETE` via un champ caché.
- **`old('name', $category->name ?? '')` :** garde la valeur tapée par l'utilisateur si la validation échoue, sinon affiche la valeur actuelle ou une chaîne vide en création.
- **`@error('name') ... @enderror` :** affiche le message de validation du `FormRequest` juste sous le champ concerné.

### 3.3 Bandeaux flash `session('success')` / `session('error')`
Dans le layout principal, `@if(session('success'))` et `@if(session('error'))` affichent automatiquement les retours envoyés par `Admin\CategoryController` (y compris l'alerte de blocage `DomainException`).

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Mettre à jour `src/resources/views/layouts/app.blade.php` :** Ajoutez le lien `Admin Catégories` (`route('admin.categories.index')`) dans la barre de navigation, puis les deux bandeaux `session('success')` et `session('error')` juste avant `@yield('content')` :

```blade
<div class="flex items-center gap-4 text-sm font-medium">
    <a href="{{ route('home') }}" class="text-slate-700 hover:text-indigo-600 transition">Accueil</a>
    <a href="{{ route('admin.categories.index') }}" class="text-slate-700 hover:text-indigo-600 transition">Admin Catégories</a>
    <a href="{{ route('hello') }}" class="text-slate-500 hover:text-indigo-600 transition">Diagnostic</a>
</div>
```

Et dans `<main class="flex-1">` :

```blade
@if(session('success') || session('error'))
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-6">
        @if(session('success'))
            <div class="rounded-xl border border-emerald-200 bg-emerald-50 px-4 py-3 text-sm font-medium text-emerald-800" role="status">
                {{ session('success') }}
            </div>
        @endif
        @if(session('error'))
            <div class="rounded-xl border border-red-200 bg-red-50 px-4 py-3 text-sm font-medium text-red-800" role="alert">
                {{ session('error') }}
            </div>
        @endif
    </div>
@endif

@yield('content')
```

2. **Étape 2 — Créer le partiel `src/resources/views/admin/categories/_form.blade.php` :** Créez le dossier `src/resources/views/admin/categories` puis écrivez `_form.blade.php` :

```blade
<div class="space-y-4">
    <div>
        <label for="name" class="block text-sm font-semibold text-slate-800 mb-1">Nom de la catégorie *</label>
        <input
            type="text"
            id="name"
            name="name"
            value="{{ old('name', $category->name ?? '') }}"
            required
            class="w-full rounded-lg border border-slate-300 px-3.5 py-2 text-sm text-slate-900 focus:border-indigo-500 focus:ring-indigo-500"
            placeholder="Ex: Sécurité Laravel"
        >
        @error('name')
            <p class="mt-1 text-xs font-medium text-red-600">{{ $message }}</p>
        @enderror
    </div>

    <div>
        <label for="color" class="block text-sm font-semibold text-slate-800 mb-1">Couleur du badge *</label>
        <select
            id="color"
            name="color"
            required
            class="w-full rounded-lg border border-slate-300 px-3.5 py-2 text-sm text-slate-900 focus:border-indigo-500 focus:ring-indigo-500"
        >
            @foreach($colors as $value => $label)
                <option value="{{ $value }}" @selected(old('color', $category->color ?? 'indigo') === $value)>
                    {{ $label }}
                </option>
            @endforeach
        </select>
        @error('color')
            <p class="mt-1 text-xs font-medium text-red-600">{{ $message }}</p>
        @enderror
    </div>

    <div>
        <label for="description" class="block text-sm font-semibold text-slate-800 mb-1">Description</label>
        <textarea
            id="description"
            name="description"
            rows="3"
            class="w-full rounded-lg border border-slate-300 px-3.5 py-2 text-sm text-slate-900 focus:border-indigo-500 focus:ring-indigo-500"
            placeholder="Brève description du thème..."
        >{{ old('description', $category->description ?? '') }}</textarea>
        @error('description')
            <p class="mt-1 text-xs font-medium text-red-600">{{ $message }}</p>
        @enderror
    </div>
</div>
```

3. **Étape 3 — Créer `src/resources/views/admin/categories/index.blade.php` :** Affichez la liste des catégories avec badge couleur, slug, `{{ $category->articles_count }} article(s)`, lien *Modifier* et formulaire `DELETE` :

```blade
@extends('layouts.app')

@section('title', 'Admin Catégories — Blog des Lauréats')

@section('content')
<section class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
    <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
        <div>
            <h1 class="text-2xl font-bold text-slate-900">Administration des Catégories</h1>
            <p class="mt-1 text-sm text-slate-600">Gérez les catégories du blog. Une catégorie liée à des articles ne peut pas être supprimée.</p>
        </div>
        <a href="{{ route('admin.categories.create') }}"
           class="inline-flex items-center px-4 py-2 rounded-lg bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700 transition">
            + Nouvelle catégorie
        </a>
    </div>

    @if($categories->isEmpty())
        <div class="bg-white border border-slate-200 rounded-xl p-10 text-center">
            <p class="text-slate-600">Aucune catégorie enregistrée pour le moment.</p>
        </div>
    @else
        <div class="bg-white border border-slate-200 rounded-2xl shadow-sm divide-y divide-slate-100">
            @foreach($categories as $category)
                <div class="p-6 flex flex-wrap items-center justify-between gap-4">
                    <div class="space-y-1">
                        <div class="flex flex-wrap items-center gap-2">
                            <span class="inline-flex items-center px-2.5 py-0.5 text-xs font-semibold rounded-full border {{ $category->badgeClasses() }}">
                                {{ $category->name }}
                            </span>
                            <span class="text-xs font-mono text-slate-500">{{ $category->slug }}</span>
                            <span class="inline-flex items-center px-2 py-0.5 text-xs font-medium rounded-full bg-slate-100 text-slate-700">
                                {{ $category->articles_count }} article(s)
                            </span>
                        </div>
                        @if($category->description)
                            <p class="text-sm text-slate-600">{{ $category->description }}</p>
                        @endif
                    </div>

                    <div class="flex items-center gap-2">
                        <a href="{{ route('admin.categories.edit', $category) }}"
                           class="px-3 py-1.5 rounded-lg border border-slate-200 text-xs font-semibold text-slate-700 hover:bg-slate-50 transition">
                            Modifier
                        </a>

                        <form action="{{ route('admin.categories.destroy', $category) }}" method="POST"
                              onsubmit="return confirm('Supprimer cette catégorie ?');">
                            @csrf
                            @method('DELETE')
                            <button type="submit"
                                    class="px-3 py-1.5 rounded-lg border border-red-200 text-xs font-semibold text-red-700 hover:bg-red-50 transition">
                                Supprimer
                            </button>
                        </form>
                    </div>
                </div>
            @endforeach
        </div>
    @endif
</section>
@endsection
```

4. **Étape 4 — Créer `create.blade.php` et `edit.blade.php` :**
   - Dans `src/resources/views/admin/categories/create.blade.php`, pointez le formulaire `POST` vers `route('admin.categories.store')` avec `@csrf` et `@include('admin.categories._form')`.
   - Dans `src/resources/views/admin/categories/edit.blade.php`, pointez le formulaire `POST` vers `route('admin.categories.update', $category)` avec `@csrf`, `@method('PUT')` et `@include('admin.categories._form')`.

5. **Étape 5 — Compiler et tester immédiatement le CRUD dans le navigateur :**

```bash
npm run build
php artisan serve
```

Ouvrez `http://127.0.0.1:8000/admin/categories`, créez une catégorie de test, modifiez-la, supprimez-la, puis tentez de supprimer `Laravel` (liée à des articles) : l'alerte rouge doit bloquer la suppression sans planter l'application.

## 5. Livrable attendu
- **Fichiers créés ou mis à jour :**
  - `src/resources/views/layouts/app.blade.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/resources/views/layouts/app.blade.php))
  - `src/resources/views/admin/categories/_form.blade.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/resources/views/admin/categories/_form.blade.php))
  - `src/resources/views/admin/categories/index.blade.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/resources/views/admin/categories/index.blade.php))
  - `src/resources/views/admin/categories/create.blade.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/resources/views/admin/categories/create.blade.php))
  - `src/resources/views/admin/categories/edit.blade.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/resources/views/admin/categories/edit.blade.php))

## 6. Glossaire
- **Partiel Blade (`@include`) :** Fragment de vue réutilisable partagé entre plusieurs gabarits.
- **Directives `@csrf` et `@method` :** Protections et simulation de verbes HTTP (`PUT`, `DELETE`) dans un formulaire HTML.
- **Helper `old()` et `@error` :** Conservent les saisies après erreur de validation et affichent le message d'erreur du champ.
