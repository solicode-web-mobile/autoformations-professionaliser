---
layout: tuto
title: "Créer la page de détail d'un article et la page d'erreur 404"
sous_titre: "Afficher un article complet et personnaliser la réponse HTTP 404"
slug: "vue-detail-article-et-404"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/vue-detail-article-et-404/
tuto_id: "T.321.134"
version: "normal"
ua: "UA.321.13"
type: "tuto-sequence"
etape: 1083
nav_order: 4
branche: "sprint1"
---

## 1. Contexte & Objectif
Sur la page d'accueil `/`, chaque carte pointe vers `/articles/{id}`. Vous allez créer la vue de détail `articles/show.blade.php` et la page personnalisée `errors/404.blade.php` pour les articles introuvables ou brouillons.

## 3. Notions Essentielles

### 2.1 Affichage sécurisé contre les failles XSS (`e(...)`)
Pour afficher le texte complet d'un article avec ses retours à la ligne, on écrit :
`{!! nl2br(e($article->content)) !!}`
- `e(...)` nettoie le texte pour bloquer tout code JavaScript dangereux (faille XSS).
- `nl2br(...)` transforme les retours à la ligne en balises `<br>`.

### 2.2 Comment Laravel gère l'erreur `404`
Quand `ArticleService::getPublishedArticleOrFail($id)` lance `ModelNotFoundException`, Laravel renvoie automatiquement une réponse HTTP **404**.
S'il existe un fichier `resources/views/errors/404.blade.php`, Laravel l'affiche à la place de la page d'erreur par défaut.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/resources/views/articles/show.blade.php` :**
   Affichez le titre (`$article->title`), l'auteur (`$article->author_name`), la date (`$article->published_at?->format('d/m/Y')`), le temps de lecture (`$article->reading_time`) et le contenu `{!! nl2br(e($article->content)) !!}`, avec un bouton de retour vers `{% raw %}{{ route('home') }}{% endraw %}` (voir [show.blade.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/resources/views/articles/show.blade.php)).

2. **Étape 2 — Créer `src/resources/views/errors/404.blade.php` :**
   Créez une page claire héritant de `layouts.app` qui explique que l'article est introuvable et propose un bouton vers `{% raw %}{{ route('home') }}{% endraw %}` (voir [404.blade.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/resources/views/errors/404.blade.php)).

3. **Étape 3 — Tester dans le navigateur :**
   - Cliquez sur un article depuis `http://127.0.0.1:8000/` ➔ la page `/articles/1` s'affiche.
   - Ouvrez `http://127.0.0.1:8000/articles/9999` ➔ votre page `404` personnalisée s'affiche.

## 5. Livrable attendu
- **Fichiers créés :** `src/resources/views/articles/show.blade.php`, `src/resources/views/errors/404.blade.php`
- **Résultat vérifié :** un article publié s'affiche en entier et un ID inconnu ou brouillon affiche la page `404`.

## 6. Glossaire
- **XSS (*Cross-Site Scripting*) :** faille de sécurité permettant d'injecter du code JavaScript malveillant dans une page HTML.
- **`e(...)` :** fonction Blade/Laravel qui échappe les caractères HTML dangereux pour bloquer les failles XSS.
- **Page `404` personnalisée (`errors/404.blade.php`) :** vue affichée automatiquement par Laravel lorsqu'une ressource est introuvable.
