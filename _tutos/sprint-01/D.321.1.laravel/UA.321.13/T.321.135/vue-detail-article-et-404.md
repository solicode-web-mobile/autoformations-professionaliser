---
layout: tuto
title: "Créer la page de détail d'un article et la page d'erreur 404"
sous_titre: "Afficher un article sécurisé, gérer l'erreur 404 et tester les deux cas"
slug: "vue-detail-article-et-404"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/vue-detail-article-et-404/
tuto_id: "T.321.135"
version: "normal"
ua: "UA.321.13"
type: "tuto-sequence"
etape: 1084
nav_order: 5
branche: "sprint1"
livrable_sprint: "src/resources/views/articles/show.blade.php"
---

## 1. Contexte & Objectif
Sur la page d'accueil `/`, chaque carte pointe vers `/articles/{id}`. Vous allez créer la vue de détail `articles/show.blade.php` et la page personnalisée `errors/404.blade.php` pour les articles introuvables ou brouillons.

## 2. Fichiers de départ
- `src/resources/views/layouts/app.blade.php` (créé dans `T.321.133`).
- `src/app/Http/Controllers/ArticleController.php` (créé dans `T.321.132`).

## 3. Notions Essentielles

### 3.1 Protection contre les failles XSS (`{% raw %}{{ }}{% endraw %}` et `nl2br(e(...))`)
Une **faille XSS** se produit si un utilisateur malveillant enregistre du code JavaScript dans un texte et que le site l'affiche tel quel.
Sur un exemple simplifié (`$article`) :
- `{% raw %}{{ $article->titre }}{% endraw %}` échappe automatiquement tout HTML dangereux.
- Pour conserver les retours à la ligne d'un long texte tout en gardant la sécurité XSS, on écrit :
  `{% raw %}{!! nl2br(e($article->contenu)) !!}{% endraw %}`
  - `e(...)` nettoie le texte contre les failles XSS,
  - `nl2br(...)` transforme ensuite les sauts de ligne en balises `<br>`.

### 3.2 Conversion automatique en réponse HTTP `404`
Quand un service lève `ModelNotFoundException` parce qu'un élément est introuvable ou non publié, Laravel renvoie automatiquement une réponse HTTP **404**.
S'il existe une vue d'erreur personnalisée pour le code `404` héritant du layout du site, Laravel l'affiche à la place de la page d'erreur technique par défaut.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/resources/views/articles/show.blade.php` :**
   Affichez le titre (`$article->title`), l'auteur (`$article->author_name`), la date (`$article->published_at?->format('d/m/Y')`), le temps de lecture (`$article->reading_time`) et le contenu `{% raw %}{!! nl2br(e($article->content)) !!}{% endraw %}`, avec un lien de retour vers `{% raw %}{{ route('home') }}{% endraw %}` (voir [show.blade.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/resources/views/articles/show.blade.php)).
2. **Étape 2 — Créer `src/resources/views/errors/404.blade.php` :**
   Créez une vue claire héritant de `layouts.app` qui explique que l'article est introuvable et propose un bouton vers `{% raw %}{{ route('home') }}{% endraw %}` (voir [404.blade.php]({{ site.depot_imitation_url }}/blob/main/sprint-01/src/resources/views/errors/404.blade.php)).
3. **Étape 3 — Tester les deux cas dans le navigateur :**
   - Cliquez sur un article depuis `http://127.0.0.1:8000/` ➔ la page `/articles/1` s'affiche (`200`).
   - Ouvrez `http://127.0.0.1:8000/articles/9999` (ou l'ID du brouillon) ➔ votre page `404` personnalisée s'affiche.

## 5. Livrable attendu
- **Fichiers créés :** `src/resources/views/articles/show.blade.php`, `src/resources/views/errors/404.blade.php`
- **Résultat vérifié :** un article publié s'affiche en entier et un ID inconnu ou brouillon affiche la vue `404` avec statut HTTP `404`.

## 6. Glossaire
- **Faille XSS (*Cross-Site Scripting*) :** faille de sécurité permettant d'injecter du code JavaScript malveillant dans une page HTML.
- **Fonction `e(...)` :** fonction Laravel qui échappe les caractères HTML dangereux pour bloquer les failles XSS.
- **Statut HTTP `404` :** code de réponse HTTP retourné lorsqu'une ressource demandée est introuvable ou inaccessible.
