---
layout: tuto
title: "Ajouter la pagination sur la page d'accueil"
sous_titre: "Paginer la liste des articles dans ArticleService, HomeController et home.blade.php"
slug: "pagination-page-accueil"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/pagination-page-accueil/
tuto_id: "T.321.136"
version: "normal"
ua: "UA.321.13"
type: "tuto-sequence"
etape: 1085
nav_order: 6
branche: "sprint1"
livrable_sprint: "src/resources/views/home.blade.php"
---

## 1. Contexte & Objectif
Votre page d'accueil affiche déjà les articles publiés (`T.321.134`) et votre page de détail fonctionne (`T.321.135`).
Vous allez maintenant ajouter la **pagination** pour n'afficher que 9 articles par page, en faisant évoluer le Service, le Contrôleur et la vue d'accueil.

## 2. Fichiers de départ
- `src/app/Services/ArticleService.php` (créé dans `T.321.131`, à modifier).
- `src/app/Http/Controllers/HomeController.php` (créé dans `T.321.132`, à modifier).
- `src/resources/views/home.blade.php` (créé dans `T.321.134`, à modifier).

## 3. Notions Essentielles

### 3.1 Pourquoi paginer une liste ?
Si votre site contient 50 ou 200 éléments, tout charger et tout afficher sur une seule page rend le chargement lent et la lecture difficile.
La **pagination** découpe la liste en plusieurs pages (ex. 9 éléments par page) avec des boutons *Précédent / Suivant*.

### 3.2 Comment fonctionnent `paginate($perPage)` et `links()` ?
**`->paginate($perPage)`** est une nouvelle méthode Eloquent : au lieu de `->get()` qui charge toutes les lignes, elle demande à MySQL uniquement les `$perPage` lignes de la page demandée (`LIMIT / OFFSET`) et renvoie un objet **`LengthAwarePaginator`** qui connaît aussi le nombre total de pages.

Sur un exemple simplifié (`$livres`) :
- Dans le Service, remplacer `->get()` par `->paginate($perPage)` prépare la pagination côté base de données.
- Dans la vue Blade, `{% raw %}{{ $livres->links() }}{% endraw %}` génère automatiquement les boutons HTML (`?page=1`, `?page=2`…).

```mermaid
flowchart LR
    SVC["paginate(9)"] --> PAG["LengthAwarePaginator"]
    PAG --> BLADE["Affichage des boutons links()"]
```

```php
// Exemple simplifié dans un Service
public function listDisponibles(int $perPage = 9): LengthAwarePaginator
{
    return Livre::query()->disponible()->paginate($perPage);
}
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Mettre à jour `src/app/Services/ArticleService.php` :**
   Remplacez `Collection` par `LengthAwarePaginator` et `->get()` par `->paginate($perPage)` (voir [ArticleService.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/app/Services/ArticleService.php)) :

```php
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
```

```php
    public function listPublishedArticles(int $perPage = 9): LengthAwarePaginator
    {
        return Article::query()
            ->published()
            ->latest('published_at')
            ->paginate($perPage);
    }
```

2. **Étape 2 — Mettre à jour `src/app/Http/Controllers/HomeController.php` :**
   Passez `9` dans l'appel `listPublishedArticles(9)` :

```php
    public function index(): View
    {
        $articles = $this->articleService->listPublishedArticles(9);

        return view('home', compact('articles'));
    }
```

3. **Étape 3 — Ajouter les liens de pagination dans `src/resources/views/home.blade.php` :**
   Sous la boucle `@forelse`, ajoutez l'affichage des liens :

```html
{% raw %}
<div class="mt-8">
    {{ $articles->links() }}
</div>
{% endraw %}
```

4. **Étape 4 — Tester la pagination dans Tinker et dans le navigateur :**

```bash
php artisan tinker --execute="echo app(App\Services\ArticleService::class)->listPublishedArticles(2)->lastPage();"
php artisan serve
```

   - Dans Tinker, `listPublishedArticles(2)->lastPage()` retourne `3` (car vous avez 5 articles publiés).
   - Ouvrez `http://127.0.0.1:8000/` (ou `/?page=1` / `/?page=2`) pour vérifier le rendu.

## 5. Livrable attendu
- **Fichiers modifiés :** `src/app/Services/ArticleService.php`, `src/app/Http/Controllers/HomeController.php`, `src/resources/views/home.blade.php`
- **Résultat vérifié :** `listPublishedArticles(9)` retourne un `LengthAwarePaginator` et la vue affiche la pagination dès qu'il y a plusieurs pages.

## 6. Glossaire
- **Pagination :** découpage d'une liste de résultats en plusieurs pages pour limiter le nombre d'éléments affichés à la fois.
- **`LengthAwarePaginator` :** classe Laravel qui contient les éléments d'une page, le numéro de page courant et le total de pages.
- **Méthode `links()` :** méthode Blade appelée sur un paginateur pour afficher les boutons *Précédent / Suivant* et les numéros de page.
